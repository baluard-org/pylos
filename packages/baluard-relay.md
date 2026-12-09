---
title: "baluard-relay"
type: package
status: active
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
package: "baluard-relay"
repo: "https://github.com/baluard-org/baluard"
ref: main
tier: app
rollout: production
depends_on: []
exposes:
  - kind: file
    id: repo://baluard/crates/baluard-relay/src/lib.rs
sources:
  - repo://baluard/crates/baluard-relay/src/lib.rs
description: "Vault-free tether rendezvous relay: opaque two-party WebSocket rooms."
tags: [rust, relay, websocket, tether]
---

# baluard-relay

## Role

Hosts the ADR 0114 tether rendezvous relay. Rooms are opaque two-party WebSocket channels keyed by a 128-bit rendezvous id in the path. The relay routes before any crypto, forwards binary frames verbatim, and never interprets content. It never touches a [Vault](pylos://domain/entities/vault.md). Its threat surface is bounded to denial of service by ADR 0114, and abuse accounting is counters only.

## Depends on

- None. Vault-free by construction: no baluard-core, no keys, no disk.

## Exposes (stable surface; safe to build on)

- `RelayConfig` (listen, room caps, idle, pairing window, TTL, trust_proxy) and `RelayConfig::new` defaults. With `trust_proxy` set, the per-IP key is the LAST `X-Forwarded-For` entry. That entry was appended by the nearest trusted proxy, so a client cannot spoof it.
- `serve(config, shutdown)` and `serve_on(listener, config, shutdown)` for callers that bind their own listener.
- `RelayStats` counters: rooms, frames, rejects, closes.
- `FRAME_CAP` (64 KiB) and the close-code policy constants.

## Does NOT expose (internal; may change without notice)

- Room table, per-IP accounting, party loops, teardown ordering.

## Wire contract

- Path `/p/<rid base64url no-pad>`; a rid that is not exactly 16 bytes answers 404 before upgrade.
- First connection creates the room; second joins; further connections close 1008.
- Binary frames forward verbatim, both directions. Text closes 1002. Over-cap input is rejected at the WebSocket decoder boundary, never buffered.
- Peer leave closes 1001; idle past 120 s closes 4001; room age past 24 h closes 4002. A creator-only room expires after the 120 s pairing window regardless of traffic, and frees its per-IP slot.
- Rooms carry a generation id. Teardown passes its own generation. A stale party or stale watchdog never removes a fresh room that reused the rid. An orphan party exits on its next frame.
- A reader that stops draining its socket has its room torn down (backpressure counter), never a frozen shared table.
- Protocol pings count as liveness inside a joined room; the tether keepalive is 25 s.
- serve_on flips a shutdown watch. Party loops and watchdogs exit promptly, so hosts (CLI, desktop) stop live sessions with the toggle.

## Consumers

- `baluard relay` exec shim in baluard-cli (self-hosting; the systemd unit and proxy examples live in baluard-docs sync/host-your-own-relay).
- The desktop app hosts the same crate through `relay_host_start`/`relay_host_stop`/`relay_host_status` Tauri commands.
