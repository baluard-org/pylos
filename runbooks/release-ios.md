---
title: "Release: iOS"
type: runbook
status: active
created: 2026-12-09
updated: 2026-12-15
owners:
  - Esteban
artifact: "App Store / TestFlight signed .ipa (Baluard.app + BaluardAutoFill.appex); Linux store .ipa via release-ios-linux; dev-signed Linux validation .ipa"
components:
  - baluard
description: "macOS Xcode archive flow feeding TestFlight/App Store, plus Linux xtool development builds. The Linux store pipeline lives in release-ios-linux."
tags: [runbook, release, ios]
contract:
  stable:
    - kind: cli
      id: just ios-xcframework
      note: Builds the Rust static XCFramework and the Swift UniFFI bindings.
    - kind: cli
      id: just ios-bindings
      note: Regenerates the Swift bindings alone when only bindings moved.
---

# Release: iOS

## Overview

This runbook covers the macOS Xcode archive flow for TestFlight and the App Store, plus Linux xtool development builds. The Linux store pipeline (xtool build, rcodesign signing, upload, and review submit without a Mac) lives in [release-ios-linux.md](pylos://runbooks/release-ios-linux.md). The app ships as `Baluard.app` plus the `BaluardAutoFill.appex` with App Group `group.app.baluard.mobile` and keychain sharing. Run the shared spine steps first ([release-protocol.md](pylos://references/release-protocol.md)).

## Preconditions (distribution, macOS host)

One-time machine state on the Mac (Xcode, Rust Apple targets `aarch64-apple-ios` / `aarch64-apple-ios-sim` / `x86_64-apple-ios`):

- Provisioning profiles for `app.baluard.mobile` and `app.baluard.mobile.autofill` with the App Group, Keychain Sharing `$(AppIdentifierPrefix)app.baluard.shared`, and the autofill credential-provider entitlement enabled.
- A dedicated build keychain (setup below). GUI keychain keys are unreachable over SSH because macOS 27 locks keychains per securityd session.

```bash
security export -k login.keychain-db -t identities -f pkcs12 -P "$p" -o /tmp/identity.p12
security create-keychain -p <build-pass> ~/Library/Keychains/baluard-build.keychain
security import /tmp/identity.p12 -k ~/Library/Keychains/baluard-build.keychain -P "$p" -T /usr/bin/codesign
security set-key-partition-list -S apple-tool:,apple:,apple-signing: -s -k <build-pass> ~/Library/Keychains/baluard-build.keychain
security list-keychains -s ~/Library/Keychains/login.keychain-db ~/Library/Keychains/baluard-build.keychain-db
rm /tmp/identity.p12
```

Import the Apple WWDR intermediates (`AppleWWDRCAG3..6.cer`) into the build keychain, or imported identities show as untrusted. Every SSH session that signs unlocks first: `security unlock-keychain -p <build-pass> ~/Library/Keychains/baluard-build.keychain-db`. The ASC API key lives outside the repo (Key ID `785T7JSXTB`).

## Steps (distribution, macOS archive)

1. Build the Rust static XCFramework and Swift bindings: `just ios-xcframework`. Outputs: `mobile/iosApp/Frameworks/BaluardCore.xcframework` and `mobile/iosApp/BaluardCore/Generated/BaluardCore.swift`. Gate: `just ios-xcframework`.
2. Bump `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `mobile/iosApp/Baluard.xcodeproj/project.pbxproj`. Info.plist reads the build settings, so the pbxproj is the only edit. `ITSAppUsesNonExemptEncryption=false` in `Baluard/Info.plist` answers export compliance from the second build on.
3. Archive and export with `-allowProvisioningUpdates` and the ASC API key (commands below). `-allowProvisioningUpdates` auto-creates profiles and, at export, the Apple Distribution certificate.

```bash
security unlock-keychain -p <build-pass> ~/Library/Keychains/baluard-build.keychain-db
xcodebuild -project mobile/iosApp/Baluard.xcodeproj \
  -scheme Baluard -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath build/Baluard.xcarchive \
  -allowProvisioningUpdates \
  -authenticationKeyPath ~/.appstoreconnect/private_keys/AuthKey_785T7JSXTB.p8 \
  -authenticationKeyID 785T7JSXTB \
  -authenticationKeyIssuerID 2789c7ff-0cd7-4179-9ca2-27e2d1e9bb2c \
  OTHER_CODE_SIGN_FLAGS="--keychain=$HOME/Library/Keychains/baluard-build.keychain-db" \
  archive
xcodebuild -exportArchive \
  -archivePath build/Baluard.xcarchive \
  -exportOptionsPlist mobile/iosApp/ExportOptions.plist \
  -exportPath build/ios-export \
  -allowProvisioningUpdates \
  -authenticationKeyPath ~/.appstoreconnect/private_keys/AuthKey_785T7JSXTB.p8 \
  -authenticationKeyID 785T7JSXTB \
  -authenticationKeyIssuerID 2789c7ff-0cd7-4179-9ca2-27e2d1e9bb2c
```

4. Copy the exported `.ipa` to the Linux host and upload with `asc` (`asc auth login --bypass-keychain` on Linux), then set encryption compliance:

```bash
asc builds upload --app 6844615233 --ipa Baluard.ipa
asc builds update --app 6844615233 --latest --uses-non-exempt-encryption=false
```

5. TestFlight distribution: the **Baluard Internal** internal group picks up every new build automatically. The group carries `hasAccessToAllBuilds=true` and was created once in the ASC web UI. Internal testers need no invite or review. Never attach builds to API-created groups for internal testing. Every API-created group is external. External builds sit behind Beta App Review.
6. App Store Review notes: Baluard is an offline-first, git-native password and passkey manager with no central server. Include a demo vault password. Or note that reviewers can create a vault in-app. Ask them to enable Face ID / Touch ID in Settings. Ask them to test AutoFill and passkeys in Settings > Passwords > Password Options (`BaluardAutoFill`).

## Release the approved version

App Review approves the version, then ASC holds it in PENDING_DEVELOPER_RELEASE. Release it through the API. Proven on 0.20.1 (2026-12-15); no web button needed.

Export the ASC key env: `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_PATH`. Values match the justfile env block. Read the version id with `GET /v1/apps/6844615233/appStoreVersions?filter[platform]=IOS`. Then POST one release request:

```python
# asc.call comes from asc.py, loaded like the justfile does.
asc.call('POST', '/v1/appStoreVersionReleaseRequests', {
    'data': {
        'type': 'appStoreVersionReleaseRequests',
        'relationships': {'appStoreVersion': {'data': {'type': 'appStoreVersions', 'id': '<versionId>'}}},
    }
})
```

The state flips to `READY_FOR_SALE` within seconds. Re-run the GET to confirm.

Do not flip `releaseType` to `AFTER_APPROVAL`: the API rejects that PATCH in PENDING_DEVELOPER_RELEASE with HTTP 409. The release request endpoint is the only API route.

## Automated leg

`just build-ios` runs the distribution flow as a release leg. The leg refuses a dirty or unpushed tree. It refuses `MARKETING_VERSION` drift against the workspace version. It reads the Mac keychain password from `~/.secrets` (`BALUARD_MACOS_KEYCHAIN_PASS`). On the Mac it pulls, archives, and exports. It then checks the exported ipa version against the workspace version before the ASC upload. After upload, the leg runs `scripts/asc-submit-ios.sh`. The script waits for processing, sets `usesNonExemptEncryption=false`, and creates or updates the App Store version. It copies metadata from the latest live version, updates `whatsNew` per locale (`IOS_WHATS_NEW_FILE` or `CHANGELOG.md`), validates, and submits for App Review. After approval, release the version through the API above.

The archive gates grep the Mac build logs instead of trusting a piped tail. A masked archive failure exports the stale xcarchive and looks green. This was hit for real on 0.18.0. The export produced a 0.17.3 ipa because the 0.18.0 build had failed on a Kotlin/Native compile error.

## Linux development and validation builds (xtool)

First proven on 0.17.4 (2026-12-08). Requires xtool 2.0.0-beta or later; stable xtool builds SwiftPM packages only, never Xcode projects.

One-time machine state (ATTD-Zenless):

| Tool | Location | Notes |
|---|---|---|
| xtool beta | `~/Apps/xtool` (AppImage), wrapper `~/.local/bin/xtool` | The wrapper exports `LD_LIBRARY_PATH=$HOME/Apps/xtool/usr/lib`. Update from GitHub releases; tags carry no `v` prefix |
| Swift toolchain | `~/Apps/swift` (swift.org 6.4, fedora41 tarball) | Put `~/Apps/swift/bin` on `PATH`; it also provides `llvm-ar` and `llvm-ranlib` |
| Darwin SDK | `~/.config/xtool/darwin.xtoolsdk` | Build on the Mac: `xtool sdk build /Applications/Xcode.app <out> --arch x86_64`, then `xtool sdk install` here (~3.4 GB) |
| SweetPad actool | `~/Apps/sweetpad-src` | Symlink the binary as `actool` and `ibtool` into `mobile/iosApp/`. Without it the asset-catalog phase fails. Symlinks are machine-local and gitignored |
| Apple auth | `xtool auth login`, mode 0 | ASC API key (Key ID `785T7JSXTB`) |

Build flow on Linux:

1. Build the Rust staticlib: `cargo rustc -p baluard-uniffi --release --crate-type staticlib --no-default-features --target aarch64-apple-ios`. Set `SDKROOT` to the xtoolsdk's `iPhoneOS.sdk`, `RUSTC=$(rustup which rustc)`, `CC_aarch64_apple_ios` to a clang wrapper with `-target arm64-apple-ios17.0 -isysroot <sdk>`, `AR_aarch64_apple_ios=llvm-ar`, `RANLIB_aarch64_apple_ios=llvm-ranlib`.
2. Assemble `mobile/iosApp/Frameworks/BaluardCore.xcframework` by hand (`xcodebuild -create-xcframework` is macOS-only). Content: `ios-arm64/libbaluard_uniffi.a`, `ios-arm64/Headers/{module.modulemap,BaluardCoreFFI.h}`, and an `Info.plist` with `CFBundlePackageType=XFWK`, `XCFrameworkFormatVersion=1.0`, and one `AvailableLibraries` entry (`HeadersPath: Headers`, `LibraryIdentifier: ios-arm64`, `LibraryPath: libbaluard_uniffi.a`, `SupportedArchitectures: [arm64]`, `SupportedPlatform: ios`).
3. Regenerate Swift bindings: `mobile/scripts/regen-bindings.sh --swift` (runs on Linux; writes `iosApp/BaluardCore/Generated/`). Gate: `just ios-bindings`.
4. Build the Kotlin framework on the Mac once: `./gradlew :shared:linkReleaseFrameworkIosArm64`. Kotlin/Native enables Apple-target binaries on macOS hosts only; Linux compiles klibs but cannot link Mach-O. A throwaway copy of `mobile/` with the `androidLibrary` plugin stripped needs no Android SDK (JDK 17). Rsync `BaluardShared.framework` to `mobile/shared/build/xcode-frameworks/Release/iphoneos27.2/` to match `FRAMEWORK_SEARCH_PATHS`. On Linux a host-guarded shim task in `shared/build.gradle.kts` satisfies the Xcode script phase and syncs Compose resources.
5. Build the app: `cd mobile/iosApp && PATH="$HOME/Apps/swift/bin:$PATH" xtool dev build --configuration release`. Output: `xtool/Baluard.app` with the autofill appex, `Assets.car` (SweetPad actool), and Compose resources. First run writes `xtool.yml` and pulls SDK pieces; later builds are incremental.
6. Dev-signed IPA: `xtool dev build --configuration release --ipa --sign`. Limits: xtool mints `IOS_APP_DEVELOPMENT` profiles with bundle IDs rewritten to `XTL-<issuer>.app.baluard.mobile`. It sets `get-task-allow=true` and drops the App Group and autofill entitlements. This IPA is for direct device installs only.

## Traps

- The Swift bindings (`Generated/BaluardCore.swift`), the XCFramework, and the Kotlin framework are all untracked on the Mac. `just build-ios` relinks all three before archiving. A hand-run archive skips them and compiles against whatever December build is still on disk.
- The Kotlin framework header is the protocol source for `IosFfiBridge.swift`. A new uniffi object needs a Swift adapter plus factory methods there (see `SwiftTetherWrapper`), or the archive fails protocol conformance.
- `security list-keychains -s` REPLACES the user's global keychain search list. Always keep `login.keychain-db` in the list, or system daemons spam password prompts.
- macOS 27 requires the bare `apple:` partition entry; `apple-tool:,apple-signing:` alone gives `errSecInternalComponent` over SSH.
- Release Kotlin/Native needs `org.gradle.jvmargs=-Xmx8192M` in `mobile/gradle.properties`; 2048M OOMs the framework compile.
- Homebrew rust shadows the rustup proxy on the Linux host. Export `RUSTC=$(rustup which rustc)` or the build fails with "target may not be installed" despite a correct `rustup target add`.
- OpenSSL `make install_dev` calls `$(RANLIB)` with no operation flag; `llvm-ar` rejects that form. Only `llvm-ranlib` works.
- The Mac's `xtool.app.zip` launches a GUI over SSH and never prints `--version`. The macOS CLI comes from the brew cask `xtool-org/tap/xtool@beta`.
- SwiftBuild swallows shell-script-phase stdout. Debug script phases by writing diagnostics to a file, never by echoing.
- The shim task must check `tasks.findByName(...)` before registering. Without an Xcode environment (plain Android builds) KGP registers a placeholder task under the same name. An unconditional `tasks.register` breaks every Android build.
- `xtool sdk build` accepts `Xcode.app` or `Xcode.xip` and cross-targets the Linux host with `--arch`. The SDK version follows the Mac's Xcode; the Swift 6.4 toolchain pairs fine.

## Teardown

- The ASC upload leaves no local processes; nothing to stop on the Mac beyond closing the session.
- On Linux, clear xtool scratch (`mobile/iosApp/xtool/`, `.bsp/` are gitignored) only when disk pressure demands it; incremental builds reuse them.
- Distribution is done when TestFlight's Baluard Internal group lists the new build with the encryption answer set.
