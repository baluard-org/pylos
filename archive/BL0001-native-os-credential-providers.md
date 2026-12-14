---
title: "BL0035: Native OS credential providers (passkeys + passwords)"
type: ticket
kind: task
status: done
priority: low
created: 2026-11-19
updated: 2026-12-14
owners:
  - Esteban
components:
  - baluard-core
  - desktop
  - browser
description: "Platform research and integration path for Windows 11, macOS, and Linux OS-level credential providers."
tags: [ticket, passkeys, autofill, desktop, browser]
---

# BL0035: Native OS credential providers (passkeys + passwords): platform research and integration path

- Date: 2026-11-19
- Status: done (research deliverable recorded; OS-provider implementation remains future work)
- Severity: low (feature research, no defect; carries packaging and entitlement prerequisites with long lead times)
- Area: desktop app, packaging (MSIX/Store, Mac App Store/notarization), baluard-core passkey provider routes, browser extension (provider collision design)
- Origin: user report (Bitwarden native passkey blog, 2026-11-19)

## Claim

Bitwarden ships OS-level passkey provider integration on Windows and macOS (GA Nov 2025). The same integration is reachable for Baluard, per platform, with these ground rules. Windows exposes a "plugin passkey manager" API: passkey-only, MSIX/Store packaging required, and no third-party password autofill in native apps exists at all. macOS exposes the Credential Provider extension covering passwords AND passkeys in native apps, on macOS 13+/14+, with a restricted Apple entitlement required. Linux has no OS credential API today. The `credentialsd` xdg portal effort is the future path, and a UHID virtual CTAP token is a working-today opt-in hack. Consequence if we pursue this: Baluard passkeys/passwords gain OS-wide reach in native apps. This is gated on new packaging variants and an Apple entitlement request. It also needs a provider-vs-extension collision design mirroring what Bitwarden learned.

## Platform findings

### Windows 11: plugin passkey manager API (GA, documented)

- GA with the November 2025 security update. 1Password and Bitwarden are launch partners; Microsoft partnered with both.
- Docs: learn.microsoft.com/en-us/windows/apps/develop/security/third-party. Reference app: microsoft/Windows-classic-samples, Samples/PasskeyManager (Contoso).
- Mechanics: app registers as a passkey provider (MSIX package identity required). User enables it in Settings > Accounts > Passkeys > Advanced options. Every WebAuthn ceremony (browser or native app) goes through Windows UI. Windows Hello performs user verification. The provider supplies storage and vault logic.
- Hard requirement: appx / Microsoft Store distribution. Bitwarden ships Store-only for this feature. Our current Windows install (NSIS-style under %LOCALAPPDATA%\Programs\Baluard) cannot register as a provider; an MSIX/Store variant is a prerequisite.
- Passwords in native apps: NO third-party API. The Nov 2025 API is passkey-only. Only first-party Microsoft Password Manager (from Edge) autofills passwords in other apps (Settings > Passwords and autofill). Credential Manager, CredUI, and UWP PasswordVault are app-owned storage APIs, not autofill. RoboForm fills desktop apps via its own UI automation; fragile hack class, do not copy.
- Design note: Windows Hello UV is OS-driven for every ceremony. The provider decides what that means for vault state. Bitwarden lets Hello satisfy verification and keeps an optional vault passkey lock. We need the equivalent decision (Hello UV vs explicit vault unlock mapping).

### macOS: Credential Provider extension (passwords + passkeys, one API)

- Passwords since macOS 13, passkeys since macOS 14 (`ProvidesPasskeys` capability, `ASPasskeyCredentialRequest` macOS 14.0+), verification codes/OTPs later. Enabled in System Settings > Passwords > AutoFill. Newer macOS allows selecting multiple providers.
- The extension is a separate native (Swift) process. Baluard shape: thin Swift extension host talking to baluard-core via a bundled static lib or the daemon socket. It returns ASPasswordCredential / ASPasskeyCredential objects.
- Gate: entitlement `com.apple.developer.authentication-services.credential-provider` is restricted; must be requested from Apple with a justification form (Bitwarden, 1Password, Dashlane hold it). Long pole; start early if we want this.
- Works in apps using standard AppKit/SwiftUI text fields; Electron apps bypass it (known Discord gap). Browsers always work.
- Precedent: 1Password shipped native macOS AutoFill GA August 2026; Bitwarden, Strongbox, KeePassium use the same path.

### Linux: no OS API today

