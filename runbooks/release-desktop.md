---
title: "Release: Desktop"
type: runbook
status: active
created: 2026-12-09
updated: 2026-12-16
owners:
  - Esteban
artifact: "deb, rpm, AppImage, NSIS setup.exe, portable zip, Developer ID signed notarized macOS zip, notarized stapled macOS dmg, NMH manifests; desktop updater channel manifests"
components:
  - baluard
description: "Builds the three desktop legs and serves the packages, the GitHub upload set, and the desktop update channels."
tags: [runbook, release, desktop]
contract:
  stable:
    - kind: cli
      id: just desktop-build
      note: The Linux leg; sidecars, deb, rpm, AppImage, and NMH manifests in one recipe.
    - kind: cli
      id: just desktop-windows
      note: The Windows leg; cargo-xwin sidecars, NSIS setup exe, portable zip.
    - kind: cli
      id: just release-post-checks
      note: Fails on missing sidecars, placeholder client IDs, NMH manifests, and store APK version.
    - kind: cli
      id: just smoke-pkg
      note: Container smoke for the built package; takes a PATH, not a type keyword.
    - kind: cli
      id: just release-stage
      note: Maps dist/ into the stable-name upload set and signs SHA256SUMS.
    - kind: cli
      id: just updates-publish
      note: Generates and verifies the channel manifest, then moves the channel release atomically.
    - kind: cli
      id: just release-publish
      note: Creates the GitHub release, uploads the stable set, and runs the pre-publish live gate.
---

# Release: Desktop

## Overview

