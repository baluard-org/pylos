---
title: "Baluard: Software Architecture"
type: reference
status: active
created: 2026-11-01
updated: 2026-12-07
owners:
  - Esteban
description: "Migrated from baluard/docs/dev/software-architecture.md."
tags: [reference, dev]
---

# Baluard: Software Architecture

> Monorepo software architecture for the Rust Core [Space](../domain/entities/space.md) Manager.
> Covers: monorepo structure, Single-String Protobuf Gateway, Unix [Domain](../domain/AGENTS.md) Sockets IPC, Tauri v2 tray integration, UniFFI mobile bindings (baluard-uniffi), and Kotlin Multiplatform mobile sync.

---

## 1. Monorepo Structure

```text
baluard/
├── proto/                      # Shared Protobuf Schemas (vault.proto, auth.proto)
│                               # Compiled into Rust via prost-build in daemon + CLI; schemas also shipped as the baluard-proto crate
├── crates/                     # Rust Workspace
│   ├── baluard-core/             # Core Engine: crypto, keys, vault, padding, git sync, providers, bridge
│   │   └── src/
│   │       ├── crypto/         # AES-256-GCM (aead), KDF Argon2id (kdf), HKDF (hkdf_derive), HPKE wrap (hpke_wrap), Ed25519 (signature), ML-DSA (pq_sig), X.509/cert (cert), PQ SSH hybrid (ssh_hybrid), standalone access (standalone_access), device enrollment (device_enroll), TOTP (RFC 6238), + webauthn/ subdir
│   │       ├── keys/           # Key hierarchy (hierarchy), epochs (epoch), rotation (rotation), nonces (nonce)
│   │       ├── vault/          # Padding engine (5KB/30KB/100KB/250KB/2MB tiers), envelope, manifest, CRUD, canary, attachment, avatar, slug, registry, keywrap, index, device_privkey, pq_ratchet, min_version, recovery_kit, access_requests; sharing lives here too (members, groups, collections, approvals, policies, space_meta, family, contacts, reveals, packages, templates, outbox)
│   │       ├── sync/           # git2-rs sync engine, conflict 3-way merge, state machine, known_hosts, credentials, operations, commit, gossip (signed head announcements), policy (per-role path table), timeline, revocation, msgbus (refs/notes/baluard-msgs), attachments, folder, p2p, tls
│   │       ├── hwkey/          # Hardware-backed key seals: FIDO2/CTAP (fido, ctap/), Windows PCP (pcp), Apple Secure Enclave (secure_enclave), TPM 2.0 (tpm), attestation (attest)
│   │       ├── generator/      # Password and EFF passphrase generation
│   │       ├── import/         # 10 import parsers (baluard-encrypted .bldbak first, baluard.vault v1, then bw_json, bw_csv, chrome_csv, firefox_csv, lastpass_csv, 1password_1pux, 1password_csv, keepass_xml) + export (baluard JSON, CSV) + golden vector
│   │       ├── providers/      # Git provider abstraction: github, gitlab, codeberg, bitbucket adapters + token store + shared types
│   │       ├── bridge/         # Browser extension bridge: pairing file format + atomic writes (pairing), bridge token mint/verify (token)
│   │       ├── biometric.rs    # OS-keychain-backed master password escrow (per-vault scoped, deterministic vault_id from KDF salt)
│   │       ├── device_manager.rs # Device registry, rotation, activity, enrollment, recovery-phrase enrollment
│   │       ├── devices.rs      # Lower-level device entry types
│   │       ├── extract.rs      # Secret extraction helpers
│   │       ├── health.rs       # Password health report
│   │       ├── integrity.rs    # Canary checks + rollback manifest
│   │       ├── legacy.rs       # Legacy Contact (trusted-contact recovery)
│   │       ├── nmh_register.rs # Native messaging host manifest registration
│   │       ├── orgs.rs         # Unused legacy HPKE envelope helper (sharing lives in vault/{members,groups,collections,approvals,policies,space_meta,family,contacts,reveals,packages,templates,outbox})
│   │       ├── recovery.rs     # BIP-39 recovery
│   │       ├── recovery_sheet.rs # Printable recovery sheet generation
│   │       ├── secret_file.rs  # File-backed secret helpers
│   │       ├── sysdeps.rs      # Distro/OS runtime dependency checks
│   │       ├── paths.rs        # Platform-correct base dirs (data, socket, logs, token)
│   │       ├── resources/      # global_equivalent_domains.json (Bitwarden domain equivalence groups)
│   │       ├── types.rs        # CipherKind, CipherInput, CipherMeta, all cipher data structs
│   │       ├── wire.rs         # Wire format types
│   │       └── error.rs        # BaluardError enum
│   ├── baluard-cli/              # CLI Client (clap): daemon-first with --direct fallback
│   │   └── src/
│   │       ├── main.rs         # Command dispatch
│   │       ├── client.rs       # Protobuf socket client, session tokens
│   │       └── commands/       # Dual-mode handlers (daemon + --direct) in commands/mod.rs
│   ├── baluard-runtime/          # Shared in-process vault runtime (daemon, NMH, mobile)
│   │   └── src/
│   │       ├── host/           # VaultHost multi-vault (mod.rs: RwLock<VaultHostInner> with HashMap + active pointer; ceremonies.rs: unlock and recovery paths)
│   │       ├── state.rs        # VaultState (per-vault handle, session token, cover timer, auto-lock, autosync handle)
│   │       ├── sync.rs         # Runtime sync orchestration surface
│   │       ├── domains/        # Runtime domain handlers (auth, ciphers, sharing, sync, etc.)
│   │       ├── autosync.rs     # Auto-sync coordinator (debounced push, periodic pull, offline retry)
│   │       ├── pin.rs          # Session PIN escrow (in-memory KEK, 5-strike nuke)
│   │       ├── bridge.rs       # Bridge-token registry + mobile pairing ceremony
│   │       ├── rate_limit.rs   # Per-vault attempt rate limiting: unlock, recovery, biometric, PIN, and other guessable routes
│   │       ├── providers.rs    # Token refresh serialization, device flow, PAT connect, pre-unlock enrollment, setup_sync_remote
│   │       ├── founding.rs     # Cross-vault item copy (vaults.copy_items founding primitive)
│   │       ├── agents.rs       # Agent credential request grants (baluard run / MCP)
│   │       ├── bridge_policy.rs# Local bridge policy + extension pairing state
│   │       ├── diagnostics.rs  # Runtime diagnostics and passkey health
│   │       ├── icon_backfill.rs# Favicon backfill worker
│   │       ├── legacy.rs       # Legacy Contact runtime handlers
│   │       ├── p2p.rs          # Optional iroh P2P sync transport (ADR 0113)
│   │       └── crypto.rs       # constant_time_eq + crypto helpers for session tokens
│   ├── baluard-daemon/           # Background IPC Daemon (thin shell over baluard-runtime)
│   │   └── src/
│   │       ├── main.rs         # tokio Unix socket listener, auto-lock walker, SIGINT/SIGTERM, 0600 perms
│   │       ├── handler.rs      # Protobuf routing across the vault/vaults/collections/members/contacts/space/sync/bridge/provider/passkey/agents/enroll/standalone families, token-gated, SO_PEERCRED, bridge allowlist
│   │       ├── socket_path.rs  # Platform socket path resolution
│   │       └── lib.rs          # Test surface
│   ├── baluard-nmh/              # Native Messaging Host (browser extension bridge): stdio-JSON <-> varint-protobuf
│   ├── baluard-uniffi/           # UniFFI bindings consumed by Kotlin Multiplatform mobile app
│   ├── baluard-proto/            # Protobuf schema crate shared by daemon, CLI, NMH, and UniFFI
│   ├── baluard-mcp/              # MCP agent server (loopback HTTP + stdio, per-read approval; ADR 0116)
│   ├── baluard-portable-launcher/ # Windows portable launcher binary
│   └── baluard-browser-wasm/   # Minimal WASM crypto core for browser extension standalone Git mode (ADR 0118/0119)
├── desktop/                    # Tauri v2 Desktop App (SolidJS/Tailwind, full CRUD, 9 cipher types)
│   ├── src-tauri/              # Rust backend: daemon sidecar + baluard-nmh sidecar + tray + proto codegen
│   ├── src/                    # SolidJS webview: login, vault, cipher CRUD, settings
│   │   ├── components/         # 78 components (VaultView, CipherDetail, CreateVaultScreen, RecoveryScreen, PeopleTab, GroupsTab, CollectionsTab, ContactsTab, BridgeTab, BridgeUnlockBanner, ConflictResolutionPanel, DeviceFleetPanel, StandaloneApprovalsCard, VaultSwitcher, AutoSyncIndicator, SyncTab, SettingsModal, ...)
│   │   ├── context/            # AgentApprovalContext, AuthContext, AutoSyncContext, ConflictResolutionContext, UpdateContext, VaultContext, VaultSwitcherContext, themeSignal, toastSignal
│   │   ├── lib/                # daemon.js, payload.js, cipherSchema.js, filters.js, utils.js, helpers.js, biometry.js, clipboard.js, vaultPrefetch.js, vaultTimeout.js, slug.js, cloneFlow.js, providerConnect.js, disableAutofill.js, eff-words.js, wordlist-{en,es}.js
│   │   ├── __tests__/          # vitest tests (payload, utils, filters, cipherSchema, cloneFlow, conflictResolution, ConflictResolutionPanel, conflictSwitchClear)
│   │   └── i18n/locales/       # en.json, es.json, fr.json, pt.json (all user-facing strings)
│   └── package.json            # SolidJS, Tailwind v4, Tauri API v2
├── browser/                    # MV3 Browser Extensions (Chromium + Firefox, shared codebase)
│   ├── shared/                 # 95% of code: SolidJS popup, service worker, content script, nmh wrapper, autofill, pair
│   ├── chrome/                 # Chrome MV3 wrapper (manifest.extra.json)
│   └── firefox/                # Firefox MV3 wrapper (manifest.extra.json)
├── mobile/                     # Kotlin Multiplatform Mobile App (Compose UI + UniFFI integration)
│   ├── shared/                 # Common Compose UI, ViewModels, repository, and platform implementations
│   └── androidApp/             # Android host application (single-Activity, BaluardAutofillService, BaluardAccessibilityService, BaluardA11yTileService, AutofillActivity, adaptive icons, R8 rules)
├── services/entitlements/      # Unused Cloud Run Play subscription verifier (retired from mobile Play builds)
└── docs/                       # Security analysis, brand assets, screenshots, and the docs index (ADRs live in the pylos ledger)
```

