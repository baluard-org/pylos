---
title: "Troubleshooting: WebKitGTK mis-lays abspos children using Tailwind v4 logical inset shorthands"
type: quirk
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "desktop"
description: "WebKitGTK 2.44 drops abspos children using inset-y-0 (inset-block) to static flow inside scale/filter-contained columns."
sources:
  - repo://baluard/desktop/src/App.jsx
links:
  - pylos://references/webkitgtk-frontend.md
tags: [troubleshooting, desktop, webkitgtk, css]
---

# Troubleshooting: WebKitGTK mis-lays abspos children using Tailwind v4 logical inset shorthands

## Symptom

Absolutely positioned icons or controls inside vault columns fall back to static flow on Linux WebKitGTK builds.

## Cause

Tailwind v4 compiles `inset-y-0` to CSS `inset-block`. WebKitGTK 2.44 mis-computes `inset-block` on abspos children inside scale/filter-contained parents.

## Resolution

1. Compose input fields and inline controls with flex children instead of abspos.
2. Reserve abspos strictly for true overlays. See [WebKitGTK Frontend Constraints](pylos://references/webkitgtk-frontend.md).
