---
title: "Rust workspace Clippy lints and hermetic keyring tests"
type: convention
slug: conv.rust.workspace
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - baluard-core
  - baluard-runtime
  - baluard-daemon
  - baluard-cli
  - baluard-nmh
  - baluard-mcp
  - baluard-uniffi
  - baluard-browser-wasm
  - baluard-portable-launcher
enforced_by:
  - repo://baluard/Cargo.toml
anti_patterns:
  - "await_holding_lock"
  - "todo! or unimplemented! in workspace crates"
  - "Calling system keyring in cargo test without BALUARD_DISABLE_KEYRING=1"
description: "Enforce Rust edition 2024 workspace Clippy denies and hermetic keyring testing."
tags: [conventions, rust, testing]
---

# Rust workspace Clippy lints and hermetic keyring tests

## Rule

Workspace crates follow Rust edition 2024 and deny `await_holding_lock`, `todo`, `unimplemented`, `dbg_macro`, and `missing_safety_doc`. Automated test runs (`just test`) must set `BALUARD_DISABLE_KEYRING=1`.

## Rationale

`just lint` treats warnings as errors (`-D warnings`), and disabling system keyring access in tests prevents headless hangs on Secret Service prompts.
