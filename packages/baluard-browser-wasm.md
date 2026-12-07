---
title: "baluard-browser-wasm"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-browser-wasm"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: core
rollout: production
depends_on:
  - baluard-core
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-browser-wasm/src/lib.rs
sources:
  - repo://baluard/crates/baluard-browser-wasm/src/lib.rs
description: "WebAssembly build of Baluard crypto and standalone git vault mode for the browser extension (ADR 0118)."
tags: [rust, wasm, browser]
---

# baluard-browser-wasm

## Role

Compiles core vault decryption and standalone git operations to `wasm32-unknown-unknown` for the browser extension.

## Depends on

- `baluard-core`

## Exposes (stable surface; safe to build on)

- WASM-exported vault and Noise/HPKE helpers consumed by `browser`.

## Does NOT expose (internal; may change without notice)

- Internal linear-memory buffers.
