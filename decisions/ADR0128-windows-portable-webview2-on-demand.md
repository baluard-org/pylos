---
title: "ADR 0128. Windows Portable Detects WebView2 and Installs It on Demand"
type: decision
status: accepted
created: 2026-12-17
updated: 2026-12-17
owners:
  - Esteban
date: 2026-12-17
deciders:
  - Esteban
ticket: []
supersedes: []
artifact: ""
links:
  - repo://baluard/scripts/build-windows-portable.sh
  - repo://baluard/crates/baluard-portable-launcher/src/main.rs
  - repo://baluard/scripts/windows-portable/README.txt
asana: []
description: "The portable zip drops the bundled WebView2 Fixed Version runtime (451 MB to ~37 MB). The launcher checks the machine's WebView2 at startup, warns when absent or below floor, and installs the Evergreen runtime per-user via a bundled Microsoft bootstrapper; an in-folder runtime and the update swap gain explicit handling so no stale Chromium survives."
tags: [adr, release, windows, portable, webview2]
---

# ADR 0128. Windows Portable Detects WebView2 and Installs It on Demand

> Status: Accepted (2026-12-17)

## Context

The Windows portable zip (`Baluard_<version>_x64-portable.zip`) weighs 451 MB at 0.20.2, 985 MB unpacked. Baluard's own code is roughly 35 MB of the compressed payload. The two largest binaries: `baluard-daemon.exe` 50 MB, `baluard.exe` 24 MB. The rest: `baluard-desktop.exe` 10 MB, `baluard-nmh.exe` 5.6 MB, `baluard-portable.exe` 0.3 MB.

The runtime is bundled so the zip runs with no system WebView, even offline. The documented platform is Windows 11 x64 (`scripts/windows-portable/README.txt`). It ships the Evergreen WebView2 runtime with the OS. The remaining runtime-less population is small: stripped images, enterprises with Windows Update blocked, and machines frozen below the SDK floor.

A 451 MB download punishes every user to carry Chromium for a small minority. Microsoft's distribution model offers the pieces to serve that minority without bundling a browser for everyone.

## Decision

The portable zip drops the Fixed Version runtime. It bundles the Evergreen Bootstrapper (`MicrosoftEdgeWebview2Setup.exe`, ~2 MB) instead, and the zip drops from 451 MB to roughly 37 MB. The launcher gains a startup WebView gate with these properties:

- The gate runs only for the desktop entry modes (no-args and the `--apply-update` respawn), after the env scrub. It never runs in CLI forwarding mode, where a dialog would hang scripts. It resolves the available runtime version through the WebView2 loader, linked statically into the launcher as a direct `webview2-com-sys` dependency. The crate version is pinned to the same version as `desktop/src-tauri/Cargo.lock`. One crate version defines both the detection code and the SDK floor behind `MIN_WEBVIEW2_VERSION`, so they cannot drift apart.
- The existing in-folder hatch keeps its shape: a `WebView2/` directory next to the executable is used as a fixed runtime. It now gets validated (`msedgewebview2.exe` present) and version-checked like any other runtime. A below-floor folder runtime enters the same dialog path instead of silently winning.
- Version comparison runs against a compile-time `MIN_WEBVIEW2_VERSION`, pinned empirically against the smoke VMs and reviewed at every `webview2-com-sys` bump. The channel suffix of runtime version strings is parsed, not string-compared. Absent and below-floor are distinct states: absent runtime offers install only. Below floor offers install plus "Run anyway". A working frozen runtime may still render the app, and the user owns that risk. Runtime version strings carry Edge channel suffixes, so the parser must not assume pure semver.
- The install offer runs the bundled bootstrapper only after verifying it. The check copies it to a private temp file and locks that handle deny-write. It then runs `WinVerifyTrust` on the locked file. The revocation mode is chosen so the offline default cannot hang the check. The signer subject is pinned to Microsoft, not merely any trusted publisher. Threat model, stated plainly: an attacker who can write the USB folder can already replace `baluard-portable.exe` and `baluard-daemon.exe`. This check covers isolated bootstrapper tampering and nothing more. No hash pin: the aka.ms-sourced bootstrapper has no versioned URL and Microsoft refreshes it. The launcher never elevates itself. A run inside an already-elevated shell produces a per-machine install, and the dialog says so.
- After install, the check re-runs from the top. A policy-frozen machine can exit the bootstrapper 0 without changing the version. The re-check catches that and re-shows the dialog with the failure explained, naming policy blocking as a cause. The install path gets a wait indicator with a timeout and a per-copy mutex. A double-click cannot start two installers. Exact bootstrapper flags and exit-code mapping are plan detail, not decision level.
- The update swap (`--apply-update`) gains the migration step. The new zip no longer ships `WebView2/`, so the migration removes a stale runtime folder of the old build. A 0.20.x user updating in-app cannot keep booting an unpatched Chromium through the in-folder hatch. The swap itself runs under the user's existing (pre-gate) launcher binary. The removal therefore runs at the first gated launch. Bootstrapper plus folder together mark the folder as a leftover bundle. A folder without the bootstrapper is a user escape hatch and stays.
- The desktop app gains its own fallback dialog when environment creation still fails after the gate. The launcher spawns the desktop detached and exits, so a late wry failure is invisible from the launcher process. Registry policy that forces or blocks runtimes stays outside the launcher's control. The loader honors it, and the dialogs report what the loader reports.

