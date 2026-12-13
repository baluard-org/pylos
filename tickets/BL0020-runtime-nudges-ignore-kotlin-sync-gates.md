---
title: "BL0020: Runtime nudges ignore the Kotlin sync gates"
type: ticket
kind: bug
status: open
priority: high
created: 2026-12-13
updated: 2026-12-13
owners: [Esteban]
components: [baluard-runtime, baluard-uniffi, mobile]
plan:
description: >
  The sync-nudge chokepoints nudge inside the Rust runtime. The
  syncAfterChange and wifiOnly user settings live only in Kotlin. A
  metered network or disabled auto-sync no longer stops automatic syncs
  after tracked mutations on mobile.
tags: [sync, autosync, mobile, gates]
---

# BL0020: runtime nudges ignore the Kotlin sync gates

## Evidence

Mobile sync has two arming paths since 68cf3f1b and db7b8b82
(2026-12-13):

- Kotlin screens call notifyMutation, which reaches SyncCoordinator.
  The coordinator checks syncAfterChange and wifiOnly there
  (SyncCoordinator.kt:63).
- Every tracked mutation now nudges inside the runtime through
  nudge_after_tracked_mutation. That path checks neither setting.

The runtime knows only the entitlement flag (set_autosync_allowed).
syncAfterChange = false or wifiOnly = true stops only the Kotlin path.
The runtime path arms the 5-second debounce anyway, so a mobile device
on metered data syncs after every tracked mutation. Before db7b8b82
only un-nudged surfaces rode the sweep and broke the gates; now every
tracked mutation does.

Explicit syncNow and the background flush always run by design. The
gates govern automatic triggers only; the new runtime policy must keep
that split.

## Acceptance criteria

- [ ] The runtime exposes a nudge policy with syncAfterChange and
      wifiOnly. Kotlin pushes the values at setup and on every settings
      change, in the same shape as set_autosync_allowed.
- [ ] Automatic arming (on_mutation, nudge) respects both settings.
- [ ] syncNow, the background debounce flush, and lifecycle pulls stay
      ungated, matching current Kotlin behavior.
- [ ] Runtime tests prove: gates on blocks arming, gates off allows
      arming, explicit calls stay unaffected.
- [ ] Desktop behavior is unchanged: the daemon-tail followup stays
      unconditional.

## Notes

- The gate check belongs at the uniffi/runtime boundary, not in the
  domain layer, so the runtime default stays unconditional for desktop.
- Conflict NeedsDecision queueing stays safe: it queues without arming.
- Follow-up ticket
  [BL0021](pylos://tickets/BL0021-remove-kotlin-sync-nudge-plumbing.md)
  removes the then-redundant Kotlin plumbing and depends on this
  ticket.
