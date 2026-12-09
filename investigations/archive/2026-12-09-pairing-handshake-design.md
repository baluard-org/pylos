---
title: "Pairing handshake design for the browser tether (ADR 0114 item 13)"
type: investigation
status: resolved
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
description: "Resolves the open pairing-handshake gate in ADR 0114 Appendix A item 13. Chooses Noise XN for the pairing ceremony (extension displays the QR, phone scans and initiates), QR secret as prologue, 40-bit SAS on both screens, and Ed25519 signatures for both device identities."
tags: [investigation, design]
---

# Pairing handshake design for the browser tether (ADR 0114 item 13)

**Status:** active. This note answers the open gate in [ADR 0114](pylos://decisions/ADR0114-browser-tethered-to-mobile.md) Appendix A item 13. The session pattern (Noise NK) presumes pinned statics. Pairing itself must establish them. Item 13 blocks build list item 4 (the extension build), so this gate closes before tether code lands. A third-party design review applies before implementation. It matches the 2026-11-20 review that fixed decision 3.

**Revision 3 (2026-12-09):** revision 1 inverted the QR direction and over-claimed prologue secrecy; the review returned CHANGE-FIRST with three blockers. Revision 2 folded the direction flip to XN but left the normative sections internally inconsistent. Revision 3 applies every fold to the numbered steps and the Decision section, and adds the zero-length payload rule that closes the payload-grind vector. The review record at the end lists all passes.

## Question

ADR 0114 decision 3 fixes production sessions at Noise NK via `snow`. The extension holds no Noise static. Its only authentication is the mandatory Ed25519 signature on transport frame 1. NK requires the initiator to pre-know the responder's static key. The pairing ceremony must therefore deliver the phone static without trusting the hostile relay (Spike B's assumption).

ADR 0114 decision 4 fixes the ceremony direction: the extension displays the QR, and the phone scans it. The phone has the camera; an extension scanner needs camera-permission plumbing the browser cannot grant an MV3 worker. The QR carries relay endpoints, a rendezvous id, a one-time secret, and the extension identity key. Decision 4 also fixes one phone Noise static per pairing, and rejects PAKE for v1.

The ceremony must satisfy the item 13 constraints themselves. One-time secret entropy is at least 128 bits. The secret has a 120 s TTL, single use, and a bounded attempt budget. The secret is never reused as key material. Relay squat and race behavior must be defined. Pinning covers the phone Ed25519 signing key, the phone X25519 Noise static, and the extension Ed25519 signing key. Re-pair after rotation is unambiguous.

## Decision

The pairing ceremony runs **Noise XN** (`Noise_XN_25519_ChaChaPoly_BLAKE2s`; `snow` implements the pattern). The phone scans the QR, dials the relay, and is the **initiator**. The extension is the **responder**:

```
XN:
  -> e                       (msg1: phone ephemeral only)
  <- e, ee                   (msg2: extension ephemeral; first keyed payload)
  -> s, se                   (msg3: phone Noise static, encrypted to the extension)
```

All three handshake payloads are exactly zero-length. A non-empty handshake payload is rejected with the generic error. This removes cheap grind inputs: every SAS-grind candidate then costs one X25519 key generation, not one AEAD call.

The QR one-time secret binds the handshake as the **Noise prologue**, never as key material. Sessions after pairing run the existing NK pattern (initiator = extension, responder = phone) against the pinned statics.

Three roles, three keys:

- **Phone tether identity** (long-lived Ed25519 signing key): the phone's device credential. It signs the phone's transport frame 1.
- **Phone Noise static** (X25519, one per pairing per decision 4): generated fresh for each pairing ceremony. msg3 carries it, encrypted under the `ee`-derived key. The `se` output mixes in afterwards. It keys the msg3 payload tag and everything after. The extension pins it and reuses it for NK sessions until re-pair.
- **Extension identity** (non-extractable WebCrypto Ed25519, Spike A; P-256 ECDSA fallback per decision 5): the extension's only credential. The QR carries the full public key, so the phone holds it before any wire message. The extension proves key possession through its signed ack frame.

## Ceremony