---

## 2. Single-String Protobuf Gateway

**Current state**: Protobuf gateway fully wired. CLI has dual-mode (daemon-first + `--direct` fallback). Daemon has ~278 routes: vault CRUD, sync, devices, folders, TOTP, settings, SSH key generation, avatar, tags, providers, and vaults host. More route families: autosync, bridge, passkey, biometric, pin, clone, favicon. Tauri desktop with full CRUD UI, i18n (en/es/fr/pt). Browser extensions (Chromium + Firefox) connect via the `baluard-nmh` native messaging host: stdio-JSON over the browser API, varint-protobuf over the daemon socket.

**Gateway contract**: All daemon-backed tiers (Tauri Webview, CLI, Browser Extension via NMH) communicate with baluard-core through the serialized Single-String Protocol Buffer Gateway. Mobile bypasses it through UniFFI direct bindings:

The daemon handler lives in `crates/baluard-daemon/src/handler.rs`, with shared policy and dispatch in `baluard-runtime`. It decodes the protobuf envelope, routes the action to the right module, and serializes the protobuf response.

### Mobile Direct Binding (UniFFI)

On mobile, the Protobuf gateway is bypassed. UniFFI generates direct Kotlin and Swift bindings over `baluard-runtime` and `baluard-core`:

```kotlin
val entries = vaultRepository.listCiphers()
val decrypted = vaultRepository.getCipher(cipherId)
```

