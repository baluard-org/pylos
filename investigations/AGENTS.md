---
title: "Investigations"
type: reference
status: active
---

# Investigations

This folder holds root-cause analyses and reproduction evidence for complex bugs.

## Rules

- Scaffold from `../templates/investigation.md` and name files `YYYY-MM-DD-<slug>.md` (`PYLON030`).
- Allowed `status:` values: `active`, `resolved`, `abandoned`.
- Closed investigations (`resolved` or `abandoned`) must include `## Root Cause` and `## Resolution` (`PYLON031`) and move to `archive/`.

## Active

- [Pairing handshake design for the browser tether](2026-12-09-pairing-handshake-design.md) - resolves the ADR 0114 Appendix A item 13 gate before the tether build.
