---
title: "Troubleshooting: Maestro DADB conflicts with adb server and inputText wedges on long strings"
type: quirk
status: active
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
package: "mobile"
description: "Running adb server breaks Maestro DADB USB access; inputText wedges past ~1000 chars and ignores id: selectors."
sources:
  - repo://baluard/mobile/AGENTS.md
tags: [troubleshooting, mobile, android, maestro]
---

# Troubleshooting: Maestro DADB conflicts with adb server and inputText wedges on long strings

## Symptom

Maestro fails at `deviceInfo` with `DeviceServerDiedException`, or `inputText` stalls mid-stream on long join-intro codes or types into the wrong field.

## Cause

Maestro DADB opens phone USB nodes directly, conflicting with a running `adb` server or orphaned `bin/maestro` process. `inputText` also stalls past ~1000 characters and ignores `id:` keys.

## Resolution

1. Run `adb kill-server` and clear stale Maestro processes before flows; never run `adb` during a Maestro flow.
2. Chunk strings over ~200 chars into separate `inputText` steps.
3. `tapOn` the target field, run `inputText`, then `hideKeyboard` before tapping the next field.

See also: [Device](../domain/entities/device.md).
