---
title: "baluard-runtime"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-runtime"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: core
rollout: production
depends_on:
  - baluard-core
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-runtime/src/lib.rs
sources:
  - repo://baluard/crates/baluard-runtime/src/lib.rs
description: "Shared vault-session runtime: multi-vault host, state, auto-sync, session PIN escrow, bridge, and rate limiting."
tags: [rust, runtime, autosync]
---

# baluard-runtime

## Role

Provides the shared in-memory vault session runtime, multi-vault host, auto-sync scheduler, session PIN escrow, and rate limiting.

## Depends on

- `baluard-core`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- `VaultHost`, `VaultState`, auto-sync coordinator, and bridge dispatch.

## Does NOT expose (internal; may change without notice)

- Internal cycle lock and PIN escrow buffers.

See also: [Vault](../domain/entities/vault.md).
