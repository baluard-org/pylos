---
title: "ADR 0067. The Phrase Is the Last Key"
type: decision
status: accepted
created: 2026-09-29
updated: 2026-12-07
owners:
  - Esteban
date: 2026-09-29
deciders:
  - Esteban
description: "Migrated from baluard/docs/adr/0067-the-phrase-is-the-last-key.md."
tags: [adr]
---

# ADR 0067. The Phrase Is the Last Key

> Status: Accepted (2026-09-29)

## Context

A [Space](../domain/entities/space.md) must remain recoverable if every admin device is lost. In that case no admin quorum can approve recovery. The personal-vault phrase recovery resets its device registry, but a Space roster is required for peers to verify signatures.

## Decision

Escrow the Space Root Key under an offline BIP-39 phrase in plaintext, git-tracked `meta/recovery-kit.json` on the `meta/**` Admin row. Possession of the phrase is approval. The kit has no status machinery, request flow, or expiry, and bypasses quorum. An admin disables it by removing the file.

Space recovery binds a new device into the live Owner member row's subtree and never resets the roster. Rotation updates the kit in both rotation paths. An absent kit is a no-op, while a damaged kit fails rotation rather than leaving an unusable phrase. The recovery ceremony is specified in `docs/security/emergency-org-identity.md`.

## Consequences

Anyone holding the phrase holds the Space while the file exists. Losing the phrase and every admin device loses the Space. A hostile admin who rewrites the kit gains no additional power because the kit is useful only when no admin device survives. The file format is validated when loaded, and vault-ID mismatch is reported as a file mismatch before parsing the phrase.

## References

- `docs/security/emergency-org-identity.md`
- S1b per-device activity log
- P4 rotation semantics

## Corrections (2026-12-22)

This record was audited against the current source. Where the original text conflicts with the code, the living references and current source take precedence.

Space recovery enrolls a fresh member row. It does not bind to an existing Owner row. The new row is Owner when no live admin remains or on solo takeover; the founder is tombstoned. Beside a surviving guardian it is Admin. Legacy personal vaults without a member directory refuse kit recovery. Rotation updates the kit in both rotation paths. An absent kit is a no-op, while a damaged kit fails rotation rather than leaving an unusable phrase. The recovery ceremony is specified in `repo://baluard/docs/security/emergency-org-identity.md`.
- `repo://baluard/docs/security/emergency-org-identity.md`
