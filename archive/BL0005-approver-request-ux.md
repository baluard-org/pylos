---
title: "BL0005: Approver-side pending request UX on mobile"
type: ticket
kind: improvement
status: done
priority: medium
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - mobile
plan: ""
description: "Pending enrollment requests are easy to miss on the approver phone."
tags: [ticket, mobile, enrollment, ux]
---

# BL0005: Approver-side pending request UX on mobile

## Summary

The mobile approver surface is a passive card on the vault home screen. It polls every 30 seconds. It shows nothing unless the vault is unlocked and the user sits on that screen. It swallows refresh errors, and it hides during an active search. The requester side never explains what the other device must do, so users wait for a prompt that no platform sends.

## Acceptance Criteria

- [x] The requester waiting state names the conditions: other device unlocked, vault home screen open, 8-character code to type there.
- [x] A refresh failure on the approver card shows an error instead of silence.
- [x] The card stays visible during an active search, or the search state shows it after clearing.
- [x] A push or notification for pending requests is either implemented or declined with a reason in this ticket.

## Copy decisions (2026-12-12, device test)

Requester waiting text must carry an active-voice action, approved wording: "Sync the other device to see the approval request". The approver card is passive; without this line users wait forever. Ride the cheap copy fix now; notification push stays deferred pending scoping.

## Notes

Scope the notification decision before coding; it may need daemon-level polling and OS plumbing beyond this ticket.

## Outcome

Fixed in commit 2bc0e074 (2026-12-12): the requester waiting screen carries the approved sync hint. The approver card surfaces fetch errors inline and refreshes on ON_RESUME. It shows a per-second expiry countdown from expires_in_secs. Four-locale parity holds (I18nParityTest green). Push notifications stay deferred (needs daemon polling + OS plumbing) and the "Check now" button remains. On-device visual check rides the next APK build.
