---
title: "UX: hide the machinery and use plain language"
type: convention
slug: conv.ux.plain-language
level: SHOULD
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - desktop
  - browser
  - mobile
anti_patterns:
  - "Exposing Git terms, UUIDs, epochs, or raw error codes in UI"
  - "Calling entries 'ciphers' or collections 'collections' in UI"
description: "User-facing interfaces must hide Git/crypto internals, use 'entry' and 'Shared folders', and print commands rather than running sudo."
tags: [conventions, ux, terminology]
---

# UX: hide the machinery and use plain language

## Rule

User-facing UI must show entries, folders, and a sync status dot, never raw Git terms, crypto terms, epochs, tokens, sockets, UUIDs, or raw error codes. Use "entry" instead of "cipher" and "Shared folders" instead of "Collections". When a system dependency is missing, print the install command for the user rather than invoking `sudo`.

## Rationale

Baluard targets non-technical users as well as engineers; exposing internal machinery adds friction and confusion.
