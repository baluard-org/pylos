---
title: "BL0002: Unmask the remote-enroll requester error"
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
description: "The remote-enroll request screen hides the real failure behind a generic approver-side string."
tags: [ticket, mobile, enrollment]
---

# BL0002: Unmask the remote-enroll request error

## Summary

The request button in `repo://baluard/mobile/shared/src/commonMain/kotlin/app/baluard/mobile/onboarding/EnrollDeviceScreen.kt` overwrites the real error with the generic string `deviceApproval.failed`. The real cause is already stored in `vm.error` by `ProviderFlowViewModel.fail` in `repo://baluard/mobile/shared/src/commonMain/kotlin/app/baluard/mobile/onboarding/ProviderFlowViewModel.kt`. Every failure mode (open failure, wrong password, rate limit, git failure) renders as the same line, so users and developers cannot tell them apart. The phrase-fallback path on the same screen surfaces `vm.error` and behaves correctly.

## Acceptance Criteria

- [x] The screen shows `vm.error` text for a failed `beginRemoteEnroll` call.
- [x] A failure while `busy` is true sets an error instead of returning silently.
- [x] The approver card use of `deviceApproval.failed` keeps its current meaning.
- [x] A wrong-password attempt shows a wrong-password message, not a generic one.

## Notes

Root cause of the observed failure is BL0006. This ticket removes the masking so the next failure names itself. Verified by source review and by Claude peer review on 2026-12-12.

## Outcome

Fixed in baluard commit 9554a540 (2026-12-12). Removed the tap-handler overwrite of `vm.error` (the screen renders `error ?: vm.error`), the busy guard now sets an error, and `BaluardException.WrongPassword` maps to `login.wrongPassword`. Kotlin android compile passes.

See also: [Device](../domain/entities/device.md).
