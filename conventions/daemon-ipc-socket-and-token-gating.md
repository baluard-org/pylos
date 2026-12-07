---
title: "Daemon IPC socket permissions and token gating"
type: convention
slug: conv.ipc.socket-security
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - baluard-daemon
  - desktop
enforced_by:
  - repo://baluard/crates/baluard-daemon/src/main.rs
anti_patterns:
  - "Accepting in_path or out_path on desktop import/export IPC"
  - "Binding daemon socket without 0600 umask"
description: "Daemon Unix sockets must bind with mode 0600, reject in_path/out_path over IPC, and run Tauri IPC commands in spawn_blocking."
tags: [conventions, ipc, daemon, security]
---

# Daemon IPC socket permissions and token gating

## Rule

`baluard-daemon` must create Unix sockets with mode `0600` (`umask(0177)`). `vault.import` and `vault.export` IPC routes must reject `in_path` and `out_path` payload keys. Desktop Tauri commands calling the daemon must run inside `spawn_blocking`.

## Rationale

Mode `0600` isolates the socket to the owning OS user, rejecting path keys prevents arbitrary file read/write primitives from compromised webviews, and `spawn_blocking` keeps the UI thread responsive.