---

## 3. Platform Tier Architecture

### 3.1 Desktop Tier (B2C & B2B)

**Current state**: CLI dual-mode (daemon-first via socket + `--direct` fallback). Daemon fully implemented with multi-vault host, sync coordinator, devices, TOTP, auto-lock, auto-sync, PIN escrow, biometric unlock (per-vault scoped), bridge module for browser extension. Auto-sync covers debounced push + event-driven pull + 30-min idle fallback + offline retry + conflict auto-resolve. Tauri desktop with full CRUD UI, 9 cipher types, generator, TOTP widget, multi-vault switcher, browser-extension pairing UI, conflict resolution panel, vault detach.

**Implemented**:
- **Rust Daemon (`baluard-daemon`)**: Started by the Tauri tray wrapper on boot. Unlocks the vault directly in `zeroize`-protected memory. Opens a platform-aware Unix domain socket (Linux: `$XDG_RUNTIME_DIR/baluard/baluard.sock`, macOS: `~/Library/Application Support/baluard/baluard.sock`) with 0600 permissions. The umask is set before bind to avoid the TOCTOU race. Listens for length-delimited Protobuf requests via tokio async I/O. SO_PEERCRED peer UID verification on Linux. **VaultHost multi-vault (Phase 6)**: single `RwLock<VaultHostInner>` over `HashMap<String, Arc<VaultState>>` + `active: Option<String>` pointer (one critical section). Per-vault session tokens; `vault.unlock` returns `{slug, token}`. Auto-lock walker iterates the map every 30s. Cover-commit timers are per-vault, keyed to locked/unlocked (never to active). Window blur calls `vaults.on_app_blur` after a debounce and locks only vaults whose timeout policy is `Immediately` (vaults with live agent grants or pending approvals are skipped); OS suspend/screen-lock hooks are not implemented. `log_mlock_budget` reports resident key bytes + RLIMIT_MEMLOCK after every unlock.
- **CLI (`baluard-cli`)**: Dual-mode binary. Default: compiles flags into Protobuf, transmits over socket, prints response. `--direct` fallback links baluard-core in-process. `--socket <path>` for custom daemon path. `--vault <slug>` targets a specific vault (uses daemon if open in map, `--direct` otherwise). Commands: `init`, `unlock`, `lock`, `add`, `tags`, `get`, `list`, `edit`, `delete`, `archive`, `folders`, `sync`. More commands: `import`, `export`, `health`, `attach-*`, `devices`, `passkey`, `vaults`, `provider`, `ssh-key`, `biometric`, `pin`, `bridge`, `ping`.
- **Tauri v2 UI**: SolidJS/Tailwind v4 webview. `daemon_request` Tauri command (async + `spawn_blocking`) proxies to daemon via Protobuf over Unix socket. System tray with Show/Quit menu (monochrome support). Full cipher CRUD with 9 types (Login, Card, Identity, SSH Key, Secure Note, Bank Account, Driver's License, Passport/ID, Signing Key). Password generator (CSPRNG + EFF 7776-word passphrase). TOTP code widget with boundary-aligned refresh. Auto-lock settings. Dark/light/system themes. Nested folders. Import (10 formats) / export (baluard JSON, CSV). [Device](../domain/entities/device.md) fleet dashboard. **Biometric unlock (per-vault scoped)** via `security-framework` v3 (macOS `SecAccessControl BIOMETRY_ANY`) + `keyring` crate (other platforms). **Session PIN** (Linux + Windows-without-Hello fallback): in-memory `PinEscrow` on `VaultState`, 5-strike nuke, survives soft-lock, dies on close/restart. SSH key generation (Ed25519/ECDSA P-256; RSA 4096 removed in L7 fix for RUSTSEC-2023-0071). User profile (display name, subtitle, avatar). Tag management with sidebar pills. Modal accessibility (FocusTrap on 9 modals). Full i18n (English, Spanish, French, Portuguese). Toast notifications. [Vault](../domain/entities/vault.md) creation wizard (3-step: language+password, recovery phrase, profile+preferences). **Multi-vault switcher** (`VaultSwitcher` dropdown, 30s heartbeat, per-vault unlock screen via `SwitchUnlockModal`). **Vault detach** (`DetachVaultModal`: safe detach only; destructive arm CLI-only). **Favicons** (opt-in persisted website icons fetched at save time). **Auto-sync**: sidebar header shows provider + repo link (`SyncTab` one-click UI replaces git jargon); `AutoSyncIndicator` status pill (idle/syncing/dirty/offline). **Conflict resolution panel** (top-floating, drives on destructive field-level merge outcomes). **Browser extension pairing** (`BridgeTab`: list, pair new, revoke; approve-don't-type flow). Global browser-autofill suppression (`disableAutofill.js`, opt-in via `data-autofill="on"`).

