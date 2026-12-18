---
title: "BL0018: Multi-file sync conflict wedges mobile in needs_decision"
type: ticket
kind: bug
status: done
priority: high
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components: [baluard-core, baluard-runtime]
plan: ""
description: ""
tags: [ticket]
---

# BL0018: Multi-file sync conflict wedges mobile in needs_decision

## Summary

A pull whose 3-way merge conflicts on more than one file paused the sync with a pending conflict set. The resolution flow could not process it. `conflict_decrypt_and_merge` rejected any set with `files.len() != 1` ("multi-file conflicts not yet supported"). The mobile caller swallowed the error. The device sat in `needs_decision` forever — sync gated by the FSM with no resolution UI ever rendered.

Live case (2026-12-12, Samsung S25U, device d7624c07): a 9-day-diverged sync conflicted a cipher, `meta/activity.enc`, and `meta/keywrap/f40d89be-….json` together. Every sync tap returned "A conflict may be waiting or another sync is in progress."

## Fix

Engine (`pull_from_oids` merge path): conflicted `meta/activity.enc` and `meta/keywrap/*.json` resolve to the remote side in the index before pausing. These are vault-managed files; the remote tip is canonical. Merge-state rollback applies on any error. Only cipher files remain in `PullResult::Conflict::files`; an all-meta conflict completes the merge commit instead of pausing. `meta/devices.json` now unions even alongside other conflicts. A failed union refuses with a hard rollback instead of returning a Conflict the runtime cannot process.

Runtime (`conflict_decrypt_and_merge`): processes all pending files — per-cipher field merge with auto-finalize when nothing needs a decision, first-decision DTO otherwise (verdicts resolve the whole set, unchanged). Legacy wedged sets take remote for allowlisted meta, refuse on `devices.json` or unknown meta paths, and route remote-absent meta paths through `finalize_conflicts_with_deletions`. DTOs gain `file_count`.

## Acceptance Criteria

- [x] A multi-file conflict pauses with cipher files only; meta files resolve to remote in worktree and index.
- [x] An all-meta conflict completes as a 2-parent merge commit without pausing.
- [x] devices.json unions in multi-file sets; a failed union refuses with rollback.
- [x] The runtime drains legacy wedged sets or fails visibly; never silently takes a side outside the allowlist.

## Notes

- Review (2026-12-12, Claude session) produced F1-F10. Incorporated: closure-move clone fix, classifier rollback, devices.json union-and-refuse, and a meta allowlist (replacing the original any-meta remote-wins). Also: deleted-list finalize, `file_count` on DTOs. The S25U recovery guard (F5) was dropped after re-derivation. Both old and new pause paths call `cleanup_state`; conflict stages never survive a restart. The next cycle's `commit_all` absorbs the stage-0 residue before the fixed classifier handles the re-conflict.
- Accepted residuals: when a cipher genuinely conflicts, auto-merged bytes are discarded and the whole-set verdict applies one side. Field-merged improvements remain recoverable from history. `keep_both` still errors on multi-file sets (DTO `file_count` enables a future UI hide). Keywrap remote-wins cannot compare epochs (the wrap JSON carries no epoch field). Kotlin does not yet surface `sync.conflict` errors as a visible sync-failed state.
- Follow-up (same day, 8561fcd4): the S25U still wedged after the fix. A paused merge leaves conflict stages in the git index; `cleanup_state` deletes only MERGE_HEAD. A force-stop drops the in-memory decision queue. Cycle-entry recovery now discards stale mid-merge state when the queue is empty. Conflicted and staged-differs-from-HEAD paths are force-checked-out to HEAD content; unstaged worktree edits stay untouched. Test g11 covers the crash-restart-recovery shape.
- Second follow-up (same day, c3686577): with the queue populated the panel STILL never rendered. The pending set held a non-allowlisted vault-managed meta path, and `conflict_decrypt_and_merge` returned Err, which the mobile caller swallows. Meta disputes now surface a decision DTO instead of Err. Verdicts force non-cipher paths to the remote tip (never push stale-epoch meta). Uniffi answers a generic raw-blob DTO on any structural error (recording the raw detail into autosync last_error). The engine's devices.json union no longer skips the classifier. The diagnostic report gains a `pending conflict:` line (file classes, no UUIDs). It also gains a raw (unclassified) `last cycle error` for FFI-layer failures. keep_remote is the primary button for meta disputes.
- Verified: baluard-core lib 1302 passed / 0 failed / 1 ignored; baluard-runtime lib 200 passed / 0 failed. Clippy clean, Kotlin android compile green (hermetic baluard-test:3 container). Tests g8, g9, g10, g11, g12 (union coexisting with a cipher conflict).
- Third follow-up (same day, de833e5a): the meta-dispute panel rendered "Version mismatch" with an empty quoted name. No file detail appeared, so the decision was blind. Decision DTOs now carry a per-file summary array (path, decrypted entry name, changed/deleted side flags). The unknown-cause escape hatch carries it too. The panel leads with the keep-one-version decision. Technical detail folds into a collapsed "Show details" section (friendly file names, side chips, applies-to count for queued sets). Cross-epoch bodies name the entry. The escape hatch gains a retry action. Deliberately NOT auto-resolving meta in the engine: the user decides, the panel describes. i18n parity green across en/es/fr/pt.

## Fourth follow-up (same day, 41186b20)

Peer-review fixes over the panel work. Stale-merge recovery no longer
force-checkouts the whole tree on an empty restore list and fails on real
head errors (only UnbornBranch reads as unborn). Pull paths re-read the
pending queue under the cycle lock so recovery cannot wipe a fresh pause.
A finalize whose HEAD already holds both tips drains instead of refusing
forever (the refusal wedged every retry). Non-allowlisted vault-managed
meta conflicts are a decision again (rank-0 meta_dispute DTO, allowlisted
meta still remote-wins). One shared is_cipher_path drives merge loop,
verdict reader and DTO kind label. The retry-only unknown panel keeps the
raw-blob verdicts. A stale apply-error hint clears on conflict change.
Verified: core 1302/0/1, runtime 200/0/0, clippy 0, Kotlin compile and
i18n parity green; installed on both phones (19:44).
