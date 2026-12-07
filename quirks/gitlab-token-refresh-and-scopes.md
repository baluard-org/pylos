---
title: "Troubleshooting: GitLab rolling token refresh and provider config parse order"
type: quirk
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "baluard-core"
description: "Concurrent GitLab OAuth refreshes invalidate earlier token pairs, and connect_pat must parse config before clearing payload buffers."
sources:
  - repo://baluard/crates/baluard-core/src/providers/mod.rs
tags: [troubleshooting, providers, gitlab, oauth]
---

# Troubleshooting: GitLab rolling token refresh and provider config parse order

## Symptom

Concurrent GitLab syncs fail with unauthorized errors after token refresh, or `connect_pat` drops provider configuration overrides.

## Cause

GitLab rolling token refresh immediately invalidates the previous refresh token. In `connect_pat`, clearing sensitive payload buffers before `parse_provider_config` discards overrides.

## Resolution

1. Serialize GitLab OAuth token refreshes with a mutex.
2. Execute `parse_provider_config` before zeroizing sensitive payload buffers in `connect_pat`.
3. Require `api` scope for GitLab OAuth device flow repository creation.
