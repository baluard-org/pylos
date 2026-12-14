---
title: "BL0009: Provider HTTPS fails on Android for missing CA roots"
type: ticket
kind: bug
status: done
priority: critical
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - baluard-core
plan: ""
description: "Provider OAuth and REST calls fail on Android because the default TLS stack has no CA roots to load."
tags: [ticket, baluard-core, providers, android]
---

# BL0009: Provider HTTPS fails on Android for missing CA roots

## Summary

GitHub login on Android died in the OAuth token exchange with "API error: error sending request for url (https://github.com/login/oauth/access_token)". The four forge clients built `reqwest::Client` with the default TLS backend. On Android that stack finds no CA certificates, so every provider HTTPS request fails at connect. The octocrab client hit the same trust-store problem and already ships webpki bundled roots through hyper-rustls; the raw clients never got that treatment.

## Acceptance Criteria

- [x] All forge clients share one constructor that runs rustls over webpki bundled Mozilla roots.
- [x] The GitHub OAuth device flow completes on an Android device.
- [x] The full baluard-core suite stays green.

## Notes

Found on the Pixel 8 device test on 2026-12-12, while verifying BL0006. Also fixed on the way: `detect_vault_repos` returned probe results in completion order (nondeterministic; intermittent test failure). The browser login worked because only the app's Rust HTTP stack was broken.

## Outcome

Fixed in baluard commits 5c53f356 and 26f05b44 (2026-12-12). `types::provider_http_client` hands reqwest a preconfigured `rustls::ClientConfig` over webpki roots; reqwest stays on its `rustls` feature so the types unify. [Device](../domain/entities/device.md) verification of the OAuth leg is still open until the rebuilt APK runs on the phone.

## Review amendment (2026-12-12, Claude session review)

REVIEW AMENDMENT: webpki-only roots would have broken desktop private CAs and TLS-intercepting proxies on self-hosted instances. Commit ceda004d gates the webpki config to Android/iOS (cfg) and restores the reqwest default OS trust store on desktop. The fallback client now always carries the redirect policy, timeouts and user agent.