1. The extension generates `rid` (16 bytes) and `secret` (16 bytes, 128 bits, WebCrypto RNG). It shows the QR and starts listening. The QR payload is a raw CBOR map (QR byte mode, no base64 wrapper). It carries `v` (1 byte, protocol version) and `suite` (the suite id). It carries `relays` (1 to 3 `wss://` endpoints, each capped at 128 chars). It carries `rid` and `secret` (16 bytes each). It carries `ext_alg` (1 byte, 0x01 Ed25519, 0x02 P-256) and `ext_key` (the full encoded identity public key). Ed25519 keys are 32-byte RFC 8032 values; P-256 keys are 65-byte uncompressed SEC1 values. The total payload is capped at 768 bytes. Render it as raw CBOR byte mode at ECC level M. The scan-from-screen test is an implementation gate. The QR carries no timestamp and no secret beyond the pairing secret.
2. The phone scans the QR and validates it with strict CBOR parsing. Parsing uses definite lengths, no tags, no duplicate keys, and rejects rather than truncates. Relay URLs must be `wss` with a host, no userinfo, and a valid port. A URL over 128 chars is a rejection, never a truncation. It shows a start prompt naming the relay host, then dials the relay endpoints in listed order. Each dial waits for the full handshake, not merely a TCP accept. The URL path carries `rid` base64url-encoded (`wss://<relay>/p/<rid>`), so the relay routes before any crypto.
3. Both parties build the XN handshake state. `prologue = "baluard-tether/v1" || suite || "pair" || rid || secret` (raw concatenation; Noise hashes the prologue itself). `suite` comes from the QR. msg1 is the raw initiator ephemeral with a zero-length payload.
4. msg2 carries a zero-length payload. The extension generates its msg2 ephemeral fresh after msg1 arrives, never pre-generated and never reused across attempts. The phone decrypts under the `ee`-derived key and checks the AEAD tag. The tag proves that the responder computed the same `ee` and hashed the same prologue. That is possession of the QR secret. Any secret-holder passes the tag; the identity binding comes from the QR key plus the signed ack at step 9. A tag failure burns one attempt.
5. The extension is authoritative for the TTL (it created the QR; the phone has no baseline). The phone MUST NOT send msg3 before the msg2 tag check passes. This ordering is normative. msg3 carries a fresh per-pairing X25519 static (`s` token) with a zero-length payload. The `s` token is encrypted under the `ee`-derived key; the `se` output mixes in afterwards. A party that knows `ee` and the secret can read the static. A party without the secret never gets this far, because the phone refuses msg3 after a failed tag check. The learned static is per-pairing and dies at re-pair.
6. The handshake completes. `Split()` yields the transport ciphers.
7. The phone sends transport frame 1 (counter 0). The frame is `alg` (1 byte) || `phone_ident` || `timestamp` (8 bytes) || signature. `sig_input = len_prefixed("baluard-tether/v1/pair") || role 0x02 || purpose 0x01 || suite || handshake_hash || rid || ext_key || phone_ident || timestamp`. Role bytes follow ADR item 3: 0x01 is the extension, 0x02 is the phone. The context string, suite id, and length prefixes reuse the item 3 format.
8. The extension verifies the frame 1 signature against `phone_ident` and checks the timestamp skew (30 s, item 11). It then shows its confirmation screen with the SAS plus the phone identity fingerprint. The phone shows its approval screen. It shows the extension identity key (already known from the QR), the same SAS, and the relay host. Both screens require explicit user confirmation. The SAS is 12 decimal digits (40 bits). HKDF-SHA256 derives it from that label. The first 8 bytes reduce mod 10^12, and the display groups two runs of 6 digits. A relay that holds the secret can grind a matching SAS only by trying about 10^12 key candidates per ceremony. Each candidate costs one X25519 key generation plus the `se` DH. Limits quantifies the residual. The 120 s TTL is a hard stop covering the whole dialog phase; no timer extension exists.
9. The phone sends its approval frame on its own confirmation. Its signature input is `len_prefixed("baluard-tether/v1/pair") || role 0x02 || purpose 0x02 || suite || ext_alg || handshake_hash || rid || ext_key || phone_ident || pairing_id || session_rid`. The approval frame carries `pairing_id` (16 bytes, phone-minted UUID, the runtime registry key) and `session_rid` (16 bytes, phone-minted). The NK session prologue parameters therefore arrive authenticated. The extension verifies the approval signature. Only after its own SAS confirmation does it send the ack. Its signature input is `len_prefixed("baluard-tether/v1/pair") || role 0x01 || purpose 0x03 || suite || ext_alg || handshake_hash || rid || ext_key || phone_ident || pairing_id || session_rid`. The suite must be the QR `suite`, and the signature algorithm must be the QR `ext_alg`. A mismatch is a rejection. The extension marks its pins (phone identity key, phone Noise static) `tentative`. They become final after the first NK session succeeds, and they expire after 10 minutes. The UI shows pairing incomplete in the meantime. The extension deletes a tentative pin that never sees a successful NK session. The phone commits its pin of the extension identity key after receiving the ack. A missing ack at TTL is `pairing_failed` on the phone. The extension cannot detect the drop. It expires its tentative pin instead.
10. Both sides then delete the ceremony state and tear down the pairing transport. The extension reconnects, and the normal NK session flow starts against the pinned statics. Session prologues follow ADR item 3: `"baluard-tether/v1" || suite_id || pairing_id || rendezvous_id`. The `pairing_id` and session `rendezvous_id` are the values from the approval frame. The runtime `PairingId` is that 16-byte UUID in canonical string form. It keys the caps and registry surfaces (decision 5a). The ceremony `rid` is consumed and never reused.
11. Failure handling: every failure lands in one generic `pairing_failed` outcome with one uniform close code. These are item 6's single error path and item 10's close rule. The budgets are per side. The phone counts msg2 tag failures and msg2/msg3 timeouts (10 s per expected message). The extension counts msg3 tag failures, exact-length violations, and frame 1 verification failures. A hostile relay can spend the budget with junk connections; that is accepted relay-hostility DoS, bounded by TTL. At zero budget, TTL expiry, or completion, the record is terminal and the relay registration is withdrawn. Detail text stays in the phone's local UI or log, never on the wire.

