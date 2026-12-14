---
title: "baluard-core"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-core"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: core
rollout: production
depends_on: []
components:
  - crypto
  - keys
  - vault
  - sync
  - providers
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-core/src/lib.rs
  - kind: glob
    id: repo://baluard/crates/baluard-core/src/**/*.rs
protected:
  - glob: repo://baluard/crates/baluard-core/src/crypto/**
    owner: Esteban
    reason: Cryptographic primitives and key-derivation invariants.
  - glob: repo://baluard/crates/baluard-core/src/keys/**
    owner: Esteban
    reason: Key hierarchy, mlock, and zeroization invariants.
sources:
  - repo://baluard/crates/baluard-core/src/lib.rs
description: "Core library: cryptography, key hierarchy, padded-bucket vault storage, git sync, and forge providers."
tags: [rust, core, crypto, sync]
---

# baluard-core

## Role

Implements all cryptographic primitives, key hierarchy management, padded-bucket vault storage, git synchronization, and forge providers in compiled Rust.

## Depends on

- None (workspace root library crate).

## Exposes (stable surface; safe to build on)

- [Vault](../domain/entities/vault.md) CRUD, key hierarchy, crypto primitives, sync engine, and `ForgeProvider` trait in `crates/baluard-core/src/lib.rs`.

## Does NOT expose (internal; may change without notice)

- Internal bucket padding layout and transient key buffers.
