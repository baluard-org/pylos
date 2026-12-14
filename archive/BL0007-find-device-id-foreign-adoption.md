---
title: "BL0007: find_device_id single-keywrap fallback adopts a foreign identity"
type: ticket
kind: bug
status: done
priority: medium
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - baluard-core
plan: ""
description: "The single-keywrap fallback writes another device's id into an un-enrolled clone."
tags: [ticket, vault, device-identity]
---

# BL0007: find_device_id single-keywrap fallback adopts a foreign identity

## Summary

`find_device_id` in `repo://baluard/crates/baluard-core/src/vault/handle.rs` ends with a single-keywrap fallback. On an un-enrolled clone with exactly one keywrap file, it writes that device's id into the clone's `meta/device-id`. The clone then carries another device's identity. The `meta/device-privkey.json` already-enrolled check does not trip, because the id goes to a different file. Downstream behavior of such a clone is unverified.

## Acceptance Criteria

- [x] The fallback no longer persists a device id into a clone that holds no local private keys. Or the persist step is proven safe for that state.
- [x] Existing single-device unlock flows still work.
- [x] A test covers the un-enrolled single-keywrap clone case.

## Notes

Verify-first ticket: trace the blast radius of the fallback before changing it. The fallback exists for keystore-less vaults, so a plain deletion is wrong. Found during the BL0006 review on 2026-12-12.

## Outcome

Fixed in commit f32cea21 (2026-12-12): the single-keywrap fallback returns the candidate id without persisting. Readers verified tolerant (auth hw-seal helpers take Option, device_unenrolled treats absence as unenrolled, local_device_id falls through to the registry-first-entry attribution fallback). Regression test single_keywrap_adoption_does_not_persist_foreign_id opens a key-less copy of a single-device vault and asserts no meta/device-id is written. Full baluard-core suite green (1294 passed).
