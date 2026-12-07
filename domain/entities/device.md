---
title: "Device"
type: domain-entity
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
components:
  - baluard-core
source_of_truth: "repo://baluard/crates/baluard-core/src/keys/mod.rs"
relationships:
  - "Enrolled in Vault meta/devices.json"
avoid:
  - "Client"
  - "node"
description: "Enrolled cryptographic endpoint holding an X25519/Ed25519 device identity."
tags: [domain, device, keys]
---

# Device

## Definition

An enrolled endpoint holding an X25519 encryption key and Ed25519 commit-signing key registered in `meta/devices.json`.

## Invariants

- Per-clone identity uses gitignored `meta/device-id`.
- Commit signatures validate against first-parent `meta/devices.json`.

## Avoid

Client, node.
