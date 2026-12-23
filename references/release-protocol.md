---
title: "Release protocol"
type: reference
status: active
created: 2026-11-01
updated: 2026-12-13
owners:
  - Esteban
description: "Shared spine for a Baluard release: bump, keys, shared pipeline, staging, publication, live verification. Platform flows live in the runbooks."
tags: [reference, dev]
---

# Release protocol

This page is the shared spine of a Baluard release. It covers the steps every platform shares and the invariants that keep the seven version sources and the channels in lockstep. Each platform has its own runbook in `runbooks/`; run it after the spine steps. All commands run from the repository root. The staging directory is `./dist` (gitignored). Store IDs and credentials live outside the repository; this page records names, locations, and the order of operations so a release never requires archaeology.

## Platform runbooks

| Runbook | Ships | Core gates |
|---|---|---|
| [release-android.md](../runbooks/release-android.md) | F-Droid APK, Play AAB (production by default; track override), GitHub APK | `build-android`, `release-repositories`, `play-submit-all`, `play-tracks` |
| [release-ios.md](../runbooks/release-ios.md) | TestFlight and App Store `.ipa` from the macOS Xcode archive (auto review submit); Linux xtool dev validation IPA | `ios-xcframework`, `ios-bindings` |
| [release-ios-linux.md](../runbooks/release-ios-linux.md) | Store `.ipa` built, uploaded, and submitted for review from Linux; framework links on the macOS VM | `build-ios-linux` |
| [release-desktop.md](../runbooks/release-desktop.md) | deb, rpm, AppImage, setup exe, portable zip, macOS zip, update channels | `desktop-build`, `desktop-windows`, `release-stage`, `updates-publish`, `release-publish` |
| [release-extensions.md](../runbooks/release-extensions.md) | Chrome Web Store and AMO submissions | `ext-package`, `ext-submit`, `ext-verdicts` |
| [release-cli.md](../runbooks/release-cli.md) | `Baluard-cli-amd64.zip` GitHub asset | `build-release`, `release` |

## Variants map

| Variant | Distribution channel |
|---|---|
| Core, daemon, CLI (Rust workspace) | Inside every desktop package; standalone zip archive via `just release` |
| Desktop Linux | apt and dnf repositories at `packages.baluard.app`, GitHub Releases |
| Desktop macOS | GitHub Releases: `Baluard-macos-aarch64.zip` and `Baluard-arm64.dmg`; Developer ID signed, notarized, stapled on the Linux host (ADR 0126 for the dmg) |
| Desktop Windows | GitHub Releases; cross-built on Linux with cargo-xwin; MSI stays Windows-only |
| Browser extensions | Chrome Web Store and AMO, store-managed auto-update |
| Native messaging host | Inside the deb and rpm with system-wide manifests; dev installs use `just install-nmh-manifest` |
| Mobile Android | GitHub Releases and the F-Droid repository at `packages.baluard.app/fdroid/repo/` |
| Mobile iOS | App Store Connect / TestFlight; the Linux store pipeline (`just build-ios-linux`) ships without a Mac |

## Version bump

Run `just bump-version X.Y.Z` first. It moves every version source in one pass and refuses non-semver or non-increasing versions:

| Source | What it drives |
|---|---|
| `Cargo.toml` (`[workspace.package]`) | All workspace crates |
| `desktop/src-tauri/Cargo.toml` | Desktop package version; drives deb/rpm/dmg file names (its own workspace root, easy to miss) |
| `desktop/package.json` | Desktop UI package |
| `browser/shared/package.json` | Extension build package |
| `browser/shared/manifest.base.json` | Extension manifest version (single source for both stores) |
| `mobile/androidApp/build.gradle.kts` | `versionName` and `versionCode` (`major*1000000 + minor*1000 + patch`) |
| `mobile/.../i18n/Strings{En,Es,Fr,Pt}.kt` | Mobile about-screen string (all four locales in lockstep) |

The recipe then rebuilds the committed extension dists so the bump commit carries fresh dists. The B11 rule: `browser/<store>/dist` artifacts are committed and must never go stale. The recipe does not touch the lock files. Run `cargo update -w` in the root workspace and in `desktop/src-tauri` after the bump. 0.19.0 shipped stale 0.18.2 locks until that step. The iOS pbxproj sits outside the recipe too. Sed `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` in `mobile/iosApp/Baluard.xcodeproj/project.pbxproj` each cycle. ASC refuses a reused build number with a duplicate-version error. Commit the version sources, the locks, the pbxproj, and the rebuilt dists together.

## Multi-surface policy

