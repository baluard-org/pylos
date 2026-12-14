---
title: "BL0011: PQ pull guard refuses on healed historical strips"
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
description: "check_pq_ratchet_in_commit refuses pulls on strip commits that later history already repaired, bricking sync for ratcheted devices."
tags: [ticket, baluard-core, sync, post-quantum]
---

# BL0011: PQ pull guard refuses on healed historical strips

## Summary

`check_pq_ratchet_in_commit` (engine.rs) runs per incoming commit. It refuses the pull when a ratcheted device or member loses its hybrid key while the direct parent carries it. A pre-hybrid-field client (built before 573b3fcf, 12-03) rewrote `meta/devices.json` without the hybrid rows four times between 12-03 and 12-06 in the live vault. Later commits repaired every strip. Devices whose ratchet state predates the strips now refuse on the first historical strip commit they walk into. They can never sync again, even though the tip roster is fully consistent. Observed on the S25 on 2026-12-12 as "sync error: git error: sync failed: post-quantum downgrade".

## Acceptance Criteria

- [x] The pull PQ check evaluates the net roster between the pull base and the tip, not each historical commit.
- [x] A pull whose history contains healed strips succeeds when the tip is consistent.
- [x] A genuine strip at the tip still refuses.
- [x] Test: a strip healed by a later commit pulls clean on a ratcheted device. An unhealed tip strip still fails.

## Notes

Diagnosed 2026-12-12 from the live vault history (read-only copy): devices.json hybrid row for 4d7209ce flapped 12-03 19:09 / 19:12 / 20:58, 12-04, 12-06, stable from 12-07 09:22. Fresh clones are unaffected (empty ratchet state), which is why the Pixel enrolled while the S25 starved. The strip writer: any pre-573b3fcf build re-serializing the registry drops unknown hybrid fields.

## Fix direction

Run the refusal check against the merge tip after applying all commits, not per commit. Historical strips inside the walked range are inert once the tip carries the keys; only a tip-level strip refuses.

## Outcome

Fixed in commit 7a250f0c (2026-12-12). Refusal moved to heads with remote-side evidence only; per-commit PQ-2 observation kept; PQ refusals now record to meta/refusals.log. Semantics preserved: absent device rows and tombstoned member files are offboarding, never strips. Full baluard-core suite green (1292 passed).

See also: [Device](../domain/entities/device.md).
