---
title: "baluard-mcp"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-mcp"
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
    id: repo://baluard/crates/baluard-mcp/src/lib.rs
sources:
  - repo://baluard/crates/baluard-mcp/src/lib.rs
description: "MCP agent server: loopback HTTP and stdio transport with per-read approval (ADR 0116)."
tags: [rust, mcp, agents]
---

# baluard-mcp

## Role

Exposes scoped, per-read-approved credential access to AI agents over loopback HTTP and stdio without exposing the vault.

## Depends on

- `baluard-core`
- `baluard-runtime`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- MCP tool surface gated by `baluard agents policy`.

## Does NOT expose (internal; may change without notice)

- Internal approval queue and session token storage.
