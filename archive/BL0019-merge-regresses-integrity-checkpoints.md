---
title: "BL0019: Merge regresses integrity checkpoints"
type: ticket
kind: bug
status: done
priority: critical
created: 2026-12-12
updated: 2026-12-12
owners: [Esteban]
components: [baluard-core, baluard-runtime]
plan:
description: >
  Merge commits can regress or delete meta/integrity.json through the
  forced-remote meta resolution rule. Every verifying client then refuses
  the whole history and fresh clones cannot download the vault.
tags: [sync, integrity, merge, conflict]
---

# BL0019: merge commits can regress or delete the integrity manifest

## Evidence (live vault, 2026-12-12)

Origin main gained three commits from device d7624c07 (the S25U merge
after the conflict-panel resolution):

- `c5ab74ae` (merge of `177f678c` + `402934fe`): the checkpoint for
  object `9167b74e-8c68-4c31-992d-117a264d2e37` has seq **3**. The
  local parent `177f678c` carries seq **4** (the S25U edited that
  cipher in `0f2228f3`). The forced-remote meta rule
  (non-cipher pending paths read from `remote_oid` regardless of
  verdict) replaced the manifest wholesale with the remote line's copy,
  and the remote line never saw the seq-4 update.
- `3d1e7725`: **deleted** `meta/integrity.json` outright.
- `c4a1277f`: re-added a manifest still holding `9167b74e` at seq 3.

`integrity_delta_ok` denies both shapes (seq floor; `new == None`), so
every fresh clone refuses at `c5ab74ae` with
`policy violation: device d7624c07 may not write meta/integrity.json`.
The Pixel 8 download hit exactly this. The S25U never noticed because
devices never re-verify their own already-local history.

The seq floor exists so a device change can never launder a higher seq;
the forced-remote rule exists so stale-epoch meta cannot ride a verdict.
The two rules collide on merge commits.

## Acceptance criteria

- [x] Merge resolution never regresses a checkpoint seq: `meta/integrity.json`
      is union-merged per object by max seq (both sides' adopted
      checkpoints must verify against the merged roster), both in the
      runtime verdict resolution and the P8a expected-merge residue check.
- [x] Merge resolution never deletes the manifest while objects survive.
- [x] Verifier tolerance decision recorded: either force-push a repaired
      line for the poisoned history (device re-clone on the S25U and
      desktop), or a narrow verifier relaxation for merge commits
      (entry byte-identical to a parent's entry). Relaxation must never
      admit an entry absent from both parents.
- [x] Tests: two-repo harness merge with divergent manifest seqs
      (regression refused pre-fix, union produced post-fix); verifier
      accepts a parent-inherited merge entry; verifier still refuses an
      invented lower seq.

## Notes

- The manifest is self-authenticating; deletion denial is deliberate
  (checkpoint drops ride on absent objects, not manifest absence).
- Verified by replicating `verify_checkpoint` (ed25519 over
  `object_id|seq|device_id`) against the live rosters: all checkpoint
  signatures verify; only the floor and deletion shapes refuse.


## Outcome (2026-12-12, a0048dae)

Committed a0048daee5da26c4c56d2af41027cf4328e5e37b after a Claude design
review and a red->green fail-first cycle. Self-heal (verifier): deletion
commits skip the integrity delta with a 50-hop carry-forward floor and a
batch-head re-add rule in both walks; merges with no surviving base
manifest require every entry to be parent-explainable (byte-equal entry
plus merged-tree blob matching that parent) or a genuine advance — the
P8a conflicted loop skips the meta admin row for such resolutions.
Prevention (producer): conflict resolution owns the manifest — per
object it adopts the checkpoint of the side whose blob the staged tree
carries (roster-verified), never wholesale remote and never a deletion;
it no longer surfaces as a user decision. IntegrityManifest checkpoints
moved to BTreeMap for deterministic JSON (kills the line-order git
conflicts). No history rewrite: the poisoned commits self-heal on every
client that pulls with this fix. Verified: baluard-core 1306/0/1,
baluard-runtime 200/0/0, clippy 0. The desktop (4d7209ce), the S25U and
fresh clones all recover by syncing with a build carrying this fix.


## Review pass (2026-12-12, 1996c5ec)

A Claude peer review of a0048dae ranked five blockers; all were verified
against source first, and a read-only check of the live origin merge
(c5ab74a) proved it carries OUR cipher blob with the REMOTE manifest
entry — the first tolerance would still have denied it. Fixes: mixed
adoption in the merge check; recursive ciphers/trash blob maps for
collection subdirs in the verifier and resolver; the 50-hop carry cap
replaced by a memoized walk-to-root fold over every parent's effective
manifests (a deep deletion chain can no longer pass as a legacy vault,
and merges floor through their parents' effective manifests); resolver
fallback adopts the higher-seq verified entry; entries verify against
both parent rosters; resolve_conflicts_inner partitions the manifest
before any disk write; integrity_delta_ok refuses foreign map keys.
Tests grew from 4 to 8 (live-shape mixed adoption, subdir keep-side,
60-commit deletion chain, resolver max-seq fallback). Verified: core
1310/0/1, runtime 200/0/0, clippy 0. Accepted residuals: an
older-sibling merge with both-old content plus a same-old entry remains
indistinguishable from an honest keep-side pick without decryption
(device-keyholder threat, pre-existing); an entry-advance for merged
field-merged content is now possible via the max-seq fallback.
