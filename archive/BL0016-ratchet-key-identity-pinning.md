---
title: "BL0016: Ratchet pins membership, not key identity"
type: ticket
kind: improvement
status: done
priority: low
created: 2026-12-12
updated: 2026-12-12
owners:
  - Esteban
components:
  - baluard-core
plan: ""
description: "A compromised device can swap its hybrid key in one commit; the ratchet never compares key identity."
tags: [ticket, baluard-core, post-quantum]
---

# BL0016: Ratchet pins membership, not key identity

## Summary

`ensure_device_not_downgraded` checks presence only (`hybrid_pub.is_none()`), not that the key is the same one that earned the ratchet entry. A strip-and-replace with a different key passes the guard today. Even without any strip, a compromised enrolled device can swap its key in one commit. Pin a key hash per device in `pq-ratchet.json` and refuse or flag mismatches. Design first: rotation is a legitimate flow (rotate-key), so the pin needs a sanctioned update path.

## Acceptance Criteria

- [x] Design note: pin format, rotation path, refusal or audit-log on mismatch.
- [x] Implementation follows the agreed design.

## Outcome

Implemented in commit 67e4e2d0 (2026-12-12), tighter than the design note above: key_pins (sha256 hex per device) live in pq-ratchet.json. First sighting pins silently, so pre-upgrade history cannot self-refuse; later mismatches refuse the pull and record to meta/refusals.log. Rotation needs no sanctioned path: no flow swaps a device hybrid key in place. Enroll refuses re-enroll; rotate-key rotates the root key. So a mismatch is always tampering. Team-shape vaults keep the ratchet inert. Test pq_ratchet_pins_device_key_identity covers pin, pass, swap-refuse, and original-key-still-pulls. Full suite green (1295 passed).

## Review amendment (2026-12-12, Claude session review)

HARDWARE-SEAL ROTATION: the original premise (no sanctioned in-place hybrid key swap) was wrong. Rotate_and_seal swaps both the hybrid and the signing key under the same device id. Commit a8251b57 redesigned the pin: device_key_pins (BTreeMap of struct {hybrid_sha256, signing_sha256}) records both halves. The both-halves change re-pins as the rotation shape (audited). Hybrid-only change refuses with VaultError::Corrupt. Pins evaluate at heads only; a refused pull persists no pins. Known limit: the rotation shape is forgeable by the signing-key holder (device compromise, out of scope).

See also: [Vault](../domain/entities/vault.md).
