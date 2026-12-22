---
title: "Cipher Entry"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-core
  - desktop
  - mobile
  - browser
source_of_truth: "repo://baluard/crates/baluard-core/src/types.rs"
relationships:
  - "Stored inside a Vault"
avoid:
  - "Item"
  - "record"
description: "Encrypted vault item (login with optional passkeys, card, identity, SSH key, bank account, driver's license, passport, secure note, or signing key/certificate)."
tags: [domain, cipher]
---

# Cipher Entry

## Definition

An encrypted vault record (`CipherKind`) stored inside a [Vault](pylos://domain/entities/vault.md). User-facing UI calls this "entry", never "cipher".

## Invariants

- Each entry is encrypted with its own 32-byte Item Key.
- Secrets and TOTP seeds must zeroize on drop.

## Avoid

Item, record (in core); "cipher" (in user-facing UI).