Unchanged: `BALUARD_PORTABLE` gating (no browser-bridge registration, no self-update), per-copy pipe naming, the `--apply-update` swap mechanics, and the CLI forwarding entry modes.

## Considered options

- Status quo, bundle the Fixed Version runtime: fully offline and self-contained, at 451 MB per user. Rejected: the weight lands on every user to serve the runtime-less minority. The in-folder hatch preserves that capability for the minority without shipping Chromium to everyone.
- Evergreen-only with no startup gate: smallest zip. But on a runtime-less machine, wry's window creation fails with a cryptic error. The user has no path forward. Rejected: non-technical users must never need a support walkthrough to recover. The product heals itself through the bootstrapper offer.
- Download the Fixed Version cab on first run: keeps an exact version pin and needs no admin. But it is a ~418 MB first-run download, and Microsoft rotates the cab URLs. Rejected.
- Warn-only, direct the user to Microsoft's download page: works, but leaves recovery as a manual chore. The bootstrapper makes it one click. Rejected.
- An env-var escape hatch next to the in-folder one: rejected as redundant (the folder hatch already exists). It also reopens an env-driven redirect to an arbitrary browser binary that `INHERITED_KEYS` deliberately scrubs. A hostile runtime there would see the decrypted vault UI.
- Dynamically loading `WebView2Loader.dll`: the zip ships no loader DLL (the desktop links it statically). Bare-name loading fails on clean machines unless a DLL is shipped and refreshed forever. The resolution path adds a planted-DLL surface to a password manager. Rejected in favor of the statically linked loader. The crate vendors the prebuilt static lib, so the xwin cross-compile is unaffected.
- Reading the registry `pv` value instead of calling the loader: zero new deps. But it approximates what wry resolves at launch: channel preferences, frozen Edge Update state, policy keys. Approximation becomes support tickets. Rejected: the gate exists to predict the loader's answer, so it uses the loader.

## Consequences

- The upside the bundled runtime never had: Evergreen auto-patches Chromium on Microsoft's cadence. The frozen bundle only patched when a Baluard release rebuilt it.
- The zip's no-trace and offline promises narrow. Accepting the install writes outside the Baluard folder (`%LOCALAPPDATA%\Microsoft\EdgeWebView`, HKCU keys, Edge Update tasks) and contacts Microsoft servers. `README.txt` is rewritten accordingly; today it claims nothing outside the folder is ever touched. The zip itself is unsigned, which the README also documents; the bootstrapper signature check covers only the bootstrapper.
- `MIN_WEBVIEW2_VERSION` is a moving constant coupled to `webview2-com-sys`. The launcher crate pins the same version as the desktop lockfile. The release checklist review compares the two lockfiles on every bump, like the provider client IDs.
- Build-script follow-ups, plan level: the cab download and hash pin move behind an opt-in flag. The flag exists only to produce the in-folder escape-hatch runtime, kept honest by a smoke test or deleted. `verify-release-live.sh` and `stage-release-assets.sh` size assumptions update. Acceptance criterion: a clean runtime-less Windows 11 VM where first run offers the install and lands on Evergreen. Windows on ARM64 (x64 emulation) is untested and stays undocumented as supported.
