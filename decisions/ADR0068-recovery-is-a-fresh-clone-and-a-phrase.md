---
title: "ADR 0068. Recovery Is a Fresh Clone and a Phrase"
type: decision
status: accepted
created: 2026-09-29
updated: 2026-12-07
owners:
  - Esteban
date: 2026-09-29
deciders:
  - Esteban
description: "Migrated from baluard/docs/adr/0068-recovery-is-a-fresh-clone-and-a-phrase.md."
tags: [adr]
---

# ADR 0068. Recovery Is a Fresh Clone and a Phrase

> Status: Accepted (2026-09-29)

## Context

The [Space](../domain/entities/space.md) Recovery Kit requires a disaster recovery ceremony for a fresh clone. A fresh multi-device clone cannot open a `VaultHandle`: device resolution needs a local keystore to match keywraps, and the clone has none.

## Decision

Implement path-only `recover_device_with_kit`, like `create_introduction`. It unwraps the Root Key with the phrase, verifies the vault canary, creates fresh device keypairs. It seals the keystore under the vault-salt devkey subkey, wraps the key under root-key-keywrap. It adds the registry entry, and binds the device to the live Owner row. It never wipes the roster. The KEK uses the vault-level KDF parameters without a fresh salt, so the device uses the ordinary admin unlock path. Identity adoption uses the existing cross-device heal. The host-level, pre-token route is `vault.recover_kit`, like `join.introduce`.

Run deterministic refusals before disk mutation, in this order: brick guard, kit presence, phrase, Root Key canary, KEK canary, and live Owner resolution. Verify all three canaries: the phrase proves the kit, the Root Key canary proves the vault, and the KEK canary proves the password. Put kit enable, disable, and status behind one Owner/Admin gate, including status. Render a refusal as unknown rather than as an off state.

## Consequences

The ceremony assumes the master password is known; the kit covers device loss, not password loss. Recovery is CLI-first through `baluard vaults recover-kit <slug>` because it runs on a fresh machine before app login. Desktop provides the ordinary admin surface; a login-screen recovery UI is deferred. Repeated recovery on new clones adds devices, each requiring the phrase.

## References

- ADR 0067
- `create_introduction`
- `join.introduce`

See also: [Vault](../domain/entities/vault.md).

## Corrections (2026-12-22)

This record was audited against the current source. Where the original text conflicts with the code, the living references and current source take precedence.

Implement path-only `recover_device_with_kit`, like `create_introduction`. It unwraps the Root Key with the phrase, verifies the root canary, reads `meta/kdf-params.json`, and creates fresh device keypairs. It seals the keystore under the vault-salt devkey subkey and wraps the key under root-key-keywrap. It restores identity from `meta/identity-escrow.json` via HPKE unwrap with the kit phrase hybrid keypair. It enrolls a fresh member row. The row is Owner when no live admin remains or on solo takeover; the founder is tombstoned with the reset-successor marker. Beside a surviving guardian the row is Admin. Vaults without a member directory refuse. It never resets the roster otherwise. The first commit is signed with the kit phrase signer key, which is dropped after the first push. The KEK uses the vault-level KDF parameters without a fresh salt, so the device uses the ordinary admin unlock path. The host-level, pre-token route is `vault.recover_kit`, like `join.introduce`.
Run deterministic refusals before disk mutation: brick guard, kit presence, phrase, Root Key canary, and member-directory/role resolution. The phrase proves the kit and the Root Key canary proves the vault. The supplied password (at least 8 characters) becomes this device's new master password. It seeds the device KEK canary, never the founding credential. Put kit enable, disable, and status behind one Owner/Admin gate, including status. Render a refusal as unknown rather than as an off state.
The ceremony sets a new master password for the recovered device; the old password is never asked. Recovery is available through `baluard vaults recover-kit <slug>` and the desktop login-adjacent `RecoverVaultScreen` (`vault.recover_kit`), which works only on a fresh install for that vault. Repeated recovery on new clones adds devices, each requiring the phrase.
