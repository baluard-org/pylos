# Baluard Pylos Rules and Context

This Pylos ledger tracks architecture, domain entities, decisions, plans, quirks, conventions, and developer references for Baluard (`repo://baluard/...`).

## Public Repository Rule

- This ledger will be public. Never commit credentials, tokens, API keys, private keys, `.env` files, personal vault paths, or machine-local paths.
- Reference code exclusively with `repo://baluard/<path>` and ledger docs with `pylos://<path>`.

## Configuration

- Project alias: `baluard` -> `../baluard` (`ref: main`, `tier: core`).
- Enabled language extensions: `rust`, `typescript` (covers Rust workspace crates, SolidJS desktop UI, and MV3 browser extension).
- Decision filename prefix: `ADR` (`ADR0001-slug.md` .. `ADRNNNN-slug.md`, matching Baluard's ADR numbering).
- Excluded scratch/spike code: `investigations/spike-d-src/**`, `investigations/spike-e-src/**`.

## Zones

- `packages/`: 13 package maps covering all Rust crates (`baluard-core`, `baluard-proto`, `baluard-runtime`, `baluard-daemon`, `baluard-cli`, `baluard-nmh`, `baluard-mcp`, `baluard-uniffi`, `baluard-browser-wasm`, `baluard-portable-launcher`) plus `desktop`, `browser`, and `mobile`.
- `domain/entities/`: Core domain terms (`Vault`, `Cipher Entry`, `Space`, `Device`, `Vault Sync`, `Auto-Sync`, `P2P Sync`).
- `decisions/`: Accepted ADRs (`ADR0001`..`ADR0120`).
- `plans/` & `plans/archive/`: Active proposals and shipped design specs.
- `investigations/`: Research spikes (`spike-a`..`spike-e`) and EGM readiness reports.
- `quirks/`: Append-only traps (`git2` force checkout, WebKitGTK logical inset, Maestro/Android, GitLab token refresh).
- `conventions/`: Enforced and accepted engineering/UX rules (crypto zeroization, unlock verification, sync order, socket security, Clippy denies, no secrets, UI/UX).
- `references/`: Architecture overviews, ADR index, dev setup, release, and store runbooks.
- `tickets/`: Local work items (`BL0001-...`).

## Commands

Run from `pylos/`:

- `./bin/pylos brief`
- `./bin/pylos lint`
- `./bin/pylos doctor`
- `./bin/pylos check <repo-paths...>`
- `./bin/pylos context <repo-paths...>`