## Security properties

Payload grades from Noise spec revision 34 §7.7 (XN row); identity hiding §7.8 (XN: initiator static level 2, responder has none):

| Payload | Source | Destination |
| --- | --- | --- |
| XN msg1 (`-> e`) | 0, no authentication | 0, cleartext |
| XN msg2 (`<- e, ee`) | 0, no authentication | 1, FS to ephemeral |
| XN msg3 (`-> s, se`) | 2, KCI-resistant | 1, FS to ephemeral |
| Phone to extension transport | 2 (phone static via `se`) | 1 (recipient has no Noise static; the signature layer authenticates) |
| Extension to phone transport | 0 at Noise layer | 5, strong FS after msg3 |
| NK session (production pattern) | per ADR 0114 decision 3 | 5 |

The phone's transport destination is 1, not 5: the extension has no Noise static, so the phone can never authenticate it at the Noise layer. The signature layer carries all authentication. Frame 1 does disclose the phone identity public key to any party holding the secret and the extension key. That is a privacy leak, not an authentication break. The 2026-11-20 NK review conclusions are unaffected.

Threat walkthrough:

- **Hostile relay without the QR secret:** a passive observer cannot compute the msg2 tag key (it needs `ee`). An active fake initiator CAN complete a Noise transport with the extension without the secret, because msg1 is unauthenticated. Its h lacks the secret, so it cannot compute the true SAS. It holds no phone identity key for frame 1. The QR publishes the extension key by design, so nothing leaks there. The extension pins nothing without the user's SAS confirmation. It can drop, delay, reorder, duplicate, and burn the attempt budget. Relay hostility is bounded to denial of service.
- **Relay or observer with the QR secret:** the QR was photographed inside the 120 s window. Such an attacker can complete the Noise handshake with the extension and reach the SAS screen. Its frame 1 signature fails unless it holds the phone identity key. If it supplies its own key, the extension shows that key's fingerprint and the SAS for user confirmation. The real phone is not part of that ceremony, so no matching SAS appears anywhere. Grinding a matching SAS costs about 10^12 candidates per ceremony with the 40-bit SAS and zero-length payloads. The attempt budget and TTL bound retries. Both confirmations gate both pins, and the phone's approval frame cannot be forged. Residual risk: a user confirming a SAS on the extension screen while no phone prompt exists. The screen copy says to compare against the phone display. A fake-extension ceremony teaches the attacker the per-pairing static. That static dies at re-pair and unlocks nothing without the SAS-confirmed pin.
- **Squat and race:** the extension accepts exactly one handshake per `rid`, first wins. A second connection is rejected as an attempt. The phone races nothing: it scans, then dials immediately. A relay alone cannot answer the ceremony (it holds no identity key and cannot pass the SAS gate).
- **Replay:** msg1 is a bare ephemeral with a zero-length payload; no ciphertext exists to replay. Cross-ceremony reuse of a captured msg1 or msg2 changes `rid` or the prologue. The tag checks then fail, burning only the budget. Frame and timestamp replay protection follow ADR items 10 and 11 inside the transport.
- **Secret as key material:** the secret enters only through the prologue. Spec §6: parties confirm identical prologues, and they never mix prologue data into encryption keys. All keys derive from DH outputs through the `ck` chain; `Split()` reads `ck`, not `h`. The cost is stated openly: the prologue does not hide msg3 from a secret-holding fake responder that knows `ee`. The design closes that hole without the secret. The per-pairing static dies with the pairing. The SAS gate demands a human. The frame 1 signature demands the phone identity key. No secret comparison ever happens on the wire; AEAD tag and signature verification do the work. The 128-bit floor is load-bearing: an attacker holding `ee` gets an offline guess oracle against the msg2 tag. Lowering the secret requires a PAKE and is out of scope. A typed code for a future LAN phase is one such case.
- **Key-compromise inventory:** phone identity key leak lets the attacker impersonate the phone at re-pair time and forge approval frames. Pinned sessions still need the NK static per the 2026-11-20 review. A leaked per-pairing phone Noise static affects only that pairing and dies at re-pair. Extension key leak lets the attacker impersonate the extension (threat T17 posture), not the phone.

