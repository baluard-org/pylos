---
title: "baluard-uniffi"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-uniffi"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: core
rollout: production
depends_on:
  - baluard-core
  - baluard-runtime
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-uniffi/src/lib.rs
sources:
  - repo://baluard/crates/baluard-uniffi/src/lib.rs
description: "UniFFI bindings exposing the Baluard runtime to the Kotlin Multiplatform mobile app (Kotlin and Swift)."
tags: [rust, uniffi, mobile]
---

# baluard-uniffi

## Role

Bridges `baluard-core` and `baluard-runtime` into Kotlin Multiplatform via UniFFI for Android and iOS clients.

## Depends on

- `baluard-core`
- `baluard-runtime`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- UniFFI-exported functions and types for `mobile`.

## Does NOT expose (internal; may change without notice)

- Internal FFI handle tables.
