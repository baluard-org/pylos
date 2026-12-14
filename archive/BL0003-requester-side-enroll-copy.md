---
title: "BL0003: Requester-side copy for a failed enrollment request"
type: ticket
kind: bug
status: done
priority: medium
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - mobile
plan: ""
description: "The requester surface reuses the approver string 'Could not approve device.'"
tags: [ticket, mobile, enrollment, copy]
---

# BL0003: Requester-side copy for a failed enrollment request

## Summary

`EnrollDeviceScreen` (requester) reuses `deviceApproval.failed`, which reads "Could not approve device." The phone sending the request never approves; the string describes the other side. All four locales inherit the error. The approver card keeps the current string and meaning.

## Acceptance Criteria

- [x] A requester-specific string exists, for example "Could not send the request."
- [x] All locales carry the new string.
- [x] The requester screen uses it; the approver card does not change.

## Notes

Sibling of BL0002. Copy fix only; error surfacing is BL0002.

## Outcome

Fixed in baluard commit dfb415fb (2026-12-12). New keys `deviceApproval.requestFailed` and `deviceApproval.requestInProgress` in en/es/fr/pt; the requester poll-failure and busy paths use them, and `deviceApproval.failed` stays only on the approver card. I18n parity test and android compile pass.

See also: [Device](../domain/entities/device.md).
