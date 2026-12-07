---
title: "Vault Sync"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-core
  - baluard-runtime
source_of_truth: "repo://baluard/crates/baluard-core/src/sync/mod.rs"
relationships:
  - "Coordinated by Auto-Sync and P2P Sync"
avoid:
  - "Sync engine"
  - "git helper"
  - "manual sync"
description: "Single runtime orchestration surface for Git repository operations on a vault."
tags: [domain, sync]
---

# Vault Sync

## Definition

The single runtime orchestration surface for Git repository operations on a vault, including initialization, remote configuration, manual commit/pull/push, remote probing, locked background fetch, cancelable clone, and revocation.

## Invariants

- Sync cycles must execute strictly in `commit -> pull -> push` order.
- Pull operations must use force checkout (`checkout_head(Some(CheckoutBuilder::new().force()))`).

## Avoid

Sync engine, git helper, manual sync.