## Pinning and re-pair

- Pins are keyed by identity public key. A re-pair replaces the old entry and revokes it; replacement requires the full ceremony (new QR, SAS, both confirmations). No silent replacement exists.
- Phone Noise static rotation: re-pair. The fresh static rides msg3 of the new ceremony; the extension replaces its pin.
- Extension reinstall (new identity key): the phone sees an unknown key and runs the full dialog. Approval revokes the old extension entry.
- Phone reinstall (new identity key): the extension has no anchor for it. The ceremony starts from a fresh QR, which the user scans from the new phone. The old pairing entry is revoked on the new pairing's commit.
- Revocation of a replaced entry is always explicit. The approval dialog lists existing entries, and the user selects which to revoke. No heuristic revokes anything.
- Commit ordering (step 9) puts the dangerous pin last. The extension's phone pin stays `tentative` until the first NK session succeeds. The phone pins only after the ack. A dropped ack leaves the extension with only a tentative pin and the phone with none. That is the benign direction. Both sides report `pairing_failed` at TTL.

## Why XN and not the alternatives

- **Noise NX with the phone as responder (first draft):** dropped after review. It inverted ADR decision 4's direction. NX's msg2 would also carry the phone static under a key an active initiator without the secret can still decrypt. The prologue gates authentication, not decryption.
- **Candidate (b), throwaway extension Noise static (IK shape):** rejected. It adds an X25519 static to the browser. It adds a custody rule (generate in wasm, never persist, justify the exception) and another item 15 wasm review surface. The channel authenticates the extension through the same signature layer regardless, so the extra static buys nothing. XN keeps exactly one browser credential: the non-extractable Ed25519 identity.
- **QR secret as Noise PSK:** rejected and prohibited by item 13 itself. A PSK modifier mixes the secret into keys via `MixKeyAndHash`. That is exactly the reuse-as-key-material the rule forbids.
- **PAKE instead of the QR secret:** rejected for v1 by decision 4. The QR secret is single-use with a short TTL, and the SAS confirmations are the human check.

## Limits