### 3.2 Mobile Tier (B2C)

**Current state**: Android Phases 0-6 implemented. Compose Multiplatform codebase compiles to native Android and iOS targets. Consumes `baluard-runtime` and `baluard-core` in-process via `baluard-uniffi` bindings (no background daemon on mobile). Onboarding (new vault and git provider clone + device enrollment) is operational. So are the home hub with categories and count pills, filtered entry lists, detail/edit for all 9 cipher types at desktop parity, and deep search. Also operational: password generator, TOTP widget, biometric unlock, auto-lock, sync feedback, settings (including favicon opt-in), and full system autofill integration. The iOS app and AutoFill credential-provider extension (`BaluardAutoFill.appex`) ship through the macOS archive and Linux xtool flows.

**Architecture properties**:
- **KMP UI**: Shared Android/iOS screens written in Compose Multiplatform.
- **UniFFI Bindings**: `baluard-uniffi` exposes `baluard-runtime` and `baluard-core` to Kotlin and Swift without manual JNI boilerplate.
- **In-process runtime**: The mobile app hosts the runtime directly in-process; no local daemon or socket layer.
- **Isolated Autofill Service (`:autofill`)**: System autofill provider (`BaluardAutofillService`) runs in its own process. Unlocks via biometric-gated KEK (`unlock_with_kek`) to avoid the high-memory Argon2id KDF on memory-constrained service paths. Inline IME suggestions (`supportsInlineSuggestions`) and dropdown presentation.
- **Offline-first fill path**: `onFillRequest` matches against local decrypted login metadata (`VaultState::autofill_query`) returning `{matches, app_suggestions}`. No network calls or sync operations run on the critical path.
- **Domain equivalence**: Bundled Bitwarden global equivalent domains plus user-defined custom equivalent domain groups (`custom_equivalent_domains`) expand matching across related domains.
- **App-to-web matching with per-app trust**: Opt-in `suggest_app_logins` setting derives candidate domains from package labels. It requests explicit user trust via `AutofillActivity`, persisting approvals in `trusted_app_packages`.
- **Save handoff**: `onSaveRequest` routes new credential creation to the main app via a single-use token (`AutofillSaveToken`).
- **Accessibility fill tile**: `BaluardA11yTileService` + `BaluardAccessibilityService` offer quick-settings tile fill for browsers and applications that do not support Android Autofill APIs.

