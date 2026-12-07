---
title: "Auto-Sync"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-runtime
source_of_truth: "repo://baluard/crates/baluard-runtime/src/autosync.rs"
relationships:
  - "Coordinates Vault Sync and P2P Sync"
avoid:
  - "Background sync"
  - "sync loop"
description: "Background coordinator serializing unlocked vault mutations and periodic or debounced Vault Sync cycles."
tags: [domain, sync]
---

# Auto-Sync

## Definition

The background coordinator that serializes unlocked vault mutations and periodic or debounced [Vault Sync](pylos://domain/entities/vault-sync.md) cycles under a single cycle lock, pausing when a merge conflict requires a decision.

## Invariants

- Runs under a single per-vault cycle lock.
- Pauses automatically when merge conflict resolution is required.

## Avoid

Background sync, sync loop.
