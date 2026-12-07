---
title: "Space"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-core
source_of_truth: "repo://baluard/crates/baluard-core/src/vault/space_meta.rs"
relationships:
  - "Lives in a Vault; contains Collections (Shared folders)"
avoid:
  - "Organization"
  - "workspace"
description: "Personal, family, or team sharing boundary within a Vault."
tags: [domain, sharing, space]
---

# Space

## Definition

The sharing and RBAC boundary of a [Vault](pylos://domain/entities/vault.md), starting in personal shape and flipping to team shape (`meta/space-shape.json`).

## Invariants

- Personal vs team shape is detected via `shape_flipped`, never by `meta/members/` presence.
- Collections within a Space are presented as "Shared folders" in user-facing UI.

## Avoid

Organization, workspace.
