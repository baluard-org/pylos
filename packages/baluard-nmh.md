---
title: "baluard-nmh"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-nmh"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: service
rollout: production
depends_on:
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-nmh/src/main.rs
sources:
  - repo://baluard/crates/baluard-nmh/src/main.rs
description: "Browser native messaging host: stdio JSON to daemon protobuf relay."
tags: [rust, browser, nmh]
---

# baluard-nmh

## Role

Relays Chrome and Firefox Native Messaging stdio JSON requests to the `baluard-daemon` protobuf IPC socket.

## Depends on

- `baluard-proto`

## Exposes (stable surface; safe to build on)

- Native messaging host binary entrypoint.

## Does NOT expose (internal; may change without notice)

- Internal stdio framing buffers.
