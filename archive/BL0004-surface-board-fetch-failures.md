---
title: "BL0004: Surface swallowed board-fetch failures in message publishing"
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
description: "publish_messages_at_with_ids ignores fetch errors and misreports them as a foreign-history refusal."
tags: [ticket, sync, msgbus]
---

# BL0004: Surface swallowed board-fetch failures in message publishing

## Summary

`publish_messages_at_with_ids` in `repo://baluard/crates/baluard-core/src/sync/engine.rs` ignores the board fetch error (`let _ = remote.fetch`). A failed fetch leaves the tracking ref empty. The code then builds a genesis board and pushes it. The remote rejects the push, the reconcile fetch fails again, and the function returns the misleading "message board carries a foreign history" error. An auth or network failure hides behind that message.

## Acceptance Criteria

- [x] A failed board fetch fails the publish with the fetch error, not a foreign-history error.
- [x] The reconcile path fetch failure names the fetch error too.
- [x] A unit test covers the failed-fetch case.

## Notes

Found during the BL0006 peer review on 2026-12-12.

## Outcome

Fixed in baluard commit 717a32b7 (2026-12-12). The genesis path is list-gated through a real `connect_auth`; both fetch sites now fail through `classify_remote_err("board fetch failed", ...)` so Network-class errors keep the auto-sync retry signal. `publish_surfaces_board_fetch_failures` proved fail-first against the old code (it returned the foreign-history misreport). Full baluard-core suite green; note `bitbucket::detect_vault_repos_walks_workspaces_and_probes_marker` is load-flaky and passes solo (pre-existing, not touched by this change).
