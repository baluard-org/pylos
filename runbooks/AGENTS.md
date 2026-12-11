---
title: "Runbooks"
type: reference
status: active
---

# Runbooks

This folder holds operational procedures a human or agent executes end to end: release pipelines, CI bootstrap, migrations.

## Rules

- A runbook declares machine-checkable gates in frontmatter `contract.stable`, one per step whose failure must stop the procedure. PYLON084 advises when none exist.
- Gate ids are `kind: cli` with `components:` naming the project whose tree contains the command. A renamed recipe trips PYLON003 before an execution does.
- A `superseded` or `retired` runbook moves into `runbooks/archive/` via `pylos status`. Superseded runbooks are archived, not deleted.
- Prefer step bodies under ASD-STE100: short active-voice sentences, one gate per step.
- Machine state lives in Preconditions; keep per-release flow and one-time setup apart.

## Index

- [release-android.md](release-android.md) - F-Droid APK, Play AAB, GitHub APK.
- [release-ios.md](release-ios.md) - TestFlight distribution (macOS archive); Linux xtool validation IPAs.
- [release-ios-linux.md](release-ios-linux.md) - Linux-only store pipeline (xtool build, ASC API provisioning, rcodesign, chunked upload).
- [release-desktop.md](release-desktop.md) - Linux, Windows, macOS bundles and the update channels.
- [release-extensions.md](release-extensions.md) - Chrome Web Store and AMO submissions.
- [release-cli.md](release-cli.md) - Standalone CLI archive.

The shared spine (version bump, keys, staging, publication, live verification) lives at [../references/release-protocol.md](../references/release-protocol.md).
