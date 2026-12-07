---
title: "baluard-proto"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-proto"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: core
rollout: production
depends_on: []
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-proto/src/lib.rs
  - kind: file
    id: repo://baluard/proto/auth.proto
  - kind: file
    id: repo://baluard/proto/vault.proto
sources:
  - repo://baluard/crates/baluard-proto/src/lib.rs
  - repo://baluard/proto/auth.proto
  - repo://baluard/proto/vault.proto
description: "Compiled Protobuf schemas shared by daemon, runtime, CLI, NMH, and UniFFI."
tags: [rust, protobuf, ipc]
---

# baluard-proto

## Role

Compiles `proto/auth.proto` and `proto/vault.proto` via `prost` into shared IPC request and response types.

## Depends on

- None.

## Exposes (stable surface; safe to build on)

- Generated protobuf message types for the Single-String Protobuf Gateway.

## Does NOT expose (internal; may change without notice)

- Internal prost build script details.
