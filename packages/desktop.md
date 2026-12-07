---
title: "desktop"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "desktop"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on:
  - baluard-core
  - baluard-daemon
  - baluard-proto
exposes:
  - kind: file
    id: repo://baluard/desktop/src/App.jsx
sources:
  - repo://baluard/desktop/src/App.jsx
description: "Tauri v2 and SolidJS desktop application for Windows, macOS, and Linux."
tags: [desktop, tauri, solidjs, javascript]
---

# desktop

## Role

Provides the cross-platform desktop UI built on Tauri v2, SolidJS, and Tailwind CSS, communicating with `baluard-daemon` via `spawn_blocking` IPC.

## Depends on

- `baluard-core`
- `baluard-daemon`
- `baluard-proto`

## Exposes (stable surface; safe to build on)

- Desktop application shell and UI components.

## Does NOT expose (internal; may change without notice)

- Internal SolidJS contexts and Tauri invoke wrappers.
