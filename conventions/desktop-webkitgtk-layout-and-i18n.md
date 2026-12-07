---
title: "Desktop WebKitGTK layout, modal accessibility, and i18n parity"
type: convention
slug: conv.desktop.ui
level: SHOULD
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - desktop
anti_patterns:
  - "Hardcoded English UI strings"
  - "abspos with inset-y-0 for non-overlay controls"
description: "Desktop UI uses flex layout for controls, FocusTrap for modals, and t() keys with 4-locale parity."
tags: [conventions, desktop, a11y, i18n]
---

# Desktop WebKitGTK layout, modal accessibility, and i18n parity

## Rule

Compose non-overlay desktop controls with flex children rather than abspos with logical inset shorthands (`inset-y-0`). Wrap modals in `<FocusTrap>` with Esc dismissal and ARIA dialog attributes. Use `t("key")` for all user-facing strings with parity across `en.json`, `es.json`, `fr.json`, and `pt.json`.

## Rationale

Prevents WebKitGTK 2.44 layout regressions, preserves keyboard accessibility, and keeps all shipped translations complete.
