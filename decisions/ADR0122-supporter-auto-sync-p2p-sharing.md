---
title: "ADR 0122. Baluard Supporter Gates Auto Sync, P2P, and Sharing"
type: decision
status: accepted
created: 2026-12-09
owners:
  - Esteban
supersedes:
  - ADR0121-supporter-subscription-free-totp.md
description: "Baluard Supporter gates automatic background sync, P2P sync, and shared vaults. Manual git sync and TOTP stay free."
tags: [adr]
---

# ADR 0122. Baluard Supporter Gates Auto Sync, P2P, and Sharing

> Status: Accepted (2026-12-09). Supersedes ADR 0121. Baluard Supporter costs 9.99 USD per year with a 14-day free trial. It gates automatic background sync, P2P device sync, and shared vaults. Manual git sync, TOTP code generation, and local vault storage stay free on every channel.

## Context

ADR 0121 gated all git sync and shared vaults while making TOTP code generation free. That left manual git sync behind the paywall.

Users expect basic backup to their own git repository to work without a subscription. Charging for manual sync blocks single-user multi-device setups and creates review friction.

P2P device sync and automatic background sync add convenience beyond basic manual sync. Shared vaults cover multi-user coordination.

## Decision

1. The paid tier stays Baluard Supporter (`baluard_supporter_yearly`), 9.99 USD per year with a 14-day free trial.
2. Baluard Supporter gates three features: automatic background sync, P2P device sync, and shared vaults.
3. Manual git sync (`syncNow`) is free on every channel. Users can connect a provider and run manual push or pull without a subscription.
4. TOTP code generation and local storage (passwords, passkeys, cards, identities, notes) stay free and unlimited on every channel.
5. Home displays a dismissible supporter banner on milestone and 30-day intervals (`SupporterBannerPolicy`) without blocking any free workflow.
6. The Fellowship phase stays comp'd access for the closed tester group on Android through the companion check (ADR 0104).
7. All other ADR 0102 and ADR 0121 terms carry forward. Free listing forever, no core-layer gating, local vault integrity on lapse, and local purchase evaluation.

## Consequences

`Monetization.kt` exposes `syncUnlocked`, `sharingUnlocked`, and `p2pUnlocked`. `SyncCoordinator.syncNow` runs without a subscription check, while automatic background sync checks the entitlement.

Store listings on Google Play and App Store Connect describe manual git sync, TOTP codes, and local storage as free. They describe Baluard Supporter as automatic sync, P2P sync, and shared vaults.

## Considered options

- Keep all git sync gated (ADR 0121 shape). Dropped: manual sync to a user's own git repository is core to Baluard's promise.
- Gate TOTP code generation (ADR 0102 shape). Dropped: verification codes are table stakes in password managers.

The P2P discovery design extends this decision: [Per-vault P2P NodeId derivation and encrypted-roster discovery](pylos://decisions/proposals/p2p-nodeid-discovery.md).

## Corrections (2026-12-22)

This record was audited against the current source. Where the original text conflicts with the code, the living references and current source take precedence.

The P2P discovery design extends this decision: [Per-vault P2P NodeId derivation and encrypted-roster discovery](pylos://decisions/ADR0123-per-vault-p2p-nodeid-discovery.md).
