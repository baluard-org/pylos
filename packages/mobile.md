---
title: "mobile"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "mobile"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on:
  - baluard-uniffi
exposes:
  - kind: glob
    id: repo://baluard/mobile/shared/src/**/*.kt
sources:
  - repo://baluard/mobile/AGENTS.md
description: "Kotlin Multiplatform and Compose Multiplatform mobile app (Android and iOS shipped)."
tags: [mobile, kotlin, compose, android]
---

# mobile

## Role

Implements the Kotlin Multiplatform mobile client, Android autofill service, quick-settings tile, the iOS credential provider extension, and Maestro E2E harness.

## Depends on

- `baluard-uniffi`

## Exposes (stable surface; safe to build on)

- Mobile UI screens, ViewModels, and Android autofill integration.

## Does NOT expose (internal; may change without notice)

- Internal `:autofill` process IPC flag files and Maestro test helpers.
