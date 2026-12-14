---
title: "BL0008: Test gap for remote enrollment on an un-enrolled multi-device clone"
type: ticket
kind: task
status: done
priority: high
created: 2026-12-12
updated: 2026-12-14
owners:
  - Esteban
components:
  - mobile
  - baluard-runtime
plan: ""
description: "No test exercises begin_remote_enroll against an un-enrolled clone with two or more enrolled devices."
tags: [ticket, testing, enrollment]
---

# BL0008: Test gap for remote enrollment on an un-enrolled multi-device clone

## Summary

No Rust test or e2e suite covers `begin_remote_enroll` on mobile against an un-enrolled clone of a vault with two or more enrolled devices. This gap let BL0006 ship. The fail-first reproduction for BL0006 covers the Rust core path. This ticket asks for the remaining layers: the runtime-to-uniffi surface and a mobile-level check that the requester screen publishes a request on that clone shape.

## Acceptance Criteria

- [ ] A runtime or uniffi-level test calls `begin_remote_enroll` on an un-enrolled multi-device clone.
- [ ] The test asserts a request lands on `refs/notes/baluard-msgs` of the fixture remote.
- [ ] A mobile e2e or instrumentation check exists, or the gap is documented with a reason.

## Notes

The fail-first test lives with BL0006. This ticket holds the broader coverage so the gap does not close with one test only.

Closed 2026-12-14: `remote_enroll_survives_multi_device_clone_without_open` in baluard-runtime/src/state.rs covers the un-enrolled clone shape with two enrolled devices, exercised end to end through enroll_requests, approve_enroll, and poll_remote_enroll. The uniffi and mobile layers ride the same state API.
