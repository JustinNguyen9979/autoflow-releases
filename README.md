# AutoFlow Releases

Official download and automatic-update channel for AutoFlow on macOS.

## Download

Visit [Releases](https://github.com/JustinNguyen9979/autoflow-releases/releases) and download the `.dmg` for your Mac architecture (Apple Silicon: `arm64`; Intel: `x86_64`, when available). Only architectures with published releases are supported by this channel. Move AutoFlow to Applications before opening it. An active AutoFlow license is required.

## Updates

Updater-enabled installations automatically check for newer releases and verify the Tauri signature before installation. macOS ad-hoc releases are not Apple-notarized; macOS may request explicit user approval to open the app. Do not disable Gatekeeper globally.

Release assets:

- `.dmg`: installer for manual installation
- `.app.tar.gz`: in-app update package
- `.app.tar.gz.sig`: cryptographic updater signature
- `SHA256SUMS`: file checksums

The architecture-specific `latest.json` manifests are published only after verified release assets are available. This repository contains distribution files, not AutoFlow source code or private signing credentials.
