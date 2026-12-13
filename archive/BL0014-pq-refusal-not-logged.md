---
title: "BL0014: PQ pull refusals bypass record_refusal"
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
description: "The signature-refusal path logs to meta/refusals.log but the PQ path returns without recording the refused commit."
tags: [ticket, baluard-core, sync]
---

# BL0014: PQ pull refusals bypass record_refusal

## Summary

In `verify_commit_signatures`'s caller (engine.rs ~8348) the signature branch records refusals, the PQ branch does not. The S25's `meta/refusals.log` therefore never named the refused commit, which cost diagnosis time during the 2026-12-12 incident.

## Acceptance Criteria

- [x] A PQ pull refusal records the commit id and reason alongside signature refusals.

## Outcome

Fixed with BL0011 in commit 7a250f0c (2026-12-12): both device and member PQ refusals record the head commit id and reason before returning.
