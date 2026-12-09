---
title: "Investigations"
type: reference
status: active
---

# Investigations

This folder holds root-cause analyses and reproduction evidence for complex bugs.

## Active

- [Tether pairing implementation gates](2026-12-09-tether-pairing-gates.md) - XN harness and QR codec gates discharged; screen-scan and MITM-grind tests remain.

## Rules

- Scaffold from `../templates/investigation.md` and name files `YYYY-MM-DD-<slug>.md` (`PYLON030`).
- Allowed `status:` values: `active`, `resolved`, `abandoned`.
- Closed investigations (`resolved` or `abandoned`) must include `## Root Cause` and `## Resolution` (`PYLON031`) and move to `archive/`.
