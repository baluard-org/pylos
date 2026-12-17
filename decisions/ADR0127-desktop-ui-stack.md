---
title: "ADR 0127. Desktop UI Stack: Retain Tauri v2, Drop Rune, Pivot Native Experiment to GPUI-Kit"
type: decision
status: accepted
created: 2026-12-17
updated: 2026-12-17
owners:
  - Esteban
date: 2026-12-17
deciders:
  - Esteban
ticket: []
supersedes:
  - ADR0108-desktop-ui-stack.md
artifact: ""
links:
  - https://gpui-kit.com/
  - https://github.com/longbridge/gpui-kit
asana: []
description: "Supersedes ADR 0108: keeps Tauri v2 + SolidJS in production, drops Rune due to upstream instability and lack of versioned releases, and redirects the native Rust UI experiment to GPUI-Kit."
tags: [adr, desktop, rust]
---

# ADR 0127. Desktop UI Stack: Retain Tauri v2, Drop Rune, Pivot Native Experiment to GPUI-Kit

## Context

Baluard ships Tauri v2 with SolidJS for its production desktop client. ADR 0108 previously selected Rune (`anomalyco/rune`) as the primary native Rust UI candidate. That decision prioritized Rune's measured screen-reader parity and core-owned secure field. It initiated an isolated prototype in `desktop/src-rune`.

In practice, Rune proved unsuitable as a foundation. The repository has no tagged releases, not even a minor tag. Anomaly pushes frequent breaking changes and refactors directly to `main` while rewriting OpenCode's desktop app on it. Over-indexing on framework-level accessibility led us to accept an unstable, unversioned upstream. Accessibility tooling in the broader Rust and desktop community is an addressable problem.

## Decision

1. Retain Tauri v2 + SolidJS for the production desktop client.
2. Drop Rune (`anomalyco/rune`) and delete `desktop/src-rune`.
3. Redirect any future native Rust desktop UI experiment to GPUI-Kit (`https://gpui-kit.com/`, `https://github.com/longbridge/gpui-kit`).

## Considered options

- **Rune (`anomalyco/rune`), dropped**: We prototyped Rune in `desktop/src-rune` and dropped it. It has zero tagged releases and continuous churn on `main`. It also lacks first-party updater and biometry support.
- **Tauri v2 + SolidJS, retained**: Remains the production desktop stack. Shipping and maintenance continue without disruption.
- **GPUI-Kit (`longbridge/gpui-kit`), selected for the native experiment**: Provides versioned releases on standalone GPUI. It offers a broad widget library and predictable upstream releases.

## Consequences

- Production desktop shipping stays on Tauri v2 + SolidJS with zero disruption.
- `desktop/src-rune` is removed from the repository. Phase 0a shared-crate improvements (`baluard-daemon-client`, `desktop-prefs.json`, `GatewayResponse.mutated`) remain for Tauri and the CLI.
- Future native Rust desktop work will start fresh on `gpui-kit`. It will not carry Rune-specific patterns.
