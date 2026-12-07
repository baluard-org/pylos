---
title: "Troubleshooting: Android autofill, TileService API 34+, and AccessibilityService main-thread rules"
type: quirk
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "mobile"
description: "Android 14+ rejects TileService.startActivityAndCollapse(Intent), Dataset.build() throws on empty fields, and AccessibilityService must not block the main thread."
sources:
  - repo://baluard/mobile/AGENTS.md
tags: [troubleshooting, mobile, android, autofill]
---

# Troubleshooting: Android autofill, TileService API 34+, and AccessibilityService main-thread rules

## Symptom

Android 14+ crashes on quick-settings tile launch, `Dataset.build()` throws `IllegalStateException`, or accessibility autofill freezes the UI.

## Cause

API 34+ requires the `PendingIntent` overload for `startActivityAndCollapse`. `Dataset.build()` rejects empty field sets, and `SharedPreferences` caches across `:autofill` and main processes.

## Resolution

1. Branch `TileService` to use `PendingIntent` on Android 14+ (API 34+).
2. Guard and omit empty datasets before calling `Dataset.build()`.
3. Run `BaluardAccessibilityService` decrypts on `AutofillSession.scope`, never `runBlocking`.
4. Coordinate settings across `:autofill` and main via `AutofillFlagFile`.
