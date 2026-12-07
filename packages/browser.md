---
title: "browser"
type: package
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "browser"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on:
  - baluard-nmh
  - baluard-browser-wasm
exposes:
  - kind: file
    id: repo://baluard/browser/shared/src/background.js
  - kind: file
    id: repo://baluard/browser/shared/src/content.js
sources:
  - repo://baluard/browser/shared/src/background.js
description: "MV3 browser extension for Chrome and Firefox with desktop NMH, mobile tether, and standalone git modes."
tags: [browser, mv3, javascript, webauthn]
---

# browser

## Role

Implements the Manifest V3 browser extension for Chrome and Firefox, supporting autofill, passkey interception, desktop NMH pairing, mobile tethering, and standalone WASM git mode.

## Depends on

- `baluard-nmh`
- `baluard-browser-wasm`

## Exposes (stable surface; safe to build on)

- MV3 extension background, content, inline, and popup entrypoints.

## Does NOT expose (internal; may change without notice)

- Internal message-passing schemas and offscreen helpers.