- Nothing ships. Firefox and Chromium implement WebAuthn themselves; no passkey portal, no DBus API, no GNOME/KDE provider. Password autofill in native apps does not exist either. The Secret Service API (org.freedesktop.secrets, gnome-keyring/KWallet, xdg Secret portal for sandboxes) is programmatic storage. Apps call it themselves; it has no fill UI.
- Forward path: `credentialsd` (github.com/linux-credentials), a proposed xdg portal D-Bus credentials API with WebAuthn support. Status as of FOSDEM 2026: WIP PR open against xdg-desktop-portal. A Firefox experimental add-on plus a patched Firefox are submitted upstream for review (SUSE's Martin Sirringhaus). Packages exist for Fedora/openSUSE. Core contributors include a Bitwarden engineer (Isaiah Inuwa). The roadmap explicitly includes third-party credential providers, passwords/OTPs, and a TPM platform authenticator. Open unsolved problems: origin scoping and caller app identity. Not mainstream before mid/late 2026 at the earliest; Chromium not consuming it yet.
- Works-today hack: virtual CTAP token over /dev/uhid (`passless`/soft-fido2, PassKeeZ, built on the Rust `libwebauthn` crate with USB/BLE/NFC/hybrid transports). Browsers and libfido2 consumers see a hardware key. Tradeoffs: udev rule + `fido` group; Flatpak/Snap sandbox gaps (--device=all breaks sandbox goals). The token cannot verify request origin itself. The browser does origin binding, so browser phishing resistance survives. Non-browser CTAP clients are unscoped. It also occupies the single virtual-device slot. Defensible opt-in power-user feature, not a default for a password manager selling origin-verified passkeys.

## Code references

- crates/baluard-core/src/bridge/token.rs:48 - BRIDGE_ALLOWED_ACTIONS allowlist; new provider actions must be added here first
- crates/baluard-daemon/src/handler.rs:7181 - passkey.challenge_register route (known gap: generates its own challenge)
- crates/baluard-daemon/src/handler.rs:7198 - passkey_provider_register daemon route (authenticator half already exists)
- crates/baluard-daemon/src/handler.rs:7216 - passkey_provider_assert daemon route
- crates/baluard-core/src/crypto/webauthn/ceremony.rs:3050 - passkey_store_registered ceremony completion
- crates/baluard-core/src/crypto/webauthn/ceremony.rs:3193 - passkey_consume_assertion ceremony completion
- docs/designs/browser-passkeys.md:1 - browser interception design this ticket extends to OS providers
- browser/README.md:17 - bridge architecture note (scoped token + action allowlist)
- ../tickets/BL0034-passkey-wrap-follow-ups.md - sibling passkey follow-up batch

## Verification

Desktop research, 2026-11-19, sources read in full during the session:

- https://bitwarden.com/blog/integrate-bitwarden-native-passkeys/ (user-provided; the announcement that opened this thread)
- https://bitwarden.com/help/storing-passkeys (per-OS enablement flows, Store-only requirement, extension collision guidance, Android 14+ / iOS 17+ mobile floors)
- https://learn.microsoft.com/en-us/windows/apps/develop/security/third-party (plugin passkey manager API docs)
- https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-11-expands-passkey-manager-support/4467572 (GA announcement, Nov 11 2025; Windows Hello UV; packaged credential managers; 1Password + Bitwarden launch)
- github.com/microsoft/Windows-classic-samples, Samples/PasskeyManager (Contoso reference provider)
- developer.apple.com/documentation/authenticationservices/aspasskeycredentialrequest (macOS 14.0+ availability) plus Apple credential provider extensions security guide (ProvidesPasskeys, restricted entitlement)
- 1Password community announcement "macOS AutoFill is now available to everyone" (Aug 2026, native Credential Provider GA)
- github.com/linux-credentials/credentialsd README; FOSDEM 2026 talk "Credentials for Linux: Bringing Passkeys to the Linux desktop" (slides: archive.fosdem.org/2026/schedule/event/838A8N); linux-credentials org (libwebauthn, oo7)
- github.com/pando85/passless (soft-fido2 UHID virtual authenticator, systemd user service + udev + fido group)
- Corroborating community threads: r/sysadmin (third-party vaults register as Windows passkey providers), plus support.google.com (Chrome is not a Windows-wide passkey provider). Also r/MicrosoftEdge (Microsoft Password Manager app autofill is first-party)

## Remediation sketch

Recorded recommendation, order matters:

1. Windows first. Stable, GA, documented, biggest base. Work: MSIX/Store packaging variant plus a provider surface over the existing authenticator routes in baluard-core. Decide the Hello-UV vs vault-unlock mapping. Keep `enablePasskeys` default-off until the collision design lands.
2. macOS second. Same core work plus the Swift extension host. File the Apple entitlement request when we commit to this platform; it is the long pole.
3. Linux: track and join `credentialsd` (Matrix #credentials-for-linux, GitHub discussions) as an interested credential provider. We are Rust and ship Fedora/openSUSE packages, so we fit their model. Implement a provider once the portal API stabilizes. No UHID default; revisit as a separate opt-in feature.
4. Collision design belongs in the desktop provider design doc: extension passkeys and OS provider must not race. Bitwarden's lesson: turn extension passkeys off when the desktop provider is on. Our browser-passkeys design already chose enablePasskeys off-by-default.
5. Native-app password autofill is macOS-only buildable; Windows and Linux stay extension-only by OS design.

## Verdict

Research delivered to the user 2026-11-19. No product defect found; this is an integration roadmap with prerequisites (MSIX/Store packaging variant, Apple entitlement request, credentialsd tracking). Recorded for later implementation; the platform facts above were current as of 2026-11-19 and should be re-verified before implementation starts. The Linux portal spec and the Windows API surface are both moving targets.

See also: [Vault](../domain/entities/vault.md).
