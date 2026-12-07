---
title: "baluard-portable-launcher"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-portable-launcher"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on: []
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-portable-launcher/src/main.rs
sources:
  - repo://baluard/crates/baluard-portable-launcher/src/main.rs
description: "Windows portable launcher binary setting isolated data paths."
tags: [rust, windows, portable]
---

# baluard-portable-launcher

## Role

Launches the Windows portable distribution with `BALUARD_DATA_DIR` scoped beside the executable.

## Depends on

- None.

## Exposes (stable surface; safe to build on)

- Windows portable launcher entrypoint.

## Does NOT expose (internal; may change without notice)

- Internal child-process spawn logic.
