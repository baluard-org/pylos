---
title: "BL0010: build-android-apk.sh regen guard points at a dead path"
type: ticket
kind: bug
status: done
priority: high
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - mobile
plan: ""
description: "The script's binding drift check looks for a binding file path that does not exist, so it regenerates on every run."
tags: [ticket, mobile, build]
---

# BL0010: build-android-apk.sh regen guard points at a dead path

## Summary

Step 1c of `mobile/scripts/build-android-apk.sh` compares `lib.rs` mtime against `shared/src/commonMain/kotlin/xyz/actitud/baluard/baluard_uniffi.kt`. That path does not exist in the repo, so the missing-file branch fires on every run and regenerates the bindings unconditionally. On a Linux host the regeneration emits a different Kotlin layout (indented block bodies, no column-0 facade functions), which breaks the KMP bridge parse and wipes the expect/actual top-level functions.

## Acceptance Criteria

- [x] The guard path matches the real committed binding file.
- [x] A run with unchanged `lib.rs` skips regeneration.
- [x] The script states or guards the host requirement for a compatible `uniffi-bindgen` layout.

## Notes

Found on 2026-12-12: a routine `--install` run clobbered the hand-extended bridge files mid-build. Workaround until fixed: run cargo-ndk and gradle directly, bypassing the script.

## Outcome

Fixed in commit 39cf8ad6 (2026-12-12): the guard path now points at shared/src/androidMain/kotlin/app/baluard/mobile/uniffi/baluard_uniffi.kt (matches regen-bindings.sh OUT_DIR), and auto-regen is Darwin-only with an explicit skip warning on Linux, because the pinned uniffi-bindgen emits a layout there that breaks the committed KMP bridge parse. An unchanged lib.rs now skips regeneration.
