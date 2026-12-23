---
title: "Release: Android"
type: runbook
status: active
created: 2026-12-09
updated: 2026-12-23
owners:
  - Esteban
artifact: "F-Droid release APK, Play AAB, GitHub Baluard-android.apk"
components:
  - baluard
description: "Builds the Android leg, ships the APK to F-Droid and GitHub, releases the AAB to Play production by default, and proves every channel serves the new code."
tags: [runbook, release, android]
contract:
  stable:
    - kind: cli
      id: just build-android
      note: The android leg builds the APK and AAB under its own env bundle.
    - kind: cli
      id: just release-repositories
      note: fdroid-stage verifies, signs, and indexes the APK into the served trees.
    - kind: cli
      id: just play-submit-all
      note: Uploads the AAB to the release track (production by default) and verifies the read-back.
    - kind: cli
      id: just play-tracks
      note: Close-out gate. The release track must read the new versionCode.
    - kind: cli
      id: bash scripts/verify-release-live.sh
      note: The spine master gate; run it with the tag and --packages-sha after the packages push.
---

# Release: Android

## Overview

Ships the Android release APK and the Play AAB for a Baluard release. Channels: the F-Droid repository at `packages.baluard.app/fdroid/repo/`, the GitHub release asset (`Baluard-android.apk`), and Play production by default. Run this runbook after the shared spine steps in [release-protocol.md](pylos://references/release-protocol.md): preflight, version bump, changelog. Play has no skip path: every bump produces a new bundle, so every release runs the Play upload.

## Preconditions

Spine keys table names every secret. This runbook needs:

| Secret | Location |
|---|---|
| Android upload keystore | `~/.baluard/baluard-android-upload.keystore` (alias `baluard-upload`; same cert is the Play app signing key and the F-Droid `AllowedAPKSigningKeys` pin) |
| F-Droid repo key + keystore | `~/.baluard/fdroid/` (`config.yml`, `keystore.p12`, `allowed-apk-signing-key`) |
| Play service account | `~/.baluard/play-service-account.json` (production and testing-track release rights; `BALUARD_PLAY_SERVICE_ACCOUNT_JSON` overrides) |

The android build leg owns its env bundle (NDK, cargo-ndk, keystore); launch it through the wrapper, never by hand. The leg asserts its secrets before any long work.

## Steps

1. Launch the build leg: `just build-android`. The wrapper owns `/tmp/leg-android.{log,rc}`; poll with `just legs-status`. When `ANDROID_LEG_UPLOAD` is not `0`, the leg finishes by running `just play-submit-all` to release the AAB to production and verify the production track read-back. Gate: `just build-android`.
2. Confirm the APK `versionCode` increased. Formula: `major*1000000 + minor*1000 + patch`. A burned code fails the Play upload pool check, not the build.
3. Run the shared package pipeline: `just release-repositories`. Stage 3 (`fdroid-stage`) verifies application ID, signing certificate, and `versionName`, signs the APK into `repo-out/fdroid/repo`, and regenerates the indexes. Gate: `just release-repositories`.
4. Review, commit, and push the `../baluard-packages` diff. The pipeline never commits. The served F-Droid index moves only on that push.
5. Prove the served index: fetch `https://packages.baluard.app/fdroid/repo/index.xml` and read the `versioncode` child elements. The repo keeps exactly the newest three APKs; the new `versionCode` must appear. Gate: `bash scripts/verify-release-live.sh <tag> --packages-sha <packages-sha>` covers this check.
6. Play release: already executed by `just build-android` when `ANDROID_LEG_UPLOAD` is not `0`. To rerun manually: `just play-submit-all`. Set `BALUARD_PLAY_TRACK=internal|alpha|beta` to release to another track instead of production. Release notes come from `BALUARD_PLAY_RELEASE_NOTES` or the matching CHANGELOG section (500-character Play limit). The recipe uploads the AAB, then reads the target track back and fails when it does not serve the workspace versionCode. Gate: `just play-submit-all`.
7. Close-out read-back: `just play-tracks` must print the new versionCode on the release track (production by default). Gate: `just play-tracks`.

## Traps

- The F-Droid `index.xml` carries `versioncode` as child elements, not XML attributes. Attribute-shaped greps read nothing.
- The signed index jars (`entry.jar`, `index-v1.jar`) must ride every publish. A global `*.jar` ignore once served them 404; the package repo `.gitignore` carries the `!fdroid/repo/*.jar` negation. Never drop it, never publish `fdroid/` without the jars.
- Mobile-target cfg gaps surface only on this leg. An ungated caller of a cfg-split function compiles clean on desktop hosts and dies E0425 on `aarch64-linux-android`. A host `cargo check --target aarch64-linux-android` proves nothing; ring's build script needs the leg's NDK env. The only verification is rerunning the leg.
- The leg regenerates the mobile UniFFI binding. Review the diff as content: the committed copy can predate a real catch-up. Commit the regenerated file; do not revert it.
- Production is the default Play target. `BALUARD_PLAY_TRACK=internal|alpha|beta` selects another track alone. Production country availability is Console-managed; the API cannot set it.

## Teardown

- Kill the Android emulator the e2e leg started: `adb emu kill`.
- Clear the leg guards: `/tmp/leg-android.log` and `/tmp/leg-android.rc`.
- Confirm `just play-tracks` and the F-Droid index both read the new versionCode before declaring the platform done.
