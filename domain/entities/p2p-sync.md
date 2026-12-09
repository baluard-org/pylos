---
title: "P2P Sync"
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
  - "Gated by enrolled Device roster; coordinated with Auto-Sync and Vault Sync"
avoid:
  - "Mesh sync"
  - "direct sync"
description: "Direct peer-to-peer vault synchronization over an encrypted endpoint (ADR 0113)."
tags: [domain, sync, p2p]
---

# P2P Sync

## Definition

Direct peer-to-peer vault synchronization over an encrypted endpoint, gated by the active enrolled [Device](pylos://domain/entities/device.md) roster and coordinated with [Auto-Sync](pylos://domain/entities/auto-sync.md) and [Vault Sync](pylos://domain/entities/vault-sync.md) roster updates.

## Invariants

- Requires an active enrolled device in `meta/devices.json`.
- Coordinates with Auto-Sync cycle lock.
- The iroh node seed derives per (device, vault) pair; the NodeId never equals the roster signing pubkey.
- Peer NodeIds publish only through the encrypted settings map, keyed by device UUID.
- Each device writes its own map entry, and revocation removes it with the roster delta.
- A peer missing from the encrypted map is not enrolled and is refused.

## Avoid

Mesh sync, direct sync.
