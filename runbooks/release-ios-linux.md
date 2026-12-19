---
title: "Release: iOS from Linux"
type: runbook
status: active
created: 2026-12-11
updated: 2026-12-13
owners:
  - Esteban
artifact: "App Store / TestFlight signed .ipa built and signed entirely on Linux"
components:
  - baluard
description: "Linux-only store pipeline: xtool build, asc.py provisioning and stamping, rcodesign signing, offline ITMS validation, chunked ASC upload. The Kotlin framework links on the local macOS VM; no physical Mac."
tags: [runbook, release, ios, linux]
contract:
  stable:
    - kind: cli
      id: just build-ios-linux
      note: Runs the full pipeline as a detached leg; env IOS_LEG_UPLOAD=0 skips the upload.
---

# Release: iOS from Linux

## Overview

`just build-ios-linux` carries a store .ipa from source to App Store Connect review without a Mac. First proven on 0.18.1 build 4 (2026-12-11), uploaded and processed VALID. The pipeline builds with xtool and provisions identities and profiles through the ASC API with the `asc.py` tool from the linux-ios-toolkit checkout. It signs inside-out with rcodesign, validates offline, uploads through chunked `buildUploads` calls with retry backoff, and submits for App Review via `scripts/asc-submit-ios.sh`. Run the shared spine steps first ([release-protocol.md](pylos://references/release-protocol.md)). The macOS archive flow in [release-ios.md](pylos://runbooks/release-ios.md) remains available; the two flows produce equivalent store builds.

## Preconditions (Linux host)

| Piece | Path | Notes |
|---|---|---|
| Toolkit checkout | `~/Dev/Contrib/linux-ios-toolkit` | Carries `tools/asc.py` and `tools/car_check.py`. The entitlements copy list must contain the autofill credential key; the leg greps for it and refuses an unpatched checkout |
| Python env | `~/.venvs/ios-ship` | Needs `cryptography` for `asc.py` |
| Swift toolchain | `~/Apps/swift` | Must keep the standard `usr/bin` layout with `bin`/`lib`/`share` compat symlinks; a flattened layout breaks SwiftBuild's toolchain-root derivation |
| xtool | `~/.local/bin/xtool` | Beta line; wrapper exports `LD_LIBRARY_PATH` |
| Darwin SDK | `~/.config/xtool/darwin.xtoolsdk` | Built from the Mac's Xcode; SDK version 27.2 |
| rcodesign | on `PATH` | Signs app and appex |
| actool dispatcher | `mobile/iosApp/actool` | Machine-local (gitignored): answers SwiftBuild's `--print-asset-tag-combinations` query with the empty plist, execs the toolkit actool for compiles |
| ASC key | `~/Dev/Sign-Keys-Certs/asc-key/AuthKey_785T7JSXTB.p8` | Key id `785T7JSXTB`, issuer `2789c7ff-0cd7-4179-9ca2-27e2d1e9bb2c` |

## The macOS VM framework link

No Mac is involved. The Kotlin framework links on the local quickemu macOS VM: macOS 15.8 x86_64 with Xcode 16.4 and a JDK 21 under the smoketests user's home. The ssh key lives at the smoke-key folder (mac-guest-key). The leg drives the VM automatically when commonMain or iosMain sources are newer than the linked binary. It reads the ssh port from the qemu hostfwd cmdline and boots the VM via quickemu-vnc when it is down. Then it rsyncs mobile/ over, runs :shared:linkReleaseFrameworkIosArm64, and rsyncs the framework back into mobile/shared/build/xcode-frameworks/Release/iphoneos27.2/. androidMain is excluded from the staleness check: the iOS framework never links it, and the committed uniffi bindings there regenerate after every FFI change regardless.

The link is a full Gradle run on the VM, not a Mac relink, so it costs minutes of Rust-free Kotlin compile plus the link. First proven 2026-12-11 with the whole leg green (IOS_LEG_UPLOAD=0).

Gradle on the VM never sees the Linux-side rsync destination; trust the rsynced binary's mtime, which is what the freshness gate reads. A manual relink still works when the VM is unbootable:

## The leg

Launch with a bare `just build-ios-linux`; no redirect, or the log the guard refuses on gets created by the redirect itself. Poll `just legs-status`; log and rc land in `/tmp/leg-ios-linux.{log,rc}`. `IOS_LEG_UPLOAD=0` skips both the upload and review submission for verification runs.

Guards refuse before any long work:

- Version drift between the workspace and the pbxproj.
- Dirty or unpushed trees. Untracked files count as dirty: keep `release-notes-<tag>.md` out of the repo tree (move it to `/tmp` for the publish step).
- Missing toolkit pieces or the flattened Swift layout.
- A framework older than the Kotlin sources.
- An unreadable ASC key.

The leg regenerates the Swift bindings and refuses when the committed Kotlin bindings drift.

Pipeline order:

1. Rust staticlib cross-compile (`clang` wrapper, `llvm-ar`/`llvm-ranlib`, SDKROOT at the xtoolsdk).
2. Binding regen and xcframework slice assembly.
3. `xtool dev build --configuration release`.
4. Assets-car structural check.
5. `asc.py stamp` (SDK and Xcode version env), then `asc.py identity` (App Store profiles plus entitlements for both bundle ids, export options honored).
6. Team-prefix fill, then rcodesign inside-out: appex first, then app, with `--timestamp-url none`. Apple's TSA is unreachable from this host, and store builds do not require timestamps.
7. Packaging, offline validation, upload.

The uploaded build needs no encryption answer: Info.plist carries `ITSAppUsesNonExemptEncryption=false`, so ASC reads the answer from the bundle. When `IOS_LEG_UPLOAD` is not `0`, the leg runs `scripts/asc-submit-ios.sh` after upload. The script waits for processing, creates or updates the App Store version, and copies metadata from the latest live version. It then updates `whatsNew` for every locale (from `IOS_WHATS_NEW_FILE`, otherwise `CHANGELOG.md`), validates, and submits for App Review. After approval, release the version through the API; see the Release the approved version section in [release-ios.md](pylos://runbooks/release-ios.md).

## Traps

- The leg is quiet by design. A zero-byte log with no `.rc` file means it is still working. Output appears only on warnings, upload progress, and the finish banner. Judge silence by the leg process and the `.rc` file, never by log size alone.
- A cold macOS VM used to kill the leg silently. The `vm_ssh_port` probe pipeline exits 1 when no VM runs. Under `set -o pipefail` that killed the script before the boot loop ever ran. Every earlier green run had a pre-booted VM. Fixed 2026-12-13 (8be481f1): both probe sites tolerate no-match with `|| true`. The leg boots the VM itself; the first ssh can take about four minutes.

- The single-size app icon form compiles through the toolkit actool into a defective assets car: MLEC layout-2 with gzip pixels. It fails the structural check and stalls App Store processing. The classic multi-size icon set in the repo is the fix. Do not shrink it back to a single 1024 entry. Apple's actool compiles the classic set to the accepted layout-4 form, so the macOS flow is unaffected.
- The toolchain's DNS flaps between upstream resolvers; a bare upload dies on the first resolution blip. The leg's uploader retries every chunk with backoff. A killed upload leaves a reservation stuck `AWAITING_UPLOAD`; reservations cannot be listed, only deleted by id, and they expire harmlessly.
- The upload URL host is an Apple object-storage domain. It differs from `api.appstoreconnect.com`; test connectivity against the host from the upload operation, not the API host.
- `regen-bindings.sh --swift` writes `BaluardCoreFFI.modulemap`; the xcframework slice stores it as `module.modulemap`. The copy renames.
- ASC rejects a build whose CFBundleVersion already exists: upload POST fails with 409 `ENTITY_ERROR.ATTRIBUTE.INVALID.DUPLICATE` and the error meta names `previousBundleVersion`. The build number comes from `CURRENT_PROJECT_VERSION` in the pbxproj, so bump it before the next `build-ios-linux` run with upload enabled. Hit for real when build 4 was already uploaded during the 2026-12-11 spike.
- The `--print-asset-tag-combinations` query must return the empty plist SwiftBuild expects. An instant `--compile is required` failure is a stale-plan flake, so rerun the xtool build once before debugging the dispatcher.
