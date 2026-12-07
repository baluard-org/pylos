---
title: "baluard-cli"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-cli"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on:
  - baluard-core
  - baluard-runtime
  - baluard-daemon
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-cli/src/main.rs
sources:
  - repo://baluard/crates/baluard-cli/src/main.rs
description: "Command-line client (clap): daemon-first IPC with --direct fallback."
tags: [rust, cli]
---

# baluard-cli

## Role

Provides the command-line interface for vault management, sync, recovery, SSH agent control, and agent policy administration.

## Depends on

- `baluard-core`
- `baluard-runtime`
- `baluard-daemon`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- `baluard` CLI subcommands and exit codes.

## Does NOT expose (internal; may change without notice)

- Internal command formatting and prompt helpers.
