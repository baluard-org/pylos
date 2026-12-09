---
title: "Pairing handshake design for the browser tether (ADR 0114 item 13)"
type: investigation
status: active
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
description: "Resolves the open pairing-handshake gate in ADR 0114 Appendix A item 13. Chooses Noise NX for the one-shot pairing ceremony with the QR secret bound as prologue, NK for sessions, and Ed25519 signatures for both device identities."
tags: [investigation, design]
---

# Pairing handshake design for the browser tether (ADR 0114 item 13)

**Status:** active. This note answers the open gate in [ADR 0114](pylos://decisions/ADR0114-browser-tethered-to-mobile.md) Appendix A item 13. The session pattern (Noise NK) presumes pinned statics. Pairing itself must establish them. Item 13 blocks build list item 4 (the extension build), so this gate closes before tether code lands. A third-party design review applies before implementation. It matches the 2026-11-20 review that fixed decision 3.

## Question

ADR 0114 item 3 fixes production sessions at Noise NK via `snow`. The extension holds no Noise static. Its only authentication is the mandatory Ed25519 signature on transport frame 1. NK requires the initiator to pre-know the responder's static key. The pairing ceremony must therefore deliver the phone static without trusting the hostile relay (Spike B's assumption). Item 13 names two candidates. Candidate (a) is Noise NX with the QR one-time secret bound as prologue. Candidate (b) is a throwaway extension Noise static generated inside the wasm module.

The ceremony must also satisfy the item 13 constraints themselves. One-time secret entropy is at least 128 bits. The secret has a 120 s TTL, single use, a 3-attempt limit, and a constant-time compare. The secret is never reused as key material. Relay squat and race behavior must be defined. The QR may carry several relay endpoints, and dialing walks them in order. Pinning covers the phone Ed25519 signing key, the phone X25519 Noise static, and the extension Ed25519 signing key. Re-pair after rotation is unambiguous.

## Decision

The pairing ceremony runs **Noise NX** (`Noise_NX_25519_ChaChaPoly_BLAKE2s`; `snow` supports the pattern per docs.rs `snow::params::HandshakePattern`). The extension is the initiator. The phone is the responder:

```
NX:
  -> e                       (msg1: extension ephemeral only)
  <- e, ee, s, es            (msg2: phone ephemeral; phone X25519 static s, encrypted)
```

The QR one-time secret binds the handshake as the **Noise prologue**, never as key material. Sessions after pairing run the existing NK pattern against the pinned statics.

Three roles, three keys:

- **Phone tether identity** (long-lived Ed25519 signing key): generated once per phone app install. Its public key rides inside the QR, so the extension knows it before any wire message.
- **Phone Noise static** (long-lived X25519): travels inside NX msg2. The approval frame signs it, binding it to the identity key.
- **Extension identity** (non-extractable WebCrypto Ed25519, Spike A): the extension's only credential. It signs transport frame 1 against the transcript hash. It is not a Noise key.

## Ceremony

1. The phone opens the pairing screen. It generates `pairing_id` (16 bytes) and `secret` (16 bytes, 128 bits, phone-side `crypto` RNG). It records a pairing entry with `created_at`, TTL 120 s, state `open`, and an attempt budget of 3. It registers `pairing_id` with each configured relay and listens on all of them.
2. The QR payload encodes a CBOR map, base64url. The map carries:

- `v`: 1 byte, protocol version.
- `pid` and `secret`: 16 bytes each. The secret is 128 bits.
- `relays`: 1 to n `wss://host[:port]/path` endpoint strings.
- `ident`: 32 bytes, the phone Ed25519 public key.
- `ts`: 8 bytes, phone epoch at QR creation.