---

## 4. Key Lifecycle & Cryptographic Design

### 4.1 Key Types Summary

| Key Type | Primitive | Stored Where | Purpose | Lifetime / Rotation |
|----------|-----------|--------------|---------|---------------------|
| **Master Password** | Plaintext user input | Never stored | Derived into Master KEK | Ephemeral in RAM; discarded after KDF |
| **Master KEK** | Argon2id, 256-bit | Process memory (`zeroize`-protected) | Decrypts escrowed Device Private Key | Purged on vault locking or daemon exit |
| **Device Private Key** | X25519 (plus hybrid X25519MLKEM768 seed on PQ vaults), 256-bit | Decrypted: `zeroize` buffer. Sealed: `meta/device-privkey.json` (gitignored, or OS keyring/platform keystore/hardware chip) | Unwraps the per-device Root Key keywrap after master-password unlock | Permanent; sealed under the master KEK or hardware chip, never committed |
| **Space Group Key** | AES-256-GCM | Derived: HKDF from the Root Key with epoch binding (`keys/hierarchy.rs`) | Encrypts entries and lookup index (`index.enc` shards) | Bound to an epoch; rotated by Root Key rotation |
| **Item Keys** | 256-bit | Derived per-cipher via HKDF | Encrypts individual cipher entries | Epoch-bound; re-derived on root key rotation |
| **Commit Signing Key** | Ed25519 (dual-signed with ML-DSA-65 when the device holds an ML-DSA seed) | Private: sealed locally in the device key file. Public: exchanged at enrollment (`meta/devices.json`, `meta/members/`) | Cryptographically signs Git commits | Permanent; bound to Digital Identity |

