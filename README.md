# flowe-desktop-releases

Public release mirror for the [Flowe](https://www.flowe.ai) macOS desktop app.

> The Flowe app source lives in a private monorepo, so its release assets aren't publicly downloadable.
> This repo exists solely so users can download signed, notarized `.dmg` builds.

## Download

**Go to <https://www.flowe.ai/downloads>** — the page picks the right Apple Silicon / Intel build for your Mac, shows release notes, and links to the latest version.

You can also browse releases directly under [Releases →](../../releases).

## What's in each release

Every `desktop-v*` tag publishes two signed-and-notarized `.dmg` files built by [`.github/workflows/flowe-desktop-release.yml`](https://github.com/flowe-ai/flowe-desktop-releases) in the source repo:

| File | For |
| --- | --- |
| `Flowe_<version>_aarch64.dmg` | Apple Silicon (M1, M2, M3, M4) |
| `Flowe_<version>_x64.dmg` | Intel Macs |

Both are signed under Apple Team ID `PX482WHT22` and notarized + stapled by Apple — first launch works offline with no Gatekeeper prompt.

## System requirements

- macOS 13 (Ventura) or later
- Apple Silicon or Intel

## Reporting issues

For bugs in the desktop app, open an issue on this repo. For everything else (the web app, the iOS app, the CLI), use the channels at <https://www.flowe.ai>.
