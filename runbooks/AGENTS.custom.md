# Runbooks: local additions

Local additions to the shipped runbooks guide. AGENTS.md stays verbatim upstream, so edits that updates must not overwrite live here.

## Index

- [release-android.md](release-android.md) - F-Droid APK, Play AAB, GitHub APK.
- [release-ios.md](release-ios.md) - TestFlight distribution (macOS archive); Linux xtool validation IPAs.
- [release-ios-linux.md](release-ios-linux.md) - Linux-only store pipeline (xtool build, ASC API provisioning, rcodesign, chunked upload).
- [release-desktop.md](release-desktop.md) - Linux, Windows, macOS bundles and the update channels.
- [release-extensions.md](release-extensions.md) - Chrome Web Store and AMO submissions.
- [release-cli.md](release-cli.md) - Standalone CLI archive.

The shared spine (version bump, keys, staging, publication, live verification) lives at [../references/release-protocol.md](../references/release-protocol.md).
