---
title: "ADR 0118. Baluard Supporter Subscription with Free TOTP"
type: decision
status: accepted
created: 2026-12-08
owners:
  - Esteban
supersedes:
  - ADR0102-store-sync-subscription.md
description: "The store subscription is Baluard Supporter; it gates vault sync and shared vaults. TOTP code generation is free on every channel."
tags: [adr]
---

# ADR 0118. Baluard Supporter Subscription with Free TOTP

> Status: Accepted (2026-12-08). Supersedes ADR 0102. The paid tier is Baluard Supporter, 9.99 USD per year through the store subscription. Vault sync and shared vaults are the gated features. TOTP code generation is free on every channel. Storing, viewing, and editing TOTP seeds stay free everywhere, as before.

## Context

ADR 0102 gated sync, sharing, and TOTP live-code generation on the store mobile build. Two facts invalidate that shape now.

First, the gate set was too wide. Every mainstream credential manager ships verification codes free. Codes live next to the password in the same entry. A paywall there reads as a feature ransom, hurts the store review, and breaks the brand honesty rule.

Second, the name collided with a real group. "Baluard Fellowship" names the closed tester group that receives the app free through the companion unlock (ADR 0104). The paid tier must not carry that name.

The monetization model itself still holds. The store listing stays free, recurring costs need a recurring fee, and F-Droid and desktop stay fully free. The gate lives in the mobile app layer only.

## Decision

1. The paid tier is Baluard Supporter. The product identifiers do not change: `baluard_supporter_yearly` on both stores. The App Store subscription, its group, and the in-app upgrade sheet all display "Baluard Supporter".
2. Baluard Supporter gates exactly two features. Feature one is [Vault](pylos://domain/entities/vault.md) sync to the user's own git repository. Feature two is shared vaults: creation, invites, joins, and member surfaces. Sync still gates completely: provider connect, sync setup, manual sync, and automatic sync.
3. TOTP code generation is free on every channel. The live-code card renders for every user. The entitlement no longer carries a TOTP flag. A store listing may not name codes as paid.
4. The free tier statement in store copy reads: local storage stays free and unlimited. It covers passwords, cards, identities, notes, and verification codes.
5. The Fellowship phase stays comp'd access for the closed tester group through the Android companion check (ADR 0104). Only Android companion users see the "Baluard Fellowship" card on the settings screen, with its own thank-you sheet. iOS has no companion path, so it has no Fellowship surface until a design exists.
6. All other ADR 0102 terms carry forward unchanged. The list: free listing forever. The planned lifetime product. No core-layer gating. Local vault integrity on lapse. Local purchase evaluation. No retro-gating beyond the disclosed set.

## Consequences

The store build loses one paywall surface (the live-code card), which lowers review friction on the first App Store submission. The subscription sells a smaller feature set, so conversion rests entirely on multi-device and multi-user needs. That is the honest shape: a single-device user never meets the paywall.

`Monetization.kt` carries the entitlement model; `Entitlements` exposes sync and sharing gates only. The Fellowship settings card and its sheet keep the Fellowship brand for testers.

Store listings must never name codes as paid. The App Store description lists verification codes under free features. The ToS names Baluard Supporter as sync and shared vaults only.

## Considered options

- Keep TOTP paid (ADR 0102 shape). Dropped. Codes are table stakes in 2026. A paywall on the live-code card reads as a feature ransom and risks Guideline 3.1.2 friction on the first submission.
- Rename the paid tier to something other than a product name, for example "Baluard Complete". Dropped: "Supporter" matches the product identifier and the honest framing that the fee funds the project, not a feature bundle.
- Keep the Fellowship name for the paid tier and rename the tester group. Dropped: Esteban reserves "Fellowship" for the closed testers who receive the app free.