### 4.2 Key Wrapping & Escrow Mechanics

#### Private Key Sealing (`meta/device-privkey.json`)

1. When a vault (Space) is initialized, a unique Device Asymmetric Keypair (X25519/Ed25519, plus hybrid seeds on PQ vaults) is generated.
2. The private key is sealed using the **Master KEK** (Argon2id), the OS keyring, the mobile platform keystore, or a hardware chip (ADR 0097).
3. The sealed file `meta/device-privkey.json` stays local and gitignored; the commit staging filter refuses it. It is never committed to the Git provider.
4. On a new device, the user clones the repo. The device obtains a keywrap through approval by an enrolled device (ADR 0120), the recovery phrase, or the Space Recovery Kit. Master-password-only unlock from Git is impossible by design (ADR 0003, ADR 0118).

#### Root Key Wrapping (`meta/keywrap/<device_id>.json`)

Access is device-scoped envelope encryption:

1. Every vault holds one 512-bit **Root Key**; Space Group Keys and Item Keys derive from it with epoch binding (`keys/hierarchy.rs`).
2. On enrollment, each device's public key wraps a copy of the Root Key (RFC 9180 HPKE) into `meta/keywrap/<device_id>.json`.
3. Member identity and role live in `meta/members/<member_id>.json`, with per-member device bindings under `meta/members/<member_id>/devices/<device_id>.json`.
4. A member opens a vault by deriving the KEK from the master password. They unwrap their device private key and decapsulate their Root Key keywrap. Space and Item keys follow by derivation.

### 4.3 Platform Keyring

- **OAuth PAT**: The token is never stored in Git. It lives in the host OS Keyring (Keychain on macOS/iOS, Secret Service on Linux, Windows Credential Manager/DPAPI, Android Keystore), with an env-var override and a device-local, gitignored `0600` fallback (`meta/git-credentials.json`) for custom remotes.
- **Device Digital Identity**: The device private key is sealed under the KEK (Argon2id master password), the OS keyring, the mobile platform keystore, or a hardware chip at `meta/device-privkey.json`. That file is gitignored and never committed; only public keys and per-device Root Key keywraps enter the repository.
- **Enrollment Flow**: A user signing in on a new device clones the vault. The device gets its own keywrap through approval by an enrolled device (ADR 0120), a recovery phrase, or the Space Recovery Kit. It never decrypts a synced private-key escrow.

### 4.4 Cryptographic Ceremonies

#### Space Creation Ceremony

1. **Key Generation**: baluard-core generates the X25519 and Ed25519 keys for the first device.
2. **Space Group Key**: baluard-core generates a random 256-bit AES key for the Space.
3. **Private key sealing**: Master Password is run through Argon2id to yield KEK. KEK seals the private key into local-only `meta/device-privkey.json` (or directly into the OS keyring/platform keystore when the platform supports it).
4. **Key wrapping**: the Root Key is wrapped with the first device's public key and written to `meta/keywrap/<device_id>.json`.
5. **Lookup index**: An empty lookup table is created. It is AES-GCM encrypted with the index key derived from the metadata IKM (`derive_index_key`) and written to local-only `meta/index.enc`.
6. **Git Initialization**: git2-rs initializes the repository and commits all files (including an initial dummy entry). It pushes to the Git provider using the OAuth PAT stored in the OS Keyring.

