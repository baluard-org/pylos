---
title: "Tether pairing implementation gates"
type: investigation
status: active
severity: high
reproducible: always
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
ticket: []
asana: []
components:
  - baluard-tether
links:
  - "pylos://decisions/ADR0114-browser-tethered-to-mobile.md"
artifact: "repo://baluard/crates/baluard-tether/src/handshake.rs"
target_release: ""
description: "Runs the certified pairing note's implementation gates and records the remaining ones."
tags: [investigation, design]
---

# Tether pairing implementation gates

## Symptom

The [certified pairing note](pylos://investigations/archive/2026-12-09-pairing-handshake-design.md) fixes two gates before ceremony code may ship. Spike E exercised only the IK pattern, so the Limits section forbids production tether code until the harness re-runs with `Noise_XN_25519_ChaChaPoly_BLAKE2s`. The strict-CBOR QR parse and the screen-scan render test join that gate.

## Evidence

The gates landed as regression-locked tests in `repo://baluard/crates/baluard-tether/src/handshake.rs` and the sibling `qr.rs` and `params.rs`. Full crate suite: 29 passed, 0 failed, clippy clean. Commit `da3ecf6c` carries the code.

The XN harness proves, in order:

- The pattern parses through `snow::params::NoiseParams` (Spike E's snow-vendored-source gap, closed empirically).
- The full ceremony handshake completes with the QR-secret prologue and zero-length payloads. Message shapes lock at 32, 48, and 64 bytes.
- A wrong secret or a wrong rid fails the msg2 tag check. The prologue feeds the handshake hash, and the hash rides the AEAD associated data, so possession is proven before msg3.
- msg1 replay is indistinguishable from an honest retry. A fresh extension instance accepts the captured msg1, and the phone that owns the ephemeral completes the handshake. The cost lands on the extension attempt budget, never on the phone.
- Non-empty handshake payloads are detectable on the wire, so the ceremony can enforce the zero-length rule with the generic error.
- Tampered transport frames fail the AEAD verify.

The QR codec enforces the full step-2 strictness:

- Canonical encoding, definite lengths only.
- Tags and floats rejected.
- Minimal argument widths.
- Duplicate, unknown, and missing keys rejected.
- The 768-byte cap.
- wss-only URLs with host and port validation.
- The 128-char reject-don't-truncate rule.

The max-shaped payload carries three 128-char relays and a P-256 key. It fits the cap with room to spare.

## Root Cause

The gate existed because the certified design rests on properties no earlier spike demonstrated. Spike E proved IK only, and the QR payload had no implementation at all when the note certified.

## Resolution

The XN harness and QR codec gates are discharged by `da3ecf6c`. Two gates stay open and keep this investigation active:

- The screen-scan test: render the max-shaped payload as a QR on a real screen and scan it back. It joins the extension build.
- The end-to-end MITM-grind test: an attacker holding the QR secret and the extension key must fail to match the SAS. It joins the ceremony state machine.

One note recorded for the design record: the pairing note states a secretless initiator can complete a Noise transport with the extension. Under XN with the secret in the prologue this is conservative rather than exact. The secretless initiator fails the msg2 tag check (see the `wrong_secret_fails_the_msg2_tag` test), because it cannot hash the extension's prologue. The claim errs in the safe direction, and the note's threat analysis is unaffected.
