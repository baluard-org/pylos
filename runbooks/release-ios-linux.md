---
title: "Release: iOS from Linux"
type: runbook
status: active
created: 2026-12-11
updated: 2026-12-11
owners:
  - Esteban
artifact: "App Store / TestFlight signed .ipa built and signed entirely on Linux"
components:
  - baluard
description: "Linux-only store pipeline: xtool build, asc.py provisioning and stamping, rcodesign signing, offline ITMS validation, chunked ASC upload. No Mac except the Kotlin framework link."
tags: [runbook, release, ios, linux]
contract:
  stable:
    - kind: cli
      id: just build-ios-linux
      note: Runs the full pipeline as a detached leg; env IOS_LEG_UPLOAD=0 skips the upload.
---

# Release: iOS from Linux

## Overview

`just build-ios-linux` carries a store .ipa from source to App Store Connect without a Mac. First proven on 0.18.1 build 4 (2026-12-11), uploaded and processed VALID. The pipeline builds with xtool and provisions identities and profiles through the ASC API with the `asc.py` tool from the linux-ios-toolkit checkout. It signs inside-out with rcodesign, validates offline, and uploads through chunked `buildUploads` calls with retry backoff. Run the shared spine steps first ([release-protocol.md](pylos://references/release-protocol.md)). The macOS archive flow in [release-ios.md](pylos://runbooks/release-ios.md) remains available; the two flows produce equivalent store builds.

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

## The one Mac touchpoint

The Kotlin framework still links on macOS only. Relink and rsync before the leg; the leg refuses when commonMain or iosMain sources are newer than the linked binary. androidMain is excluded: the iOS framework never links it, and the committed uniffi bindings there regenerate after every FFI change regardless.

```sh
ssh attd-zenx.local 'cd /Users/esteban/Dev/Baluard/baluard/mobile && export PATH=/opt/homebrew/bin:$PATH && ./gradlew :shared:linkReleaseFrameworkIosArm64 --rerun-tasks'
rsync -a --delete attd-zenx.local:/Users/esteban/Dev/Baluard/baluard/mobile/shared/build/bin/iosArm64/releaseFramework/BaluardShared.framework/ \
  ~/Dev/Baluard/baluard/mobile/shared/build/xcode-frameworks/Release/iphoneos27.2/BaluardShared.framework/
```

Gradle reporting up-to-date proves the Mac framework matches its tree, but Gradle cannot see the Linux copy. Trust the rsynced binary's mtime, which is what the leg's freshness gate reads. Force `--rerun-tasks` when in doubt; a false up-to-date shipped the 0.18.0 framework once already.

## The leg

Launch with a bare `just build-ios-linux`; no redirect, or the log the guard refuses on gets created by the redirect itself. Poll `just legs-status`; log and rc land in `/tmp/leg-ios-linux.{log,rc}`. `IOS_LEG_UPLOAD=0` skips the upload for verification runs.

Guards refuse before any long work:

- Version drift between the workspace and the pbxproj.
- Dirty or unpushed trees.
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

The uploaded build needs no encryption answer: Info.plist carries `ITSAppUsesNonExemptEncryption=false`, so ASC reads the answer from the bundle. Post-leg steps (version create, build attach, whatsNew, review submit) match [release-ios.md](pylos://runbooks/release-ios.md) and need the same `asc` CLI, no Mac involved.

## Traps

- The single-size app icon form compiles through the toolkit actool into a defective assets car: MLEC layout-2 with gzip pixels. It fails the structural check and stalls App Store processing. The classic multi-size icon set in the repo is the fix. Do not shrink it back to a single 1024 entry. Apple's actool compiles the classic set to the accepted layout-4 form, so the macOS flow is unaffected.
- The toolchain's DNS flaps between upstream resolvers; a bare upload dies on the first resolution blip. The leg's uploader retries every chunk with backoff. A killed upload leaves a reservation stuck `AWAITING_UPLOAD`; reservations cannot be listed, only deleted by id, and they expire harmlessly.
- The upload URL host is an Apple object-storage domain. It differs from `api.appstoreconnect.com`; test connectivity against the host from the upload operation, not the API host.
- `regen-bindings.sh --swift` writes `BaluardCoreFFI.modulemap`; the xcframework slice stores it as `module.modulemap`. The copy renames.
- The `--print-asset-tag-combinations` query must return the empty plist SwiftBuild expects. An instant `--compile is required` failure is a stale-plan flake, so rerun the xtool build once before debugging the dispatcher.
