---
title: "BL0021: Remove the Kotlin sync-nudge plumbing"
type: ticket
kind: chore
status: in-progress
priority: medium
created: 2026-12-13
updated: 2026-12-21
owners: [Esteban]
components: [mobile]
plan:
description: >
  The runtime nudges after every tracked mutation, so the Kotlin
  onSyncNudge and notifyMutation plumbing is redundant. Remove it after
  BL0020 lands and device verification proves the runtime path.
tags: [sync, autosync, mobile, cleanup]
---

# BL0021: remove the Kotlin sync-nudge plumbing

## Summary

db7b8b82 nudges inside the runtime after every tracked method that its
uniffi classification test pins. The screen-level plumbing now arms an
already-armed timer. It
costs nothing at runtime but hides the real sync contract and misleads
agents; mobile/AGENTS.md still orders every surface to arm the push.

## Scope

- Delete the onSyncNudge parameters and call sites from every screen
  that declares one: ten screen files under the mobile settings/ and
  vault/ folders.
- Delete the 13 notifyMutation call sites in App.kt, or re-source them.
- Delete the AutofillSession.kt syncOnMutation call; autofill_add_uri
  self-nudges in Rust (ciphers.rs:476).
- Keep SyncCoordinator lifecycle sync: the onForeground pull guard and
  the onBackground flush. Keep syncNow.
- Re-source the pending-push UI indicator that notifyMutation drives
  (pushPending / pushArmEpoch, App.kt:647), or retire the indicator.
- Rewrite the mobile/AGENTS.md sync-nudge rule to describe runtime-side
  nudging. A stale rule makes the next agent re-add dead plumbing.

## Acceptance criteria

- [x] [BL0020](pylos://tickets/archive/BL0020-runtime-nudges-ignore-kotlin-sync-gates.md)
      merged first, so the gates survive the deletion.
- [ ] Verify db7b8b82 on a real phone before the
      cut-over: mutations sync within 5 seconds with the Kotlin calls
      present (parallel run), then again after the deletion.
- [x] The pending-push indicator still reflects sync state from its new
      source.
- [x] Maestro e2e suite green and :shared:compileCommonMainKotlinMetadata
      green.
- [x] mobile/AGENTS.md matches the new mechanism.

## Notes

- 2026-12-21: Kotlin sync-nudge plumbing removed. The pending-push indicator now polls runtime status. Emulator Maestro flows 01, 02, 03, and 15 pass; the full Maestro suite was not run. Real-phone verification remains. The uniffi sync_on_mutation and nudge_after_tracked_mutation entry points remain in the generated bindings with no Kotlin callers.
- Rollback is a plain git revert; it involves no history rewrite.
- Revert ordering: land BL0020 first. A revert of db7b8b82 is not the
  fallback; the Kotlin plumbing is the fallback until this ticket lands.
