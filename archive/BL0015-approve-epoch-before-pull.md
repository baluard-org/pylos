---
title: "BL0015: approve_enroll reads the epoch before its pull"
type: ticket
kind: bug
status: done
priority: medium
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - baluard-runtime
plan: ""
description: "current_epoch is captured from the in-memory handle before approve_enroll pulls, so a changed epoch filters out every pending request."
tags: [ticket, baluard-runtime, sync]
---

# BL0015: approve_enroll reads the epoch before its pull

## Summary

`approve_enroll` (devices.rs ~810) reads `current_epoch` from the in-memory handle, then pulls (devices.rs ~843), then matches requests against that epoch (devices.rs ~857). If the pull changed the vault epoch, every pending request is filtered out. The approval fails with "No pending enrollment request matched", even though the card showed it. Re-read the epoch after the pull, before the match.

## Acceptance Criteria

- [x] The request match uses the post-pull epoch.

## Outcome

Fixed in commit aa6a1a63 (2026-12-12): the blocking task re-reads the epoch from disk via DeviceManager after engine.pull. So the request match and the approval writes use the post-pull state. Runtime remote-enroll tests green (5 passed). No dedicated rotation-mid-approval test (rotation flows are covered by key_lifecycle tests); behavior is identical whenever the pull does not rotate.

## Review amendment (2026-12-12, Claude session review)

REVIEW AMENDMENT: matching on the post-pull epoch was not enough. The root key and SGK are captured pre-pull, so approving across a rotation lands a dead keywrap. Commit ceda004d aborts approval with a retryable error when the post-pull epoch differs from the unlock-time epoch. Rotation-mid-approval test still open (expensive fixture).

See also: [Device](../domain/entities/device.md).
