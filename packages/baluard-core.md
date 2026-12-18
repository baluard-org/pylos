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
  # crypto/ is scoped per file: primitives and key-derivation invariants
  # stay protected; parsing and display-hygiene helpers (cert.rs, mod.rs)
  # are ordinary code. Enumerate new primitive files here when added.
  - glob: repo://baluard/crates/baluard-core/src/crypto/aead.rs
    owner: Esteban
    reason: AEAD construction and AAD invariants.
  - glob: repo://baluard/crates/baluard-core/src/crypto/kdf.rs
    owner: Esteban
    reason: Argon2id KEK derivation and parameter bounds.
  - glob: repo://baluard/crates/baluard-core/src/crypto/hkdf_derive.rs
    owner: Esteban
    reason: HKDF derivation invariants.
  - glob: repo://baluard/crates/baluard-core/src/crypto/hpke_wrap.rs
    owner: Esteban
    reason: HPKE key wrapping suites and info/AAD binding.
  - glob: repo://baluard/crates/baluard-core/src/crypto/device_enroll.rs
    owner: Esteban
    reason: Enrollment proofs, request tags, and key sealing.
  - glob: repo://baluard/crates/baluard-core/src/crypto/standalone_access.rs
    owner: Esteban
    reason: Standalone access code derivation and grant sealing.
  - glob: repo://baluard/crates/baluard-core/src/crypto/pq_sig.rs
    owner: Esteban
    reason: ML-DSA signing keys and anchors.
  - glob: repo://baluard/crates/baluard-core/src/crypto/signature.rs
    owner: Esteban
    reason: Ed25519 signing.
  - glob: repo://baluard/crates/baluard-core/src/crypto/ssh_hybrid.rs
    owner: Esteban
    reason: Composite SSH key container.
  - glob: repo://baluard/crates/baluard-core/src/crypto/totp.rs
    owner: Esteban
    reason: TOTP seed handling and code derivation.
  - glob: repo://baluard/crates/baluard-core/src/crypto/webauthn/**
    owner: Esteban
    reason: WebAuthn ceremony crypto (ES256, challenges, store).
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