#### Member Invitation & Acceptance

1. **Invite**: The Space Owner/Admin creates a one-time invite in `meta/invites/<invite_id>.json` (storing only a hash of the invite secret). They share the invite code out-of-band.
2. **Introduce**: The invitee clones the vault, enters the invite code, and generates their device keypair. They submit an introduction carrying their device public keys and a proof of the invite secret.
3. **Approve & Wrap**: An existing Owner/Admin approves the introduction and wraps the Space/Root key material for the invitee's device in `meta/keywrap/`. They write the member row into `meta/members/`.

#### Remote Device Enrollment & Ephemeral Browser Access

- **Persistent Device Enrollment ([ADR 0120](pylos://decisions/ADR0120-device-enrollment-over-message-bus.md))**: A new desktop or mobile device can request enrollment over the side-channel message bus (`refs/notes/baluard-msgs`). An already-enrolled Owner device verifies the 8-character Crockford code + master password (`KEK`). It writes `meta/devices.json`, `meta/keywrap/<device_id>.json`, and KEK-MAC `meta/enrollments/<device_id>.approval` to `main`, and posts `enroll.ack`.
- **Standalone Ephemeral Access ([ADR 0119](pylos://decisions/ADR0119-standalone-ephemeral-access-requests.md))**: On a borrowed PC without the desktop app. The browser extension (`baluard-browser-wasm`) sends an ephemeral access request over `refs/notes/baluard-msgs` on GitHub. An enrolled device approves with the 8-character code + master password. It seals an in-RAM-only Root Key grant under Hybrid X-Wing (`0x0002`) HPKE + KEK-bound MAC. The 24-word recovery phrase is then not needed.

#### Offboarding Rekey Flow

When a member is removed from a Space:

1. **Root Key Rotation**: baluard-core commits a `RekeyTransaction` (old epoch -> new epoch). It carries the new Root Key HPKE-wrapped for every remaining device (`keys/rotation.rs`). Quorum barrier signatures coordinate the two-phase commit across devices.
2. **Keywrap Update**: the revoked member's devices are struck from the registry and their `meta/keywrap/<device_id>.json` wraps are deleted. Their member row and device bindings are removed from `meta/members/`.
3. **Epoch Cutover**: new writes use the new epoch; old-epoch entries stay readable during the ROTATING window (dual-read). Then old key material is purged on each device. Committed history still carries old-epoch ciphertext. Full scrubbing of a revoked member's read of past history requires the squash history rewrite (ADR 0105).
4. **Index Rebuild**: the lookup index shards (`index.enc`, `index.enc.s<k>`) are rebuilt and stamped with the new `key_epoch`. Ciphers still on the old epoch are excluded from the index until they are re-keyed.
5. **Git Push**: baluard-core commits the re-encrypted entries and the modified metadata files, then pushes the state to the Git provider. The revoked user's local instance is completely locked out of updates, and their local clone contains outdated, unreadable entries.

---

## 5. Security Architecture

- **Single crypto implementation**: All cryptographic operations live in `baluard-core/src/crypto/`. No duplicate implementations across languages.
- **FFI security boundary**: UniFFI's serialization approach provides a clean memory boundary. Rust heap allocations for secrets never share pointers with foreign code.
- **Socket permissions**: Socket born with 0600 via `umask(0177)` before `bind()` (no TOCTOU race between bind and chmod).
- **Graceful shutdown**: Daemon handles both SIGINT and SIGTERM for clean socket removal and vault zeroization.
- **Zeroize**: All passwords zeroized server-side (handler) and client-side (CLI unlock, Tauri proxy). `zeroize` crate with `derive` feature for guaranteed memory scrubbing via `write_volatile` + `compiler_fence`.
- **Capability broker**: The daemon is the sole trust boundary. Clients receive scoped, opaque capabilities (per-vault session token, derived TOTP code, signed passkey assertion), never raw key material. A same-UID process that missed the unlock exchange is refused. See `repo://baluard/docs/security/threat-model.md` § Design Principle.
