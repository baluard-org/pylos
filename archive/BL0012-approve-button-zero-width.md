---
title: "BL0012: Approve button collapses to zero width beside Deny"
type: ticket
kind: bug
status: done
priority: high
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - mobile
plan: ""
description: "With exactly one pending request, Deny's fillMaxWidth takes the whole row and weighted Approve measures at zero width."
tags: [ticket, mobile, ui]
---

# BL0012: Approve button collapses to zero width beside Deny

## Summary

`ApprovalRequestsCard`'s button Row renders Approve with `weight(1f)` and Deny unweighted, but both `BaluardPrimaryButton` and `BaluardOutlinedButton` end their modifier chain with `.fillMaxWidth()`. Compose measures unweighted children first: Deny fills the entire row and the weighted Approve gets zero width. This reproduces whenever `requests.size == 1`, which is the common case, and affects both the enrollment and standalone cards (shared composable). Seen on the S25 during the 2026-12-12 device test: the card showed only a full-width Deny.

## Acceptance Criteria

- [x] Deny shares the row (weight) instead of filling it; both buttons visible with one pending request.
- [x] Both cards (enrollment, standalone) render correctly.

## Notes

Diagnosed by Claude code review, corroborated by the device screenshots; no Compose UI test infra may exist, so verification is compile plus a visual check on the next APK build.

## Outcome

Fixed in commit 3235b32b (2026-12-12): Deny (and each multi-request Deny button) now carries weight(1f) so the internal fillMaxWidth stops taking the whole row. Kotlin android compile green. On-device visual check rides the next APK build.
