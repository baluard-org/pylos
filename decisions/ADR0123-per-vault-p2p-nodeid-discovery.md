---
title: "ADR 0123. Per-vault P2P NodeId derivation and encrypted-roster discovery"
type: decision
status: accepted
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
date: 2026-12-09
deciders:
  - Esteban
ticket: []
supersedes: []
artifact: ""
links:
  - ADR0113-optional-p2p-sync-transport.md
  - ADR0122-supporter-auto-sync-p2p-sharing.md
asana: []
description: "Derive each device's iroh key per vault and publish NodeIds through the encrypted settings map so enrolled devices dial each other with no copy-paste and no repo disclosure."
tags: [adr, p2p]
---

# ADR 0123. Per-vault P2P NodeId derivation and encrypted-roster discovery

> Status: Accepted (2026-12-09). Extends ADR 0122 with the discovery design. Implemented in baluard commit 9c454e35. The HKDF per-(device, vault) seed lives in the P2P transport module. Peer NodeIds publish through the encrypted settings map. A supervisor task dials enrolled peers after every successful sync cycle and stamps per-peer last-seen times.

## Context

Baluard ships optional P2P sync over `iroh` ([ADR 0113](pylos://decisions/ADR0113-optional-p2p-sync-transport.md)). [ADR 0122](pylos://decisions/ADR0122-supporter-auto-sync-p2p-sharing.md) makes P2P sync an entitlement-gated feature, so this design operates behind `p2pUnlocked`.

Today `P2pManager::start` takes the device signing seed and builds the `iroh` `SecretKey` from it (`repo://baluard/crates/baluard-runtime/src/p2p.rs`). The resulting NodeId equals the device signing public key.

The device roster `meta/devices.json` is plaintext bookkeeping in the vault git repository. It publishes every device signing public key by design.

`iroh` DNS and pkarr discovery resolve a NodeId to relay and direct addresses. Any reader of the vault repository can map a device key to addresses and connection times while P2P sync is enabled.

Two problems follow. Repo readers learn device reachability, and one NodeId links a device across every vault it joins.

P2P participants are always unlocked when they sync. The encrypted settings map (`settings.enc`) syncs inside signed commits and stays unreadable to the keyless sync walker. It already hides device display names for the same reason (`EncryptedSettings.device_names`).

## Decision

1. Derive the iroh key per vault. `iroh_seed = HKDF(device_signing_seed, salt = vault_id, info = "baluard p2p node key")`. The NodeId stops matching the roster signing key, and a device presents a different NodeId in every vault.
2. Publish NodeIds through the encrypted settings map. `EncryptedSettings.p2p_node_ids` maps device UUID to NodeId hex. Each device writes only its own entry on `p2p enable`. The signed-commit rules carry the change, and the map stays ciphertext on any remote.
3. Resolve peers at enable time. `p2p enable` runs a git pull first. It reads peer NodeIds from the decrypted settings and feeds them to `RosterAuthorizer` and the dial list. Revocation drops the entry with the roster delta and closes open streams under the existing rule.
4. Sync automatically, behind the entitlement. Daemon and CLI dial enrolled peers on startup, after a local commit, and when a peer NodeId first appears. Mobile syncs on foreground resume. The status JSON gains per-peer last-seen timestamps, so a stalled sync has a visible reason.
5. Keep manual dial as the fallback path. `sync p2p sync <node-id>` stays for restricted setups and support flows.

## Considered options

- Plaintext NodeId entry in `meta/devices.json`: we drafted it, and dropped it. The repository already exposes signing keys, and discovery turns a NodeId into addresses and timing.
- Keep NodeId equal to the signing key (current code): rejected. It widens the existing exposure and links devices across vaults.
- A separate discovery service: rejected. It adds a metadata holder and breaks the no-Baluard-server posture.

## Consequences

- Enrolled, unlocked, entitled devices dial each other with no NodeId copy-paste and no account.
- [Vault](../domain/entities/vault.md) repositories stop disclosing P2P reachability. Remotes hold NodeIds only as ciphertext inside `settings.enc`.
- One derived key per device per vault replaces key reuse. Derivation is deterministic, so existing vaults need no migration file.
- The n0 relay and discovery metadata exposure remains for live traffic. The white paper and privacy page disclose it since 2026-12-09.
- The device signing key keeps its single purpose. The iroh key is a derived, per-vault credential that revocation retires with the roster delta.
