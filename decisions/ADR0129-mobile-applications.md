---
title: "ADR 0129. Mobile Applications"
type: decision
status: accepted
created: 2026-12-21
updated: 2026-12-21
owners:
  - Esteban
date: 2026-12-21
deciders:
  - Esteban
ticket: [BL0020]
supersedes:
  - ADR0089-mobile-apps.md
description: "Supersedes ADR 0089. Mobile applications with runtime-enforced sync nudge gates."
tags: [adr]
---

# ADR 0129. Mobile Applications

> Status: Accepted (2026-12-21). Supersedes ADR 0089 (2026-09-27). The Android client is implemented. The iOS credential-provider extension remains deferred past 1.0.

## Context

ADR 0089 defined the mobile client. It selected Kotlin Multiplatform with Compose Multiplatform. It kept `baluard-runtime` in-process through `baluard-uniffi` with no daemon, socket, or protobuf IPC. It also set per-process unlock with KEK quick unlock, native autofill and passkey providers, and event-driven sync.

ADR 0089 made Wi-Fi-only advisory at the runtime. Git2 has no network-type awareness, so the host gated automatic triggers through a fail-open unmetered check. The runtime still nudged after tracked mutations on its own. A metered network or disabled sync-after-change therefore no longer stopped automatic syncs after tracked mutations.

## Decision

1. Keep the ADR 0089 mobile stack, storage model, security boundary, autofill, passkeys, and platform plans. All other ADR 0089 terms carry forward.
2. The runtime owns a nudge policy with `sync_after_change`, `wifi_only`, and `network_metered`.
3. The host pushes the policy at setup, on settings changes, on network changes, before unlock, and on session adopt.
4. The host supplies live metered state because Git2 has no network-type awareness.
5. Runtime automatic arming (`on_mutation`, `nudge`) respects both settings. Conflict `NeedsDecision` queueing still increments `pending` without arming.
6. Explicit sync, background debounce flush, and lifecycle pulls stay ungated. The host keeps its unmetered gate for lifecycle triggers and the WorkManager unmetered constraint for background fetch.
7. Desktop and daemon hosts keep the unconditional default: `sync_after_change=true`, `wifi_only=false`, `network_metered=false`.

## Consequences

Mobile sync settings now hold inside the runtime, including internal runtime nudges and the isolated Android autofill process. `MobileVault.set_nudge_policy` carries the policy over UniFFI. BL0021 removes the duplicate Kotlin sync-nudge plumbing after device verification.

## References

- `crates/baluard-runtime/src/autosync.rs`
- `crates/baluard-uniffi/src/lib.rs`
- `mobile/shared/src/commonMain/kotlin/app/baluard/mobile/auth/MultiVaultSession.kt`
- `mobile/shared/src/commonMain/kotlin/app/baluard/mobile/platform/NetworkMonitor.kt`

See also: [Vault](../domain/entities/vault.md).
