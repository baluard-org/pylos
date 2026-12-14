---
title: "BL0017: Unhealed own-key strip deadlocks the owning device's pull"
type: ticket
kind: bug
status: done
priority: high
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components: [baluard-core]
plan: ""
description: ""
tags: [ticket]
---

# BL0017: Unhealed own-key strip deadlocks the owning device's pull

## Summary

A device whose hybrid key was stripped from `meta/devices.json` after it ratcheted, and never healed, can never sync again. The BL0011 pull guard refuses the strip. The only holder of the key is the stripped device itself, blocked behind the same refusal. No other client can restore the key, so the deadlock is permanent.

Live case (2026-12-12, device d7624c07 / Samsung S25U): the device published its 1216-byte hybrid encryption key on 2026-12-03 (commit 5dc79f274 lineage). Pre-flatten strip writers erased it between 2026-12-04 and 2026-12-06. The heals restored 4d7209ce and f40d89be but never d7624c07, so the tip still lacks it. The device's local HEAD (0f2228f, unpushed) still carries the valid key. Every sync cycle fails with the post-quantum downgrade refusal (classified from `HybridDowngradeRefused`).

Two gaps combine:

1. `check_pq_ratchet_pull` refuses at heads when a ratcheted device's key is missing from the head tree. It also refuses when evidence exists in incoming or boundary trees. It never checks the local HEAD tree, where the healing key sits.
2. `merge_device_registries` PQ-1 field arms return `None` (auto-resolution failure). This happens whenever base has a key and one surviving side loses it. `(Some(b), None, Some(t))` and `(Some(b), Some(o), None)` both fail instead of adopting the surviving key.

## Acceptance Criteria

- [x] The pull guard tolerates a head-level strip when the local HEAD tree carries a valid hybrid key. This applies to the ratcheted device. A local HEAD without the key still refuses.
- [x] `merge_device_registries` adopts a surviving hybrid key instead of returning `None` when base, ours, or theirs holds one. It returns `None` only when all three lack it.
- [x] Tests cover guard tolerance with the key in the local HEAD. They cover guard refusal on a clone without it. They cover the three adopt arms of the merge.
- [x] The d7624c07 shape pulls, keeps the key, and pushes the heal. Shape: ratcheted self, key in local HEAD, keyless tip, evidence in history. On-device ride verification rides the next install; this is test-level.

## Notes

- Evidence: S25U diagnostics 2026-12-12 (app 0.18.2, head 0f2228f ahead 1 / behind 75). Base 5dc79f274 shows d7624c07 enc 1216; tip cd0c39c shows d7624c07 keyless. [Vault](../domain/entities/vault.md)-history walk: strips at 42c21a679, 5b4f72cde, 924743656, 4a5ebf782 healed for 4d7209ce and f40d89be only.
- Guard semantics preserved: counting the local HEAD as refusal evidence stays forbidden (0.14.0 unpublished-bump tolerance). This change only skips a refusal; it never adds one.
- Related: BL0011 (head-level refusal rule), BL0016 (pin re-pin on rotation), BL0013 (strip-writer class). The pins on other clients must not fight the heal. d7624c07's key is unchanged since 5dc79f274. So a heal re-publish is a first sighting or a match, never a mismatch.

## Outcome (2026-12-12)

Commit b50ea4973f6e52df2f5aa2b85cd7467f2f146755 (engine.rs only, 205 insertions): local-HEAD tolerance in check_pq_ratchet_pull, PQ-1 merge arms adopt surviving keys, leftover BL0011_DEBUG probes removed. New tests pq_ratchet_pull_tolerates_own_key_strip_local_head_heals and g7_merge_device_registries_adopts_surviving_hybrid_keys. Green: baluard-core lib 1297 passed / 0 failed / 1 ignored, baluard-runtime lib 200 passed / 0 failed, clippy clean (hermetic baluard-test:3 container). On-device verification rides the next S25U install.