- The signature layer sits above the Noise analysis. No formal tool covers the combined construction. The spec grades cover the Noise part; the signatures inherit Ed25519's standard assumptions.
- The SAS grind residual per ceremony is roughly (candidates per second × 10 s) / 2^40. That is about 10^-4 on a single GPU and about 1 percent on a 100-GPU farm. Budget and TTL bound retries. If that residual ever becomes unacceptable, commit-before-reveal removes it. That construction puts `H(s_pub)` in the msg1 payload and checks it at msg3. It relaxes the zero-length msg1 rule for exactly that hash.
- A user who confirms the SAS without checking the phone screen can pin an attacker's key. The screen copy must make the comparison explicit.
- An attacker who hands the user a QR makes the phone dial the attacker's extension. No genuine second screen exists for the SAS compare. The camera opens only from the in-app pairing flow. The approval copy says the SAS must match a screen the user controls.
- The QR now exposes a stable browser identity key. A retained screenshot leaks it after the secret has expired. This is a privacy concern only; the key is not a bearer credential without the corresponding private key.
- Battery, Doze, and relay round-trip performance for the pairing window inherit Spike C's open dogfood items. This note adds no measurements.
- `snow` implements XN, but Spike E exercised only IK. The implementation gate re-runs the Spike E harness with `Noise_XN_25519_ChaChaPoly_BLAKE2s` before any production code. The screen-scan test for the QR joins that gate.
- The ceremony shares no types with the desktop bridge pairing (`crates/baluard-core/src/bridge/pairing.rs`). The tether uses distinct `TetherPairingSecret` and ceremony id types. The type system then enforces "never persisted, never a bearer".
- The extension runs the ceremony in a dedicated tab, never the popup. A popup dies on focus loss and kills the ceremony.
- The secret lives in the JS heap and cannot be zeroized. The TTL is its only bound.

## Root Cause

The gate existed because NK sessions presume pinned statics, and no ceremony had established them. The first draft also trusted the prologue for secrecy and inverted the QR direction from ADR decision 4. Both errors survived until a fresh-context adversarial review attacked the wire, not the intent.

## Resolution

Revision 3 is certified. The pattern: Noise XN with the extension-displayed QR and the phone as initiator. The QR secret stays prologue only. Handshake payloads are zero-length. A 40-bit SAS gets two-sided confirmation. The phone static is per-pairing. Extension pins stay tentative. Session parameters arrive authenticated. The third-party review verdict is CERTIFIED by design, with its SHOULD and NIT findings folded. Item 13's gate is discharged in ADR 0114. The implementation gates live in the Limits section.

## Review record

Third-party design review, 2026-12-09 (fresh-context adversarial review of revision 1): verdict CHANGE-FIRST, three blockers. F1: QR direction contradicted ADR decision 4; folded, direction flipped, pattern changed to XN. F2: a relay holding the QR secret could get its own key pinned by the phone. Folded: SAS on both screens, two-sided confirmation, and commit ordering. F3: the prologue does not hide the phone static from an active initiator; folded, per-pairing static, honest cost statement, msg2-tag proof of possession. SHOULD findings F4 to F10 and the NITs are folded in revisions 2 and 3.

Second pass, 2026-12-09 (same reviewer session, revision 2): verdict CHANGE-FIRST, one blocker. The 6-digit SAS was grindable by a relay holding the QR secret (about 10^6 candidates across two legs). Folded in revision 3. The SAS is now 12 decimal digits (40 bits). The extension public key moved into the QR with an empty msg2 payload. The msg3 wording now states the `ee`-keyed encryption with the tag gate as the normative ordering. The pin exchange gained the tentative state and the authenticated session-parameter carry. Role bytes now follow ADR item 3. The QR gained `suite` with reduced relay caps.

Third pass, 2026-12-09 (same reviewer session): the reviewer found revision 2's normative sections internally inconsistent with its folded threat sections, and flagged the payload-grind vector. Revision 3 exists to fix exactly that. Every fold now sits in the numbered steps and the Decision section. All three handshake payloads are zero-length, so the SAS grind costs one X25519 per candidate. The implementation gates now include the strict-CBOR QR parse, the screen-scan test, and the end-to-end MITM-grind test. In that test, an attacker holding the secret and the extension key must fail to match the SAS.
