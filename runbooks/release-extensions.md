---
title: "Release: Browser extensions"
type: runbook
status: active
created: 2026-12-09
updated: 2026-12-09
owners:
  - Esteban
artifact: "Store zips: Chrome (`nmkmfkmdhbifkjdhioejeoegcjpaiijl`) and Firefox (`baluard@actitud.xyz`)"
components:
  - baluard
description: "Packages both extension dists, submits to the Chrome Web Store and AMO, and reads the store verdicts at close-out."
tags: [runbook, release, extensions]
contract:
  stable:
    - kind: cli
      id: just ext-package
      note: Rebuilds both dists, refuses drift against the committed dists, writes the store zips.
    - kind: cli
      id: just ext-submit
      note: Submits both stores end to end and refuses to stack on a listing still in review.
    - kind: cli
      id: just ext-verdicts
      note: Close-out gate. Reads AMO file status and the Chrome item state without a dashboard.
---

# Release: Browser extensions

## Overview

Ships the browser extension to the Chrome Web Store and Firefox AMO. Store-managed auto-update serves users after approval; the GitHub release carries the zips too. Store submission is explicit and manual, never part of `release-repositories`. Run after the shared spine steps ([release-protocol.md](pylos://references/release-protocol.md)); the bump is mandatory first, because the Chrome upload API rejects a re-upload of an unchanged version.

## Multi-surface gate

Submit only when the extension bundle actually changed; an unchanged bundle burns a review cycle for nothing. Check the changelog and the diff of `browser/` between the last tag and HEAD before running `ext-submit`. When the bundle is unchanged, run `just ext-verdicts` for the record and stop.

## Preconditions

| Secret | Location | Feeds |
|---|---|---|
| Chrome Web Store OAuth | `~/.secrets` + off-machine copy (`BALUARD_CHROME_CLIENT_ID`, `BALUARD_CHROME_CLIENT_SECRET`, `BALUARD_CHROME_REFRESH_TOKEN`) | Store API uploads |
| Chrome CRX upload key | `~/.baluard/chrome-web-store/chrome-crx-upload.key` (`BALUARD_CHROME_CRX_KEY` overrides) | Signs uploads into CRX3 (required after Verified CRX Uploads opt-in) |
| AMO JWT keys | `~/.secrets` + off-machine copy (`BALUARD_AMO_JWT_KEY`, `BALUARD_AMO_JWT_SECRET`) | `web-ext sign` submissions |

Non-secret store IDs live in `~/.config/environment.d/baluard.conf`. Export the secrets into the environment only when running `ext-submit`.

## Steps

1. Package: `just ext-package`. It rebuilds both dists, refuses drift against the committed dists (the B11 rule), and zips each store. Gate: `just ext-package`.
2. Build the AMO source package: `scripts/build-amo-source-zip.sh <repo-root> <out-dir>` (git archive of the release commit plus a reviewer-facing `build.sh`). Every AMO submission carries it via `AMO_UPLOAD_SOURCE`; treat it as unconditional, not optional.
3. Prove the source claim: run the source package's `build.sh` in a clean temp dir and diff the rebuild against `dist/baluard-extension-<version>-firefox.zip`. Byte-identical contents is the claim the reviewer holds us to.
4. Submit both stores: `AMO_UPLOAD_SOURCE=<path> just ext-submit`. Gate: `just ext-submit`.
5. Close-out verdicts: `just ext-verdicts`. AMO `file_status: public` means approved; Chrome `PENDING_REVIEW` is an open review. Gate: `just ext-verdicts`.

## Traps

- Chrome signs the zip into a CRX3 first when the CRX key exists. The CRX upload must carry the `X-Goog-Upload-Protocol: raw` and `X-Goog-Upload-File-Name` headers. Without them the store rejects a valid CRX with `PKG_MUST_UPDATE_AS_CRX`. Zip uploads need no such headers.
- The token exchange feeds each secret to curl from its own 0600 temp file. Curl reads stdin once. Two `name@` stdin fields in one call silently starve the second.
- Reruns are safe: AMO answers 409 `Version already exists` for a resubmitted version and the script treats that as completed. A run that got one store in can be finished by fixing the cause and rerunning.
- Save a new manifest permission's justification on the Chrome dashboard's Privacy practices tab before ext-submit. The API rejects with `INVALID_ITEM_METADATA` until the tab is complete. The fill is a manual owner step. 0.7.4 hit this with the `privacy` permission.
- Chrome API 403 `SERVICE_DISABLED` names the project. Enable the Chrome Web Store API on the OAuth client's project, then wait a few minutes. Keep the consent screen in Production. Testing-mode refresh tokens expire weekly.
- Partial credentials are a hard error, not a skip. A configured store failing aborts the run after the other store submitted.
- The API error body carries the real reason. When a submit step fails with static text, replay the exchange-plus-upload manually and print the response body.

## Teardown

- Unset the store credentials from the shell (`ext-submit` exports them; the build-leg wrappers unset them for builds).
- Store status is a per-release fact, not a standing clearance. Re-check `just ext-verdicts` until both listings carry the new version. Record a pending review for the next session.
