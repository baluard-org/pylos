---
title: "Master password verification on every vault.unlock path"
type: convention
slug: conv.security.unlock-verify
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - baluard-runtime
  - baluard-daemon
enforced_by:
  - repo://baluard/crates/baluard-runtime/src/state.rs
anti_patterns:
  - "Short-circuiting unlock without verifying KEK canary"
description: "vault.unlock must verify the supplied master password against the KEK canary on every path, even when already unlocked."
tags: [conventions, security, unlock]
---

# Master password verification on every vault.unlock path

## Rule

`vault.unlock` must verify the supplied master password against `meta/kek-canary.enc` on every invocation path, including when the vault is already unlocked. A failed attempt must burn the rate-limit budget.

## Rationale

Returning success or minting a session token solely because a vault is already unlocked in memory allows unauthenticated callers to bypass master-password verification.
