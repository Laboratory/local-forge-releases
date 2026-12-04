# Local Forge releases

Builds of the Local Forge desktop app, and the feed the app checks for updates.
This repository holds **builds only** — no source code.

## Install

Download the zip for your platform from [Releases](https://github.com/simple-container-com/local-forge-releases/releases):

- **macOS (Apple Silicon):** `local-forge-darwin-arm64.zip` → move `Local Forge.app` to Applications.
  The app is not notarized yet, so the first time: right-click → **Open** → **Open**.
- **Linux (x86_64):** `local-forge-linux-amd64.zip` → unzip somewhere you can write to
  (e.g. `~/.local/opt/local-forge`) and run `./install.sh` for the dock icon.

After that the app updates itself: **Settings → Updates**.

## Channels

| Channel | Manifest | Gets |
|---|---|---|
| stable | [`channels/stable.json`](channels/stable.json) | releases that went through beta |
| beta | [`channels/beta.json`](channels/beta.json) | early builds, plus every stable release |

## Trust

Every update payload's sha256 is signed with an Ed25519 key. The public half is
compiled into the app, so it installs only payloads that key signed. The
manifests here are published automatically by CI; do not edit them by hand.
