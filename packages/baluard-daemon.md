---
title: "baluard-daemon"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-daemon"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: service
rollout: production
depends_on:
  - baluard-core
  - baluard-runtime
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-daemon/src/main.rs
  - kind: file
    id: repo://baluard/crates/baluard-daemon/src/lib.rs
sources:
  - repo://baluard/crates/baluard-daemon/src/main.rs
description: "Background IPC daemon serving the Unix domain socket protobuf gateway and SSH agent."
tags: [rust, daemon, ipc, ssh-agent]
---

# baluard-daemon

## Role

Runs the resident background daemon that owns unlocked vault memory, the `0600` Unix domain socket IPC gateway, and the SSH agent socket.

## Depends on

- `baluard-core`
- `baluard-runtime`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- Protobuf IPC gateway routes and SSH agent listener.

## Does NOT expose (internal; may change without notice)

- Internal handler dispatch and socket lifecycle loops.
