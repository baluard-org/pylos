---
title: "BL0013: Old builds drop new DeviceRegistry fields on rewrite"
type: ticket
kind: bug
status: done
priority: high
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - baluard-core
plan: ""
description: "Pre-hybrid builds re-serializing devices.json silently dropped unknown fields, stripping PQ keys from live rosters."
tags: [ticket, baluard-core, sync, post-quantum]
---

# BL0013: Old builds drop new DeviceRegistry fields on rewrite

## Summary

The hybrid key field landed 2026-12-03 (573b3fcf). Any older build that deserializes `meta/devices.json` into its narrower `DeviceRegistry` struct and writes it back re-serializes WITHOUT the unknown field, silently stripping hybrid keys. The live vault logged four such strips between 12-03 and 12-06 before a healed build stabilized the roster (BL0011 diagnosis). Root-cause fix: preserve unknown fields across round-trips, so future schema additions survive older writers. Example: a `#[serde(flatten)]` extra map, the same pattern the ratchet file already uses.

## Acceptance Criteria

- [x] A registry round-trip through a struct without the new field preserves it on disk.
- [x] Test: write with a two-field struct variant, re-write with the full struct's older shape, unknown field survives.

## Outcome

Already shipped: the serde(flatten) extra maps on DeviceRegistry and DeviceEntry landed 2026-12-03 with ADR 0117 PQ-0 (822c2dab), and devices.rs::roundtrip_preserves_unknown_hybrid_fields proves the registry and per-entry round-trip. The 12-03..12-06 live-vault strips came from binaries built before that guard; the current fleet (0.18.1+) preserves unknown fields. No code change needed.

See also: [Device](../domain/entities/device.md).
