---
title: "Vault"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-core
  - baluard-runtime
source_of_truth: "repo://baluard/crates/baluard-core/src/vault/mod.rs"
relationships:
  - "Contains Cipher Entry records and Space metadata"
avoid:
  - "Database"
  - "store"
description: "Git-native encrypted repository holding padded-bucket entries and cryptographic metadata."
tags: [domain, vault]
---

# Vault

## Definition

A Git repository storing encrypted [Cipher Entry](pylos://domain/entities/cipher-entry.md) records in padded buckets alongside cryptographic metadata (`meta/`).

## Invariants

- Exactly one `meta/kek-canary.enc` and one KDF salt per vault.
- Unlock must verify the master password against the KEK canary on every path.

## Avoid

Database, store.
