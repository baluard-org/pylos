---
title: "Cryptographic invariants and memory zeroization"
type: convention
slug: conv.security.zeroize
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - baluard-core
  - baluard-runtime
  - baluard-daemon
enforced_by:
  - repo://baluard/crates/baluard-core/src/keys/hierarchy.rs
anti_patterns:
  - "Hand-written wipe loops"
  - "Deriving Debug that prints key bytes"
description: "Key material, passkey secrets, TOTP seeds, and PIN escrows must zeroize on drop and preserve AES-256-GCM / Argon2id / X25519 / Ed25519 / HPKE invariants."
tags: [conventions, security, crypto, zeroize]
---

# Cryptographic invariants and memory zeroization

## Rule

All key material, passkey secrets, TOTP seeds, master passwords, and session PIN escrow buffers must implement `zeroize::Zeroize` on drop. Key types must redact secret bytes in `Debug`. Core cryptographic algorithms (AES-256-GCM, Argon2id, X25519/Ed25519, HPKE, and ChaCha20-Poly1305 for the ADR 0114 tether channel) must not be weakened.

## Rationale

Hand-written wipe loops can be eliminated by the compiler as dead stores in release builds. Redacted `Debug` prevents secret leakage to logs.