The QR holds no secret beyond the pairing secret.
3. The extension scans the QR and dials the relay endpoints in listed order until one accepts. The WebSocket URL carries `pairing_id` as the routing path (`wss://<relay>/p/<pid>`). This lets the relay route before any crypto.
4. The extension builds the NX handshake state. `prologue = SHA-256("baluard-tether-pair-v1" || pid || secret)`. Both parties compute the same prologue. msg1 is the raw initiator ephemeral with a zero-length payload.
5. The phone answers only while the pairing entry is `open` and within TTL. msg2 carries the phone X25519 static (`s` token) plus a zero-length payload. The static is long-lived. msg2 keeps it inside AEAD. Only parties holding the prologue can read it (spec §7.8 identity level 1, gated further by the secret).
6. The handshake completes on both sides. `Split()` yields the transport ciphers with destination grade 5 (strong forward secrecy) from the first initiator transport frame onward.
7. The extension sends transport frame 1: `{ext_ident: Ed25519 public key, sig: Ed25519_sign(ext_ident_sk, "baluard-tether-frame1-v1" || handshake_hash || pid || ext_ident || timestamp)}`. This is the mandatory device signature from item 3. `handshake_hash` is `GetHandshakeHash()` after `Split()` (spec §11.2 channel binding). The phone verifies the signature against the key inside the frame. The phone applies the item 11 timestamp check (30 s skew) locally.
8. The phone shows the approval dialog: extension fingerprint (first 16 hex of SHA-256 of `ext_ident`) and the relay host. Approval is always required for a new extension identity key. A key already in the tether roster with no revocation marks auto-approves. On approval the phone sends frame 2: `{phone_static: X25519 public key (echo of msg2's s), sig: Ed25519_sign(phone_ident_sk, "baluard-tether-pair-ok-v1" || handshake_hash || pid || phone_static || phone_ext_grant)}`. The extension verifies the signature against `ident` from the QR. It checks that `phone_static` equals msg2's `s`, then pins both phone keys. Any mismatch fails the pairing with one generic error.
9. The phone marks the pairing entry `consumed`, deletes the record, and tears down the pairing socket. The established NX transport is NOT reused for bridge traffic. The extension reconnects, and the normal NK session flow starts against the pinned statics. Re-handshaking over the fresh NK channel exercises the production path immediately.
10. Failure handling: every failure lands in the same generic `pairing_failed` outcome on the extension (item 6's single error path). The phone increments the attempt budget on msg1 MAC failure, msg2 write failure, and each per-connection timeout (10 s). At zero budget, TTL expiry, or successful approval, the entry becomes terminal. The relay registration is then withdrawn. Detail text stays in the phone's local UI or log, never on the wire.

## Security properties

Verified against Noise spec revision 34, §7.7 and §7.8:

| Payload | Source | Destination |
| --- | --- | --- |
| NX msg1 (`-> e`) | 0, no authentication | 0, cleartext |
| NX msg2 (`<- e, ee, s, es`) | 2, KCI-resistant (responder static to initiator ephemeral) | 1, FS to ephemeral |
| Transport, both directions after frame 1 | extension: 0 at Noise layer (signature layer authenticates) | 5, strong FS |
| NK session (production pattern) | per ADR 0114 decision 3 | 5 |

Threat walkthrough:

- **Hostile relay without the QR secret:** cannot produce msg2 that the extension accepts (prologue MAC failure). Cannot forge either Ed25519 signature. Cannot learn the phone static. It can drop, delay, reorder, and duplicate. All outcomes are `pairing_failed` or timeouts under the attempt budget. Relay hostility is bounded to denial of service.
- **Relay or observer with the QR secret:** the QR was photographed inside the 120 s window. Such an attacker can complete NX and hijack the extension's leg. The phone never sees that connection. No approval is granted. No record is consumed. The extension pins nothing. Pinning requires the frame 2 signature from the phone identity key, which never leaves the phone. The hijack degrades into a failed pairing unless the attacker also holds the phone identity private key.
- **Squat and race:** only the phone listens for `pairing_id`. A relay alone cannot answer the ceremony (it holds no keys). Two extensions scanning one QR race on the single-use record. The first approval consumes it; the second sees a terminal record. One concurrent NX session per pairing entry is enforced. A second connection during an open handshake is rejected as an attempt.
- **Replay:** msg1 carries no ciphertext and no payload (destination 0). There is nothing to replay into a decryption oracle. Cross-pairing msg1 replay changes the prologue (different `pid`). It burns the target's attempt budget only, bounded by TTL plus budget. The item 11 timestamp protection lives in frame 1, inside the authenticated transport.
- **Secret as key material:** the secret enters only through the prologue. Spec §6: parties confirm identical prologues, and they never mix prologue data into encryption keys. All keys derive from DH outputs through the `ck` chain. `Split()` reads `ck`, not `h`. An attacker who later learns the secret still needs the ephemeral DH outputs, so forward secrecy holds. The constant-time compare rule applies to the phone's local secret handling. On the wire the secret is never compared; the MAC check does the work.
- **Key-compromise inventory:** phone identity key leak lets the attacker impersonate the phone at re-pair time and forge frame 2. Pinned sessions still need the NK static. Phone Noise static leak alone does not break pairing. The static signature is identity-keyed. Sessions keep NK's properties per the 2026-11-20 review. Extension key leak lets the attacker impersonate the extension (threat T17 posture), not the phone.

## Why NX and not the alternatives

- **Candidate (b), throwaway extension Noise static (IK shape):** rejected. It adds an X25519 static to the browser. It adds a custody rule (generate in wasm, never persist, justify the exception) and another item 15 wasm review surface. The resulting channel authenticates the extension through the same frame 1 signature regardless, so the extra static buys nothing. NX keeps exactly one browser credential: the non-extractable Ed25519 identity.
- **Noise NK for pairing with the phone static inside the QR:** rejected. The QR becomes the pre-knowledge, so no ceremony is needed. But it couples the QR to a rotatable static and enlarges the QR. It also reintroduces NK's 0-RTT encrypted msg1 (destination 2, replayable). The review removed that surface from the session path. NX msg1 is a bare ephemeral with a zero-length payload.
- **QR secret as Noise PSK (NXpsk2 or similar):** rejected and prohibited by item 13 itself. A PSK modifier mixes the secret into keys via `MixKeyAndHash`. That is exactly the reuse-as-key-material the rule forbids.
- **Plain NN plus application-layer static delivery:** rejected. NX is stock Noise with audit standing (snow, ProVerif-verified family). It gets the static inside the AEAD handshake instead of a hand-rolled channel.

## Limits

- The signature layer (frame 1 and frame 2 payloads) sits above the Noise analysis. No formal tool covers the combined construction. The spec grades cover the Noise part. The signatures inherit Ed25519's standard assumptions.
- The phone X25519 static stays long-lived across pairings. Rotation without identity-key rotation is a re-pair event (step 8's signature rebinds it), not a silent one.
- Battery, Doze, and relay round-trip performance for the pairing window inherit Spike C's open dogfood items. This note adds no measurements.
- Snow's NX path is implemented but was exercised by Spike E only via IK. The implementation gate re-runs the Spike E harness with `Noise_NX_25519_ChaChaPoly_BLAKE2s` before any production code.
