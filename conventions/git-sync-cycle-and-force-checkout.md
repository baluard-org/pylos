---
title: "Git sync cycle ordering and force checkout"
type: convention
slug: conv.sync.cycle-order
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - baluard-core
  - baluard-runtime
enforced_by:
  - repo://baluard/crates/baluard-core/src/sync/mod.rs
anti_patterns:
  - "pull before commit"
  - "checkout_head(None)"
description: "Vault Sync must run commit -> pull -> push and use force checkout on pull."
tags: [conventions, sync, git]
---

# Git sync cycle ordering and force checkout

## Rule

Every [Vault Sync](pylos://domain/entities/vault-sync.md) cycle must execute strictly in `commit -> pull -> push` order. Pull checkouts must pass `CheckoutBuilder::new().force()`.

## Rationale

Pulling before committing risks overwriting uncommitted local vault changes, and `checkout_head(None)` leaves stale worktree files that revert remote updates on the next commit.

See also: [Vault](../domain/entities/vault.md).
