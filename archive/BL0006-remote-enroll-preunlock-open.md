---
title: "BL0006: Remote enroll opens an un-enrolled clone with the full vault handle"
type: ticket
kind: bug
status: done
priority: critical
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - mobile
  - baluard-uniffi
  - baluard-runtime
plan: ""
description: "beginRemoteEnroll fails on any clone of a vault with two or more enrolled devices."
tags: [ticket, mobile, enrollment, root-cause]
---

# BL0006: Remote enroll opens an un-enrolled clone with the full vault handle

## Summary

Mobile remote enrollment (ADR 0120 requester path) cannot start on a fresh clone. `VaultRepository.beginRemoteEnroll` in `repo://baluard/mobile/shared/src/commonMain/kotlin/app/baluard/mobile/data/VaultRepository.kt` calls `openVault` first. That path opens a `VaultHandle`, which calls `find_device_id` in `repo://baluard/crates/baluard-core/src/vault/handle.rs`. An un-enrolled clone has no `meta/device-id`, no `meta/device-privkey.json`, and no local private keys. With two or more keywrap files the function returns `NotFound("matching device keywrap not found for this device")`. The failure is instant, repeats on every tap, and fires before the master password is read. The request never publishes, so no approver device can ever see it.

The phrase path avoids this trap: `enroll_device_with_phrase` runs `enroll_device_pre_unlock` on the path and opens the handle only after enrollment. The remote path must do the same shape of pre-unlock open.

## Reproduction

1. Enroll two devices on a personal vault (desktop plus one phone).
2. Clone the vault on a new phone through the provider flow.
3. Enter the master password and tap "Approve from another device".
4. The screen shows an error at once. The password is never verified. No request lands on the board.

## Acceptance Criteria

- [x] A fail-first test reproduces the error against an un-enrolled clone with two keywrap files.
- [x] `begin_remote_enroll` works from that clone without a full `VaultHandle::open`.
- [x] The open is path-based and pre-unlock, like the phrase path.
- [x] The published request appears on the approver device (runtime level; on-device visual check rides the next APK build).
- [x] A clone of a vault with one enrolled device still works.

## Notes

Root cause of the user-reported failure on 2026-12-12. Confirmed by source review and Claude peer review. Related: BL0002 (masked error), BL0007 (identity adoption side effect), BL0008 (test gap).

## Outcome

Fixed in baluard commit cf20092 (2026-12-12). New uniffi export `open_vault_for_remote_enroll` builds the `VaultState` without `state.open()`; `VaultRepository.beginRemoteEnroll` calls it. Runtime test `remote_enroll_survives_multi_device_clone_without_open` in `repo://baluard/crates/baluard-runtime/src/state.rs` reproduces the exact clone failure and drives begin/approve/poll to unlocked on the unopened state. Clippy and the Kotlin android compile pass. The bindings regen trap on this host is recorded in memory: hand-extended the committed generated files in the existing column-0 facade style.

See also: [Vault](../domain/entities/vault.md).
