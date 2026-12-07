---
title: "No private or sensitive material in commits"
type: convention
slug: conv.security.no-secrets
level: MUST
status: enforced
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
applies_to:
  - all
enforced_by:
  - repo://baluard/AGENTS.md
anti_patterns:
  - "Committing .env files, tokens, or real vault exports"
description: "Never commit credentials, tokens, API keys, passwords, private keys, or real vault data to git."
tags: [conventions, security, git]
---

# No private or sensitive material in commits

## Rule

Never commit credentials, tokens, API keys, passwords, private keys, signing material, `.env` files, provider tokens, or real vault data. All test fixtures must use synthetic secrets.

## Rationale

Both `baluard` and `pylos` are public or intended to be public; any committed secret is permanently exposed in git history.