Ships the desktop surfaces: Linux (`.deb`, `.rpm`, `.AppImage`), Windows (NSIS `setup.exe` + portable zip), and macOS (`.app` zip plus `.dmg`, Developer ID signed and notarized). It also ships the native-messaging host manifests and serves the desktop updater channels. Distribution: GitHub Releases with stable asset names, apt/dnf repositories at `packages.baluard.app`, and the in-app updater against the `updates-stable` channel. Run after the shared spine steps ([release-protocol.md](pylos://references/release-protocol.md)): preflight, version bump, changelog.

## Preconditions

| Secret / input | Location | Feeds |
|---|---|---|
| Updater minisign key | `~/.tauri/baluard-updater.key` | `.sig` sidecars, `SHA256SUMS`, updater bundles; public key pinned in `tauri.conf.json` |
| Patched xorriso | `~/Apps/xorriso-patched/bin/xorriso` (`XORRISO_BIN` overrides) | The dmg volume; stock xorriso writes `'????'` FinderInfo that breaks code signing (ADR 0126) |
| libdmg tools | `~/.local/bin/dmg`, `~/.local/bin/hdutil` | dmg volume build and battery; clone pinned at `scripts/dmg/README.md` |
| Release GPG key | `~/.baluard/release-gnupg` | apt and dnf metadata |
| `TAURI_SIGNING_PRIVATE_KEY` | environment | Windows updater signing; the NSIS leg dies at signing without it |
| `BALUARD_CHROME_EXTENSION_ID` | `~/.config/environment.d/baluard.conf` | Baked into NMH manifests at build time; unset means `baluard-unconfigured`, which can never match a real extension |
| WebView2 pin | refreshed by `just wv2-refresh` | Portable zip bootstrapper |

Check libgit2-sys releases before each release (`just dep-freshness`): Linux binaries statically embed libgit2, so security patches arrive via `cargo update` on libgit2-sys, not distro updates.

## Steps

1. Launch the three build legs: `just build-linux`, `just build-windows`, `just build-macos`. Each wrapper owns `/tmp/leg-<leg>.{log,rc}` and asserts its secrets first; poll with `just legs-status`. The Linux leg produces deb/rpm/AppImage plus the CLI zip. The macOS leg runs `scripts/build-macos-aarch64-deliverable.sh` under cargo-zigbuild. It signs Developer ID, notarizes, staples, and writes the release zip and the stapled updater payload. Then it calls `scripts/build-macos-dmg.sh`. That script builds, signs, notarizes, and staples `dist/Baluard_<version>_aarch64.dmg` on its own. Decision ADR 0126 records the recipe. `scripts/dmg/README.md` carries the re-bake steps. Rerun the macOS leg alone after the other legs settle when they raced (see Traps).
2. Refresh the WebView2 pin when a new version exists: `just wv2-refresh --check`, then apply. The apply path refuses a version move whose bytes match the old hash.
3. Post-leg checks: `just release-post-checks <version>`. Gate: `just release-post-checks`.
4. Package smoke: `just smoke-pkg deb` with the artifact PATH (deb container), and the rpm equivalent on fedora:43. Gate: `just smoke-pkg`.
5. Run the shared package pipeline: `just release-repositories` (starts with `dist-collect`, signs, builds apt/dnf/Arch trees, syncs `../baluard-packages`). Gate: `just release-repositories`.
6. Review, commit, and push the `../baluard-packages` diff. This publishes `packages.baluard.app`.
7. Stage the GitHub upload set: `just release-stage` (stable names, signed `SHA256SUMS`, stamped updater sigs). Gate: `just release-stage`.
8. Publish the release: `just release-publish <tag> <notes-file>` (approved verbatim, closer rule enforced; ends printing the follow-up gate). Confirm `gh release view <tag> --json isDraft -q .isDraft` is `false`: a Draft release returns HTTP 404 on every asset download and breaks the in-app updater. Gate: `just release-publish`.
9. Publish the update channels: `just updates-publish <X.Y.Z>`. The recipe reads the published release body, so this runs after step 8. Never re-save the release as a Draft in the GitHub UI after this step. Clicking "Save draft" instead of "Update release" leaves `updates-stable/latest.json` pointing at 404 URLs, as happened in 0.19.0. Gate: `just updates-publish`.
10. Master gate: `bash scripts/verify-release-live.sh <tag> --packages-sha <packages-sha>` (full 40-char SHA). Must pass 0 failed, 0 warned.
11. Run the extension verdicts and Play read-backs from the sibling runbooks, then the spine teardown.

## Update channels

| Surface | How users get updates |
|---|---|
| Linux AppImage | In-app updater polling `updates-stable` / `updates-beta` (`latest.json` on those fixed releases); deb/rpm stay repository-managed |
| macOS | In-app updater through the `darwin-aarch64` manifest key (signed `.app.tar.gz`); the zip and the dmg are for first installs. The dmg is install-only: it never enters any channel manifest (ADR 0126) |
| Windows | In-app updater through the `windows-x86_64` manifest key (signed setup exe) |

`requireSignedVersion` stays `true`: signatures carry the `version:` trusted comment stamp, without which the plugin refuses every install with `MissingSignedVersion`. The channel manifest is the only mutable piece; versioned releases are immutable. The client refuses any manifest whose `pub_date` is older than 30 days. A rolled-back channel goes quiet within a month. `--force` rollback works only inside that window.

## Traps

- The three legs race on `desktop/dist`. The Windows leg clears `dist/` while the macOS zigbuild reads hashed assets. The macOS leg dies on a missing `_template-*.js`. Rerun the macOS leg alone after the others settle (rc=0 warm).
- A desktop binary built outside the release legs paints a solid black window: bare `cargo build --release` lacks the Tauri CLI environment. The only runnable manual rebuild is `cd desktop && npm run tauri build -- --no-bundle`. Never read that black window as a UI regression.
- A cargo no-op build restores a missing binary as a hardlink to its `deps/` artifact with the original mtime. Remove the matching `deps/<bin>-*` artifacts too, or clean the package target dir.
- `e2e-desktop` refuses to start without `desktop/src-tauri/target/debug/baluard-desktop`; the recipe names the exact build command.
- The deb container smoke needs `universe` enabled first: bare `ubuntu:24.04` cannot resolve libwebkit2gtk and dies rc=100 before testing anything.
- `just smoke-pkg` takes a PATH to a built package, not a type keyword. On a foreign host, replicate the CI matrix in containers (`podman run --network host`, repo at `/work:Z`).
- The NSIS installer needs the forked template (`desktop/src-tauri/installer.nsi`); re-sync against the bundler version with `just nsis-fork-diff`.
- iroh 0.35 pins `netwatch 0.5`. Its macOS route monitor needs the vendored patch under `vendor/netwatch`, wired in BOTH the root and desktop/src-tauri Cargo.toml. A netwatch-touching dependency change requires rerunning the macOS leg. A host `cargo check` never compiles the macOS-only `bsd.rs`.
- Replacing an updater payload at the same version needs four actions. Re-stamp its `.sig`, re-upload the asset with the sig and `SHA256SUMS`, and regenerate the manifest. The update path stays broken until all four land.
- The dmg joins the release as `Baluard-arm64.dmg` with a version-stamped `.dmg.sig` sidecar, both mapped by `stage-release-assets.sh`; `SHA256SUMS` covers them. The dmg sig is stamped by `sign-updater-sigs.sh` during staging, not an updater payload. Staging fails when the dmg or its sig is missing: `Baluard-arm64.dmg(.sig)` sit in `STABLE_REQUIRE`.
- `verify-release-live.sh` range-probes the dmg like every stable asset. A macOS leg that skipped the dmg step makes the master gate fail, not the stage.
- The dmg needs the patched xorriso; stock xorriso poisons the volume with `'????'` FinderInfo and Apple rejects the notarization. The script's volume battery also refuses a `'????'` volume outright.
- Re-attaching a rebuilt dmg to an already-published release: download the full asset set fresh. Count the files; `gh release download` skips big assets silently on a network flake. Delete `SHA256SUMS*`, re-run `sign-updater-sigs.sh`, re-sum. Then re-sign sums, re-sign the PQ anchor, and upload the five files with `--clobber`. Never sum with `SHA256SUMS`/`.sig`/`.pqsig` present.
- A leg that assembles inside `dist/` must clean its staging directory, or the residue joins the stage audit's prune list. The audit refusing unknown files is the feature.
- Leaving or re-saving a release as a Draft (`isDraft: true`) breaks every client updater with `404 Not Found`. GitHub serves 404 for unauthenticated asset downloads on drafts. `updates-stable/latest.json` still advertises the version (0.19.0 incident). Always use `just release-publish` (`--latest`, not draft). Never click "Save draft" when editing release notes in GitHub UI. Verify `isDraft == false` plus `verify-release-live.sh` 0 failed before closing out.

## Known gaps

- macOS signing runs on the Linux release host via rcodesign. The Developer ID p12 and ASC API key live in `~/Dev/Sign-Keys-Certs/baluard/`. Notary polling tolerates the flapping IPv6 route to Apple. Gatekeeper opens the notarized download without a warning.
- Per-release dmg check: after publish, download `Baluard-arm64.dmg` from the release. Run `stapler validate <dmg>` over SSH on the `macos-sequoia` VM. Then mount it and confirm the Finder window. Check: icons at the band positions, arrow and guidance text visible, labels readable on the light band. Sequoia ignores the `bwsp` bar-suppression keys, so the path and status bars still render; the art clears them. The `.DS_Store` is generated on Linux. Re-verify layout after any `dsstore-gen` or `background.svg` change on a real Mac (dark mode), not the VM.
- Windows: no MSI (WiX is Windows-only); no Authenticode, so SmartScreen warns. Clean machines need `VC_redist.x64.exe` first; release notes carry this.
- The Windows installer was verified interactively on the smoke VM. A non-interactive start exits 123 before any UI. That is a launch-context artifact, not an installer bug.

## Teardown

- Shut down the quickemu VMs the release machinery used (`windows-11`, `macos-sequoia`, each owning a `swtpm` child).
- Stop any `baluard-*` podman containers from smoke runs.
- Clear `/tmp/leg-*` guards and logs.
- Confirm `scripts/verify-release-live.sh` reads 0 failed, 0 warned before declaring the platform done.
