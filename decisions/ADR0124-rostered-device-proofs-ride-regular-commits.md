---
title: "ADR 0124. Rostered-Device Proofs Ride Regular Commits"
type: decision
status: accepted
created: 2026-12-11
updated: 2026-12-11
owners:
  - Esteban
date: 2026-12-11
deciders:
  - Esteban
ticket: []
supersedes: []
artifact: ""
links:
  - pylos://decisions/ADR0081-the-proof-rides-the-commit.md
  - repo://baluard/crates/baluard-core/src/sync/engine.rs
asana: []
description: "Verifier admits enrollment-proof writes on regular commits by rostered devices; the refusal from 3915d7c5 is removed."
tags: [adr]
---

# ADR 0124. Rostered-[Device](../domain/entities/device.md) Proofs Ride Regular Commits

## Context

The 2026-11-18 BL0001 hardening (commit 3915d7c5) refused every non-admission write to `meta/enrollments/*.proof` in `check_delta_path`. Real vaults hold sweep-shaped commits: a rostered Owner or Admin device re-added its own proof inside a plain commit before that rule existed. Pre-hardening policy admitted those writes through the `meta/**` Admin row. The refusal fired retroactively and wedged every fresh clone and phrase enrollment on such vaults. The 2026-12-11 iPad report hit exactly this shape.

Dual peer review found the refusal blocks no attack. Admission commits bypass it at the `bootstrap_key` early return. Structural clone walks cannot verify proof signatures at all, so forged admissions already passed before and after. An Admin grants trust through `meta/devices.json` and needs no proof file. The admission fallback keys on proof content. It skips devices already in the parent roster, and scans whole trees, so a proof on a regular commit is inert state.

## Decision

`check_delta_path` admits `.proof` writes on regular commits. A proof for an already-rostered device grants nothing: trust lives in the roster key, and the admission fallback skips rostered devices. The `meta/**` Admin row stays the only gate for who may write one. A non-admin write refuses at staging by path-set revert and at the verify walk with a policy violation. Commit 6f6531f8 (2026-12-11) removes the refusal and locks both gates with tests.

## Considered options

Scoped refusal keyed on roster membership: dropped. The poisoned blob schema is unknown, so a parse or id-match predicate can still refuse and fail to fix the bug. History rewrite: dropped. Descendant commits by other devices cannot be re-signed without their keys. Grandfathering by commit date or version marker: dropped. Commit dates are attacker-chosen and git history carries no client-version field; the clone walk is TOFU and holds no Root Key.

## Consequences

- Fresh clones and enrollment re-verification accept pre-hardening histories again.
- Staging and peer verification agree on proof writes; no commit can wedge peers by carrying a proof.
- The clone path still accepts admission commits it cannot cryptographically check. That is the documented TOFU limit of `ProofMode::Structural` and stays unchanged.
- Clients built between 2026-11-18 and this fix keep refusing old histories until they update.
