---
title: "Release: CLI"
type: runbook
status: active
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
artifact: "`Baluard-cli-amd64.zip` on the GitHub release; baluard + baluard-daemon also ship inside every desktop package"
components:
  - baluard
description: "Builds the core, daemon, and CLI binaries, archives the CLI into dist/, and proves the release asset serves."
tags: [runbook, release, cli]
contract:
  stable:
    - kind: cli
      id: just build-release
      note: Builds the workspace release binaries; daemon and CLI carry the fido2 feature.
    - kind: cli
      id: just release
      note: Archives the CLI as a zip plus checksums into dist/.
    - kind: cli
      id: bash scripts/verify-release-live.sh
      note: Master gate; --only Baluard-cli-amd64.zip probes the CLI asset.
---

# Release: CLI

## Overview

Ships the standalone CLI: a zip archive on the GitHub release under the stable name `Baluard-cli-amd64.zip`. CLI installs from before the zip switch must reinstall manually once (self-update targets the old filename). The same binaries (plus the daemon) also ship inside every desktop package, so a desktop-only release still carries the CLI. There is no separate CLI channel; the CLI follows the release cadence of the workspace.

## Preconditions

The Linux build leg owns the env. The updater minisign key (`~/.tauri/baluard-updater.key`) signs the `SHA256SUMS` that covers the archive. The `BALUARD_GITLAB_CLIENT_ID`, `BALUARD_CODEBERG_CLIENT_ID`, `BALUARD_BITBUCKET_CLIENT_ID`, and `BALUARD_BITBUCKET_CLIENT_SECRET` env identifiers bake into the CLI via `option_env!`. Unset builds keep `REPLACE_WITH_*` placeholders and the OAuth flows refuse to start.

## Steps

1. The Linux build leg (`just build-linux`, see the desktop runbook) produces the CLI zip into `./dist` via `just release`. Standalone rebuild: `just build-release` then `just release`. Gate: `just build-release`.
2. Confirm `dist/baluard-<version>-linux-amd64.zip` exists with the workspace version; `release-sign` refuses files whose version differs. Gate: `just release`.
3. The archive joins the shared pipeline from here. `release-repositories` collects and signs it. `release-stage` maps it to the stable name. `release-publish` uploads it. See [release-protocol.md](pylos://references/release-protocol.md).
4. Prove the asset: `bash scripts/verify-release-live.sh <tag> --only Baluard-cli-amd64.zip --checksum Baluard-cli-amd64.zip`. Gate: `bash scripts/verify-release-live.sh`.

## Traps

- Probe release assets by their stable names. The `dist/` versioned name matches no release asset under the stable-name scheme and 404s by design.
- Download probes must follow redirects (`curl -L`). Release download URLs 302 to signed CDN URLs. A bare curl returns an empty body that reads like a failure.
- A release without a CLI change still ships a new archive. Version strings are baked into the binaries. The full stable-name asset set ships every release.

## Teardown

- Nothing runs: the CLI leg leaves no daemons or VMs. Clear the `/tmp/leg-linux` guards with the desktop teardown.