One version for everything: `bump-version` moves all seven sources together, so no variant ever diverges. Every GitHub release ships the full stable-name asset set, including surfaces whose code did not change, because version strings are baked into the binaries. The desktop updates manifest is republished each release so users keep receiving updates, and F-Droid always receives the new versionCode APK. The per-surface gate applies only to store submissions: submit to the Chrome Web Store or AMO only when the extension bundle actually changed. Never stack a new store version on a listing that is still in review; wait for the verdict first.

## Keys and credentials

Everything that signs lives outside the repository; passphrases and key backups live in the owner's Baluard vault. Losing any of these orphans the matching channel.

| Secret | Location | Signs |
|---|---|---|
| Updater minisign key | `~/.tauri/baluard-updater.key` | Release artifacts (`.sig` sidecars, `SHA256SUMS`) and desktop updater bundles; public key pinned in `tauri.conf.json` |
| Release GPG key | `~/.baluard/release-gnupg` | apt and dnf repository metadata; fingerprint `223310EA BF1A B6FE E6BD DF3E 2A53 1D54 E6D7 4804` |
| F-Droid repo key + APK keystore | `~/.baluard/fdroid/` (`config.yml`, `keystore.p12`, `allowed-apk-signing-key`) | APK and F-Droid indexes; repo fingerprint `1CE90DCFE0FB1003F2F66999257B5E6F074E46EE453FB0D44F8CF8E13E6EEAAB` |
| Android upload keystore | `~/.baluard/baluard-android-upload.keystore` (mode 600, RSA 4096, alias `baluard-upload`; passphrase backed up in the owner's Baluard vault) | Release APKs and the Play AAB; the same certificate is the Play app signing key (PEPK-transferred, matching the F-Droid pin) |
| Play service account | `~/.baluard/play-service-account.json` (mode 600; production and testing-track release rights) | Google Play uploads; `BALUARD_PLAY_SERVICE_ACCOUNT_JSON` overrides the path |
| Chrome Web Store OAuth | `~/.secrets` plus an off-machine copy (`BALUARD_CHROME_CLIENT_ID`, `BALUARD_CHROME_CLIENT_SECRET`, `BALUARD_CHROME_REFRESH_TOKEN`) | Store API uploads; export into the environment only when running `just ext-submit` |
| Chrome CRX upload key | `~/.baluard/chrome-web-store/chrome-crx-upload.key` (mode 600; private backed up off this machine) | `BALUARD_CHROME_CRX_KEY` overrides; ext-submit signs CRX3 uploads |
| AMO JWT keys | `~/.secrets` plus an off-machine copy (`BALUARD_AMO_JWT_KEY`, `BALUARD_AMO_JWT_SECRET`) | `web-ext sign` submissions |
| ASC API key (iOS) | Outside the repo; Key ID `785T7JSXTB` | xcodebuild archive/export and `asc` uploads |

Non-secret store identifiers live on the release box in `~/.config/environment.d/baluard.conf` (mode 600, read at login):

```sh
BALUARD_CHROME_EXTENSION_ID=nmkmfkmdhbifkjdhioejeoegcjpaiijl
BALUARD_CHROME_PUBLISHER_ID=d6e3a68c-a6f3-4359-9769-9fd105198720
BALUARD_GITLAB_CLIENT_ID=<gitlab application id>
BALUARD_CODEBERG_CLIENT_ID=<codeberg client id>
```

`BALUARD_CHROME_EXTENSION_ID` is consumed at desktop build time: `scripts/build-nmh-manifests.sh` bakes it into the chrome, chromium, and edge host manifests that the deb and rpm install system-wide. Unset, it falls back to a `baluard-unconfigured` placeholder origin that can never match a real extension; never ship packages built without the real ID. `BALUARD_GITLAB_CLIENT_ID` and `BALUARD_CODEBERG_CLIENT_ID` (public identifiers, not secrets) bake into the daemon, CLI, desktop bundle, and mobile native lib via `option_env!`. Unset, the build keeps `REPLACE_WITH_*` placeholders and the OAuth flows refuse to start with a plain-language error. A terminal opened before the environment changed needs a re-login, or prefix the variables for one-off runs.

## Build legs

Plan the legs before the gates. The release board lists every leg from the runbook table. Default legs: linux, windows, macos, android, and iOS (`build-ios-linux`). Add the extension leg when the bundle changed (the per-surface gate). iOS is a default leg, not an opt-in. 0.19.0's plan omitted it twice and Esteban caught both omissions. Create the board from the runbook table, never from the last cycle's board.

The detached wrappers own each leg's env bundle: `just build-linux` / `build-windows` / `build-android` / `build-macos` / `build-ios` / `build-ios-linux`. Logs and exit codes land in `/tmp/leg-<leg>.{log,rc}`; `just legs-status` polls. Each leg asserts the secret variables it needs before any long work and unsets the store-submission credentials for unrelated stores. The mobile legs include store release by default. `just build-android` ends with `just play-submit-all` (production release and read-back; `BALUARD_PLAY_TRACK` overrides the track, `ANDROID_LEG_UPLOAD=0` skips). `just build-ios` and `just build-ios-linux` end with `scripts/asc-submit-ios.sh` (wait, version, `whatsNew`, validate, App Review submit). Set `IOS_LEG_UPLOAD=0` to skip on Linux. The recipes wrap the commands each platform runbook names, so a relaunch cannot silently drop half of an env bundle. The legs run in parallel; see each runbook's Traps for cross-leg races.

## Shared pipeline

Start every release with `just release-preflight`: all four workspace repos (baluard, baluard-org, baluard-packages, baluard-docs) must read AHEAD=0, BEHIND=0, DIRTY=0 before anything runs. Then sweep `git log <last-tag>..HEAD` against the changelog, and cut only when `just changelog-check <tag>` passes after the cut. Verify every bullet against the shipped behavior before the cut. 0.19.0's draft carried one false claim about approvals surviving restarts; we softened it to verified wording. Changelog sections take the UTC date: run `date -u` at cut time instead of trusting the wall clock. If a repair lands after the cut, force-move the tag to the commit the platform artifacts actually build from. 0.7.3 moved twice as lint repairs landed after the first cut.

Build the platform legs first, then run one command:

```sh
just release-repositories
```

Stage order, fail-fast (any failure stops the pipeline):

1. `dist-collect`: copies the four desktop bundles into `./dist` and removes the previous release's loose files. It refuses to delete anything when a bundle is missing (the build legs never write `dist/` themselves).
2. `ext-package`: rebuilds both extension dists, refuses drift against the committed dists, writes the store zips.
3. `fdroid-stage`: verifies the APK (application ID, signing certificate, `versionName`), signs it into `repo-out/fdroid/repo`, regenerates the F-Droid indexes.
4. `release-sign`: minisign sidecars plus signed `SHA256SUMS` over `./dist` (covers `.AppImage`, `.deb`, `.rpm`, `.zip`). It refuses any file whose version differs from the workspace version.
5. `repo-stage`: builds the apt, dnf, and Arch (pacman) trees into `repo-out` (GPG-signed metadata; already-signed RPMs are not signed twice). Package history persists in `~/.baluard/linux-repo-history/`. The Arch leg rebuilds the pacman database from scratch and refreshes `aur/` for the AUR submission.
6. `repo-sync`: publishes `repo-out` to the package site checkout `../baluard-packages` (`baluard-org/baluard-packages`; `packages.baluard.app` serves it as a custom domain). It removes stale generated files and leaves author-owned files untouched.

The pipeline stops there: the diffs land uncommitted in both checkouts, and publication is the manual review, commit, and push of those diffs. 0.8.0's `repo-sync` once left `baluard-packages` one commit ahead for exactly this review. The pipeline never commits or pushes. A push of `baluard-packages` main is what updates `packages.baluard.app`: the apt, dnf, and Arch trees and the F-Droid repository. All are served from that one site repo. The audit that catches anything at the end: `git -C ../baluard-packages status -uall | grep <version>` must list new blobs under `pool/`, `rpms/`, `arch/`, and `fdroid/`. A diff carrying only metadata and retention churn means the artifacts never arrived.

## GitHub release staging

The published release carries ONLY stable, unversioned asset names, so the site's `releases/latest/download/<name>` links always track the newest release. No file exists twice on the release. Stage the upload set after `release-repositories`:

```sh
just release-stage
```

`scripts/stage-release-assets.sh` copies `./dist` artifacts into `release-upload/` under the stable mapping (`Baluard-amd64.AppImage`, `Baluard-amd64.deb`, `Baluard-amd64.rpm`, `Baluard-amd64-setup.exe`, `Baluard-amd64-portable.zip`, `Baluard-cli-amd64.tar.gz`, `Baluard-android.apk`, `Baluard-extension-chrome.zip`, `Baluard-extension-firefox.zip`, `Baluard-macos-aarch64.zip`, `Baluard-arm64.dmg`). It signs `SHA256SUMS` with the updater minisign key. It fails loudly on target collisions, unmapped files, wrong-arch or stale-version strays, or a missing `--require` entry. Two signed `SHA256SUMS` files exist by design: `dist/` carries the versioned-name set the apt/dnf repo build consumes. `release-upload/` carries the stable-name set for the GitHub release. The version-stamped `.sig` sidecars cover the updater payloads (AppImage, setup exe, app.tar.gz) and the dmg (`Baluard-arm64.dmg.sig`, install-only, stamped by the same pass). The staging also carries the committed `updater.pub` so the README's manual checksum-verification flow works against the release page. The versioned names stay required locally: the apt/dnf pools, the extension submit flow, and the CI artifacts all consume them.

Wiring a new stable release asset is four edits in one pass. The four edits: the stage mapping table, the `STABLE_ASSETS` require list in `release-common.sh`, the `collect-dist` required-bundles gate, and the affected script-test fixtures. 0.8.0 shipped the portable zip as site-first-class and collect-gated, yet `release-stage` still refused the stage because the mapping and require entries were missing.

## Release publication

Release notes are approved verbatim before `gh release create`, and the live-verify gate checks the published body against the closer. Every release body ends with one blank line and then exactly `As always, thanks for trying Baluard :)` on its own line. No leading word, no variants; the phrase lives in release bodies only.

Run `just updates-publish <tag>` only after the release exists and is published (`isDraft: false`): the recipe reads the published release body, so it fails before publication. Never leave or re-save the release as a Draft (for example via "Save draft" in the GitHub UI) once `updates-stable/latest.json` is live. GitHub returns 404 for unauthenticated asset downloads on drafts, breaking every client's in-app updater (0.19.0 incident). Always verify `gh release view <tag> --json isDraft -q .isDraft` is `false` and run `scripts/verify-release-live.sh <tag> --packages-sha <sha>`. 0.19.0 surfaced both the ordering constraint and the draft-404 trap; the desktop runbook reflects both.

Upload with `just release-publish <tag> <notes-file>`. It pre-flights the notes against the closer rules and the workspace version. It refuses an upload set not staged for exactly the tag via the `.staged-version` marker `release-stage` writes. Presence checks alone cannot tell a fresh set from the previous cycle's leftovers; that is how 0.8.1 briefly published with 0.8.0 bytes. It creates the release as latest, uploads the stable set, and ends printing the follow-up full-gate command. The bare alternative is `gh release upload <tag> --clobber release-upload/*`; keep versioned names out of the release.

## Live verification

`scripts/verify-release-live.sh <tag>` is the master gate. Plain checks are 206-range presence probes over the stable names. `--deep` downloads the signed `SHA256SUMS`, verifies its minisign signature against the repo's `updater.pub`, and checksums the assets. The default set is everything but the portable zip; `--all`, `--checksum <name>`, and `--only` adjust the set. Checksums refuse to run against sums whose signature did not verify; deep mode proves the release is the bytes we signed. `--pre-publish` runs right after `release-publish` and reports the packages/F-Droid/apt/updates-channel gates as postponed WARNs instead of probing artifacts that cannot exist yet. The full gate runs after the packages republish and the channel manifest: `scripts/verify-release-live.sh <tag> --packages-sha <sha>`. `--packages-sha` wants the full 40-char commit SHA; a short sha errors before any check runs. A release is not done until this gate reads 0 failed, 0 warned.

## Store close-out

Store close-out is part of the release order, not optional tail work. 0.8.1 shipped with every channel carrying the new version while Play still served the old one. `just play-submit` was documented, but no step in the pipeline ran it. End every release with the store read-backs from the runbooks: `just ext-verdicts` for the listings and `just play-tracks` for the release track. Both fail loudly while a store lags. Resource teardown follows close-out, always: the 0.8.7 close-out left the Android emulator and the macOS smoke VM running for days. Once close-out reads pass, shut down everything the release machinery started. The list: emulator, quickemu VMs under `~/vms`, `baluard-*` podman containers, harness scratch dirs, `/tmp/leg-*` guards and logs. Kill the macOS VM with `quickemu-vnc --vm <vm>.conf --kill` run from `~/vms`; the command refuses the config from any other directory.

## Pre-release checklist

1. `just check` green (fmt, clippy, audit, tests, build). On the release box that means the host-safe subset only. The full test suite must run in isolation, in the prebuilt container (`podman run --rm --userns=keep-id` with the repo mounted `:Z`). Use image `localhost/baluard-test:4` and `BALUARD_DISABLE_KEYRING=1`. `--userns=keep-id` is required: as root, DAC-mode test injections silently pass and the portable-launcher rollback test panics. Full-suite runs need a fresh host-owned target directory under `/home`; keep-id cannot reuse the root-owned cache volume. Keep the target off `/tmp`: its tmpfs quota dies mid-build.
2. `just test-release-scripts` green: the recipe enumerates its hermetic suites — the recipe is the source of truth, not any list.
3. The relevant `e2e` recipes for changed surfaces (`e2e-desktop`, `e2e-android` with `just emulator`, `e2e-extension`, `e2e-extension-firefox`); per-surface steps live in the runbooks. The CLI e2e suite needs `openssh-server` in the container and the daemon binary at the repo-relative `target/debug`. Never set `CARGO_TARGET_DIR` for that suite. Wipe the `baluard-e2e` AVD before the Maestro round: stale userdata makes every launch fail while the install looks fine. Install the Maestro CLI once per box.
4. `just audit` is part of `check` and fails without cargo-audit (escape: `BALUARD_SKIP_AUDIT=1`). Accepted risks live in `.cargo/audit.toml`, each citing an ADR. The rsa/Marvin acceptance is ADR 0111 and the dependency-major backlog is ADR 0115. An ignore entry without an ADR citation is a policy violation.
5. The release gate's `-D warnings` turns every warning deferred as pre-existing during feature work into a hard denial. Cross-target gating needs `--all-targets`. Fix root causes at fold time. Rerun `just check` after any post-gate edit instead of trusting a targeted run that looks clean.

## Release-day gotchas

- Launch long recipes as real background tasks, never as a detached subshell inside a foreground tool call. When the tool call times out, the whole process group dies with it. 0.7.5's `release-repositories` was killed this way mid `repo-stage`.
- The build-leg wrappers refuse to launch when `/tmp/leg-<leg>.log` exists without its `.rc`. A shell redirect like `just build-linux >log 2>&1 &` pre-creates the log and trips the guard. Launch bare, one subshell per leg.
- When polling a leg that was relaunched, compare the `.rc` file's mtime against the log's mtime, not just its existence. A stale `.rc` from a failed prior run makes an existence-only wait loop exit immediately.
- When a release gate fails and you rerun it, copy the failing log aside first. Every rerun writes the same `/tmp` path; 0.7.4 lost the evidence for a once-only `test-release-scripts` failure this way.
- Release builds regenerate committed generated files, and the post-leg dirty sweep must review those diffs as content. 0.8.0's android leg regenerated the mobile UniFFI binding carrying a real catch-up. The preflight `DIRTY=0` gate forces the resolution; committing the regenerated file is the answer, not reverting it.
- Probe release assets by their stable names; download probes must follow redirects (`curl -L`). Bare curls read like failures on the 302 to the signed CDN URL.
- `repo-out/` is wholesale-mirrored into the packages repo by `repo-sync`; a scratch directory staged there ships silently. `sync-site-repos.sh` refuses unexpected top-level entries, so add genuinely new outputs to its known set instead of working around the guard.
- `dist/archive-*/` subtrees are pruned by `release-stage`'s stale-version guard; loose old-version files anywhere else under `dist/` still refuse the stage. `dist-collect` deletes them first, so this guard is the backstop.
- Re-publishing a force-moved tag needs the remote tag deleted first: `git push origin :refs/tags/<tag>`, then push again. The plain re-push dies with `tag already exists in the remote`.
- The Arch leg refreshes `aur/`. Commit it as its own `chore(aur)` commit and push before the iOS leg. That leg's guard refuses dirty or unpushed trees; untracked files count as dirty. Keep `release-notes-<tag>.md` out of the repo tree; move it to `/tmp` before the leg runs.
- Smoke the fresh bundles (`desktop/src-tauri/target/release/bundle/{deb,rpm}`), not `./dist`. Between cycles `dist/` holds the previous release until `dist-collect` replaces it. A smoke run against stale bytes proves nothing. The smokes run inside their distro containers (deb: ubuntu:24.04 with universe; rpm: fedora:43), never on the host.

## Full-verification history

Per-surface mechanics live in the runbooks and their sibling references. See [google-play.md](pylos://references/google-play.md) for the Play rules, [fdroid-repository.md](pylos://references/fdroid-repository.md) for the F-Droid index, [linux-repositories.md](pylos://references/linux-repositories.md) for the apt/dnf summary, and [release-smoke-testing.md](pylos://references/release-smoke-testing.md) for the smoke matrix. The script-enforced mechanics have incident history: wrong channel target, stale `/tmp` file republished, silent `--clobber` no-op, CDN staleness, 0.4.6 serving 0.4.5 for a minute. Those incidents are why `scripts/publish-updates-manifest.sh` backs up the channel and verifies through the API. It hash-polls the served bytes and refuses version mismatches instead of trusting quiet success.
