---
title: "ADR 0130. Mobile Sync Background Policy"
type: decision
status: accepted
created: 2026-12-21
updated: 2026-12-21
owners:
  - Esteban
date: 2026-12-21
deciders:
  - Esteban
ticket: []
supersedes:
  - ADR0129-mobile-applications.md
description: "Supersedes ADR 0129. Makes Wi-Fi-only a real mobile setting and defaults sync to any connection."
tags: [adr, mobile, sync]
---

# ADR 0130. Mobile Sync Background Policy

> Status: Accepted (2026-12-21). Supersedes ADR 0129 (2026-12-21).

## Context

ADR 0129 moved the mobile nudge policy into the runtime. It kept the background flush ungated, even on a metered network with Wi-Fi-only enabled. It also left Wi-Fi-only on by default. The setting therefore did not match its label, and users could not choose to wait for Wi-Fi.

## Decision

1. All other ADR 0129 terms carry forward.
2. Mobile `wifi_only` defaults to false, so the default is sync on any connection.
3. Runtime `wifi_only` gates both automatic mutation arming and the background flush (`on_background`) on a metered network. `sync_after_change` still gates only automatic mutation arming.
4. A blocked background flush leaves the vault Dirty and keeps pending work. When the policy unblocks, the runtime re-arms the debounce if the vault is Dirty and no live timer exists.
5. Explicit `sync_now` and lifecycle pulls stay ungated. Conflict `NeedsDecision` queueing is unchanged.
6. Desktop and daemon defaults stay unchanged.

## Consequences

Users who enable Wi-Fi-only wait for an unmetered network before automatic sync and the background flush run. Local edits stay on disk and push when the network changes or the user runs manual sync. The default still flushes on backgrounding over any connection.

## References

- `crates/baluard-runtime/src/autosync.rs`
- `mobile/shared/src/commonMain/kotlin/app/baluard/mobile/sync/SyncCoordinator.kt`
- `mobile/shared/src/commonMain/kotlin/app/baluard/mobile/platform/SyncConfigStore.kt`

See also: [Vault](../domain/entities/vault.md).
