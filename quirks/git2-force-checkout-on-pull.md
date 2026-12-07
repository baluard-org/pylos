---
title: "Troubleshooting: git2 pull leaves stale worktree files without force checkout"
type: quirk
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-core"
description: "git2 checkout_head(None) defaults to GIT_CHECKOUT_NONE, leaving stale files that revert remote changes on the next commit."
sources:
  - repo://baluard/crates/baluard-core/src/sync/mod.rs
tags: [troubleshooting, git, sync]
---

# Troubleshooting: git2 pull leaves stale worktree files without force checkout

## Symptom

After a pull advances `HEAD`, subsequent local commits silently revert remote changes.

## Cause

Calling `checkout_head(None)` in `git2` defaults to `GIT_CHECKOUT_NONE` (a dry-run no-op). `HEAD` advances while stale worktree files remain untouched.

## Resolution

1. Always call `checkout_head(Some(CheckoutBuilder::new().force()))` during pull checkout.
