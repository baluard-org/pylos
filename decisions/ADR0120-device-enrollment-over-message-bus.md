---
title: "ADR 0120. Persistent Device Enrollment over the Side-Channel Message Bus"
type: decision
status: accepted
created: 2026-12-07
updated: 2026-12-07
owners:
  - Esteban
date: 2026-12-07
deciders:
  - Esteban
description: "Migrated from baluard/docs/adr/0120-device-enrollment-over-message-bus.md."
tags: [adr]
---

# ADR 0120. Persistent [Device](../domain/entities/device.md) Enrollment over the Side-Channel Message Bus

> Status: Accepted (2026-12-07; shipped in 0.16.0). Amends [ADR 0101](ADR0101-domain-appendix.md), [ADR 0107](ADR0107-side-channel-message-bus.md), and [ADR 0119](ADR0119-standalone-ephemeral-access-requests.md).

## Context

[ADR 0119](ADR0119-standalone-ephemeral-access-requests.md) introduced an optional, server-free unlock path for the browser extension on borrowed PCs. This works using `refs/notes/baluard-msgs`, an 8-character verification code, and master password confirmation on an already-enrolled Owner device.

When a user sets up a second persistent device. For example, Desktop A is enrolled and the user installs Mobile B or Desktop B. So [ADR 0003](ADR0003-key-hierarchy-device-bootstrapping.md) currently offers two paths: typing the 24-word BIP-39 recovery phrase on Device B, or manually transferring an `EnrollmentPayload` QR/text/file between devices. Typing 24 words on a phone is error-prone, and manual QR/file transfer requires physical proximity or extra steps.

This ADR adds `refs/notes/baluard-msgs` as a third transport for the existing `EnrollmentPayload` ceremony. So an Owner can enroll Device B using only the master password and an 8-character approval code on Device A. And Device B can later enroll Device C in the same way.

## Decision

1. **Scope and trust boundaries.**
   - **Owner-only, fail closed on team vaults:** Only an Owner device (`holds_root == true`) can approve enrollment. In v1, remote message-bus enrollment fails closed on `team`-shape vaults (non-owner Shared [Space](../domain/entities/space.md) members require collection-key wraps per [ADR 0085](ADR0085-sharing.md)).
   - **All `git2-rs` providers:** Unlike browser standalone mode (GitHub REST API only in v1). Desktop and mobile use `git2-rs` and can push `refs/notes/baluard-msgs` to GitHub, GitLab, Codeberg, and custom SSH/HTTP remotes.
   - **ADR 0003 & ADR 0081 preserved:** Master password alone still cannot enroll a device. Device B's private keys remain sealed locally in `meta/device-privkey.json` (and OS keystore / hardware chip per [ADR 0097](ADR0097-hardware-backed-keys.md)). And they are never committed to Git. Device A is already in the `main` roster and signs the enrollment commit with its existing Ed25519 key. So no recovery-kit self-enrollment proof (`ADR 0081`) is needed.
   - **Quorum note**. With `ceil(N/2)` rotation quorum, enrolling a second device (`N=2`) means either device can rotate and evict the other if compromised. The 24-word phrase remains the mandatory fallback when no enrolled device is available.

2. **Option B (direct `main` enrollment) over Option A (Root Key in msgbus).**
   - Device A writes `meta/devices.json` and `meta/keywrap/<B_id>.json` directly on `main` rather than sending `RootKey` inside a msgbus grant. Sending `RootKey` over `refs/notes/baluard-msgs` encrypted to a long-lived key on Device B's disk. This would leave a second persistent Root Key ciphertext in Git history. And it still would not register Device B in `meta/devices.json`.

3. **Hardened protocol (four required fixes over a naive Option B port).**
   - **KEK-keyed request tag and collision refusal:** Device B clones the repo. It verifies the master password against `meta/kdf-params.json` and `meta/kek-canary.enc`. It generates its persistent keypairs (X25519, Ed25519, and hybrid X25519MLKEM768) and `EnrollmentPayload`. The payload is bound to `vault_id`, `epoch`, `registry_version`, `timestamp`, and 32-byte `nonce`. And it generates a random 8-character Crockford base32 code (40 bits). To prevent offline grinding of the 40-bit code by repo readers, `kek_tag_key = HKDF-SHA256(KEK, info="baluard-enroll-req-v1")`, `code_key = Argon2id(code || kek_tag_key, salt=SHA256("baluard-enroll-code-v1" || vault_id || nonce))`, and `tag = HMAC-SHA256(code_key, "baluard-enroll-req-v1" || canonical_json(EnrollmentPayload) || at)`. The approver must **refuse** if more than one pending request matches the typed code. And it must never display untrusted device names or payload fields before tag verification succeeds.
   - **KEK-MAC approval artifact (`meta/enrollments/<B_id>.approval`)**. Because Device B has no trusted `main` anchor at initial clone time, a repo-write attacker could act. It could substitute `meta/keywrap/<B_id>.json` and `meta/rk-canary.enc` with an attacker Root Key while keeping `meta/kek-canary.enc` genuine. When Device A approves, it writes `meta/enrollments/<B_id>.approval` containing `HMAC-SHA256(HKDF(KEK, "baluard-enroll-approve-v1"), "baluard-enroll-approve-v1" || len(vault_id) || vault_id || epoch || B_id || sha256(keywrap_bytes) || sha256(rk_canary_bytes) || len(canonical_json(device_entry)) || canonical_json(device_entry))`. Device B verifies this MAC with its own `KEK` before unwrapping `RootKey`. Only Admin (Owner) devices may write `meta/enrollments/*.approval` under sync commit policy.
   - **Member binding (`enrolled_by`)**. Device A records its own `device_id` as `enrolled_by` in `meta/devices.json`. And it binds Device B to the Owner member record via `bind_to_owner` (matching phrase enrollment).
   - **Commit/push ordering, replay protection, and crash recovery:**
     1. Device A verifies the request tag, epoch, `registry_version`, clock window (±300s and `|payload.timestamp - at| <= 60`). And it verifies `meta/seen-nonces.json` (local per-device replay ledger, git-ignored; `enroll-seen.json` tracks the 300s local presentation window).
     2. Device A writes `meta/devices.json`, `meta/keywrap/<B_id>.json`, `meta/enrollments/<B_id>.approval`, and updates `meta/seen-nonces.json`.
     3. Device A creates a signed commit on `main`, pulls/merges, and pushes `main`. If the `main` push fails (or if tracked files were dirty), Device A rolls back the local enrollment state. Including git-ignored `meta/device-state.json` and `meta/seen-nonces.json`. It does this rather than leaving a local-only enrollment.
     4. Only after `main` push succeeds may Device A post `enroll.ack` on `refs/notes/baluard-msgs` (or `enroll.deny` on denial).
     5. Device B polls `main` and trusts only verified `main` + `meta/enrollments/<B_id>.approval` (the msgbus ack is a non-authoritative UX hint).

4. **ADR 0107 / ADR 0119 message bus amendment.**
   - Add `ENROLL_TOPIC = "enroll"` (`enroll.request`, `enroll.ack`, `enroll.deny`) with `ENROLL_PRUNE_SECS = 600` and `ENROLL_CLOCK_SKEW_SECS = 60`.
   - Unverified `enroll` messages ride `Board.sealed` alongside `access` messages so unauthenticated requests never enter `Board.msgs`.

5. **UX requirements.**
   - Approver UI must clearly distinguish persistent device enrollment ("this device will have full access until removed") from borrowed-PC standalone unlock.
   - Surface a clock-skew hint when a request fails the ±300s window, and keep the 24-word recovery phrase as the fallback.
