---
title: "ADR 0125. Cipher Type Conversion With Field Disposition"
type: decision
status: accepted
created: 2026-12-13
updated: 2026-12-13
owners:
  - Esteban
date: 2026-12-13
deciders:
  - Esteban
ticket: []
supersedes: []
artifact: ""
links: []
asana: []
description: "Cipher type conversion is one daemon route that maps natural targets, parks discrete values in custom fields, appends leftovers to notes, and refuses where preservation would lie."
tags: [adr]
---

# ADR 0125. Cipher Type Conversion With Field Disposition

> Status: Accepted (2026-12-13)

## Context

The user need: recycle an entry whose password no longer serves, and keep its notes. The core update path already accepts a kind swap. No dedicated conversion exists.

Three hazards block a naive swap.

Passkey carry-forward fires only for Login-to-Login updates (`repo://baluard/crates/baluard-core/src/vault/ciphers.rs`, passkey inherit block). Any kind swap destroys passkey private keys, and the user loses the account until re-registration.

Structured secrets never cross trust boundaries, but notes do. The bridge fill response strips `totp_uri`, `fido2_credentials`, and private keys from structured data, then passes `notes` raw to the paired browser extension (`repo://baluard/crates/baluard-runtime/src/bridge_policy.rs`, `bridge_fill_response`). MCP login reads strip notes entirely. So field placement decides what the extension and agents can read.

The trust boundary is unsound today. The bridge fence checks the stored kind but never the incoming kind. The generic update parses the kind payload with a silent fallback to the stored kind (`repo://baluard/crates/baluard-runtime/src/domains/ciphers.rs`, PATCH builder). Both holes exist now, independent of this feature.

Doctrine forbids history rewrites. Any fix must self-heal on the installed fleet through normal sync.

## Decision

Conversion is an ordinary cipher update with a different kind, issued through one new daemon route: `cipher.convert {id, target}`. Clients render the route's report. They own no conversion logic.

The route computes a field disposition before it writes. The rules, in order:

1. Fields with a natural target in the destination kind map through an explicit per-pair table. All 72 kind pairs get reviewed by hand. No name matching.
2. Discrete values without a target become custom fields. Hidden type for secrets: password, TOTP seed, private key, passphrase, CVV, PIN, national ID numbers. Text type for non-secrets: username.
3. Every other unmapped value appends to notes below a `--- Converted from <Kind>, <date> ---` header. Existing notes text is kept. The block appends; it never overwrites.
4. Bare metadata drops: favicon, password revision date, autofill flag.

The route hard-refuses three cases. A cipher holding passkeys: delete them through the existing flow first. SigningKey in both directions. Conversion into SshKey, because an empty key is useless. SshKey as source stays allowed through Hidden custom fields.

The client confirm dialog lists mapped, moved, and refused items from the report. It names one fact: notes and custom fields are readable by the paired browser extension.

Two pre-existing fixes ship with this work. The bridge fence gains an incoming-kind check. The generic update rejects a kind change instead of falling back silently.

The convert report carries labels only, never values. Builder strings are zeroized on drop.

## Considered options

- Drop unmapped fields behind a client confirm dialog. Dropped because the desktop schema omits `fido2_credentials`. Passkeys and TOTP seeds were lost silently. Every client duplicated remap logic.
- Serialize everything into notes (the first refinement). Dropped because masked fields lose masking, and secret text crosses the bridge and reaches agents on note-carrying kinds.
- Keep the core dumb and validate in clients. Dropped because the bridge fence and the generic update both let a kind swap through today. Client-side trust is unsound.

## Consequences

- No silent data loss. The mapping matrix collapses into one disposition rule. Extension, CLI, and mobile inherit safety from the route.
- After conversion a password lives twice: in a Hidden custom field and in the capped history (10 entries). This is accepted.
- A conversion is a mailbox, not a lossless cycle. Converted blocks never parse back into fields. A reverse conversion re-enters values by hand.
- Sync treats a conversion as a normal forward commit. A cross-type merge already raises a conflict on field `type` (`repo://baluard/crates/baluard-core/src/sync/conflict.rs`). Identical conversions from two devices need a test. The conflict UI needs a localized type label.
- Exposure class: secrets in notes and custom fields cross the bridge, the same as any SecureNote today. Nothing crosses that was already fenced.
- Owed verification before ship: notes in the search index, the MCP SecureNote read projection, and mobile edit paths.

## References

- `cipher.convert` (new daemon route)
- `repo://baluard/crates/baluard-core/src/vault/ciphers.rs` (update_cipher, passkey carry-forward, password history cap)
- `repo://baluard/crates/baluard-runtime/src/bridge_policy.rs` (bridge fence, fill response shaping)
- `repo://baluard/crates/baluard-runtime/src/domains/ciphers.rs` (generic update kind fallback)
- `repo://baluard/crates/baluard-core/src/sync/conflict.rs` (cross-type conflict arm)
