# Skyloom Launcher

**A focused Windows launcher for modded Minecraft: Java Edition.**  
Modpacks, verified file sync, per-instance settings and official Microsoft sign-in — in one place.

[Website](https://or1etap.github.io/skyloom-launcher/) · [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) · [Release notes 1.0.9](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.9) · [Contact Sky Community](mailto:baijing040430@126.com)

![Skyloom Launcher home screen](./assets/home-greg.png)

## About

Skyloom Launcher is an independent desktop launcher for Minecraft: Java Edition on Windows 10 and Windows 11 (64-bit), built by 苍穹社 (Sky Community).

It turns a modpack into a ready-to-play instance: it reads a pack manifest, downloads the required files to the right places, checks what arrived against expected hashes, and starts the game with the right Java version, memory and window settings. You can keep several instances side by side and tune each one independently.

## Highlights in 1.0.9

- **Stability fix for game connections** — the bundled Happy Eyeballs Java agent and its ASM bytecode instrumentation are removed. A loopback-only TCP relay in the launcher main process now prefers IPv6 and starts an IPv4 fallback after about 250 ms; the game JVM receives only a per-launch `-Djdk.net.hosts.file` setting, and the relay and temporary file are cleaned up when the game exits. System hosts, routes and network-adapter settings are not modified, and other Java programs are unaffected.
- **Minecraft resource integrity audit and repair** — every launch checks the indexed vanilla asset objects for presence, size and SHA-1. Missing or damaged objects are repaired through the normal download pipeline and checked again before the game starts, helping restore in-game languages, sounds and textures.
- **Manual memory and Java selection return** — automatic startup memory remains the default. You can switch to a global manual heap (512–65536 MB, 256 MB steps), override memory per instance, and choose the Java version globally or per instance from detected candidates or a custom path.
- **Reopens after an installed update** — the installer accepts the launcher's update markers and starts the new version after the update; existing instances, saves, configurations and modpacks stay protected. The portable build does not self-update.
- **Optional Xaero map baseline** — modpacks can publish a verified set of Xaero minimap/world-map files. The launcher adds missing map files only, checks each file's SHA-256, writes atomically and never overwrites existing non-empty map progress.
- **TCP file-server fallback** — launcher downloads use the project IPv6 server, the TCP file server at `http://103.40.14.99:64611/` and GitHub Pages in order. Old SakuraFrp feeds are retired; saved legacy values are used only for migration and are never requested.
- **Data follows the launcher, not drive C** — installed builds keep accounts, instances, saves, configurations, state and caches in a `data` folder beside the installation, and the portable build keeps them beside the portable executable. Existing launcher-managed data is migrated on first run with before-and-after size and SHA-256 verification; existing target data is never overwritten and `SKYLOOM_DATA_DIR` remains an override.
- **Modrinth and CurseForge modpacks** — server indexes can pin a Modrinth project and version, and self-hosted, CurseForge and Modrinth packs sync through manifest-verified downloads, including the Create: Slow Living pack added in 1.0.6.
- **Safe launcher self-update** — the installer verifies the running installation directory, snapshots and restores user files inside it, and replaces only launcher files. The uninstaller only removes launcher-owned files.
- **mc-mirror for Minecraft files** — automatic download mode prefers `https://us-west-01.mc-mirror.com` for vanilla metadata, libraries, assets and supported Fabric/Quilt files, with official fallback.
- **Faster first paint and verified downloads** — the launcher renders from cached or built-in data while refreshing remote indexes; file sync checks SHA-1/SHA-256, resumes interrupted transfers and cancels cleanly.
- **Microsoft sign-in only** — OAuth 2.0 device-code flow with official Xbox Live, XSTS and Minecraft services for authentication, entitlement checks and profile lookup. Local offline profiles are not supported.

## Microsoft sign-in and privacy

Skyloom uses Microsoft's official OAuth 2.0 device authorization flow. You complete sign-in on Microsoft's own page in your browser, so the launcher never receives your Microsoft password. For play, the launcher verifies Minecraft: Java Edition entitlement and retrieves your Minecraft profile before launching the game.

Saved sessions are stored locally on your PC and encrypted with Electron `safeStorage` (Windows DPAPI). Skyloom does not operate an account or token-collection backend and does not include advertising or analytics SDKs.

Read the full [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) for details on local data, network requests and your choices.

## Download Skyloom Launcher 1.0.9

Version **1.0.9** is the current official release for Windows 10/11 x64. It is Microsoft-only: it accepts Microsoft accounts only and has no offline profiles or offline launch path. Both downloads are **unsigned**, so Windows may show an unknown-publisher warning. You need a Microsoft account that owns Minecraft: Java Edition and an internet connection for sign-in, downloads and updates.

The website buttons use stable `downloads/` links on this site. The [v1.0.9 GitHub Release](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.9) keeps the versioned archives, checksum files, update metadata and release notes.

| File | Size | SHA-256 |
| --- | ---: | --- |
| [Installer (`Skyloom-win-x64-setup.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe) | 91,389,227 B | `cf163a5606a147cee15baefc983f60f616879e5ebeec2fa45452eeea091a507c` |
| [Portable (`Skyloom-win-x64-portable.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe) | 83,115,973 B | `f827f1931c785587341633c357fc613d80ad6415d35f25428078792798f6c9bf` |

The stable [SHA-256 checksum file](https://or1etap.github.io/skyloom-launcher/downloads/SHA256SUMS.txt) lists both aliases. Fresh 1.0.9 installations default to the project IPv6 update feed and fall back through the TCP file server and this site's [update.json](https://or1etap.github.io/skyloom-launcher/update.json). The update manifests share the same version, byte size and SHA-256. The GitHub Pages manifest points its primary installer URL at the stable alias above so it also works with older single-source updaters.

Installations on 1.0.2 or later already use the multi-source updater and can discover 1.0.9 from the project feed or this Pages feed. A running 1.0.5 or newer launcher passes its installation directory explicitly to the updater; the installer path protects user files kept inside the installation folder. The portable build does not run a self-update installer.

Historical releases (`1.0.8`, `1.0.7`, `1.0.6`, `1.0.5`, `1.0.4`, `1.0.3`, `1.0.2`, `1.0.1`, `1.0.0`, `0.3.0-appid-review.1`, `0.2.x`) remain available as versioned archives or old channels but are not the current download.

## What this repository contains

This repository publishes the Skyloom Launcher product page and release downloads; it is separate from the launcher's source tree.

| Path | Purpose |
| --- | --- |
| `index.html` | Public product page: overview, feature list, sign-in explanation, screenshots and 1.0.9 downloads |
| `privacy.html` | Privacy policy for Skyloom Launcher 1.0.9 and this website |
| `styles.css` | Shared styles for both pages (responsive, keyboard-focus and reduced-motion aware) |
| `assets/` | App icon, product screenshots and account-page screenshot |
| `downloads/` | Stable download aliases and their SHA-256 checksums for the current release |
| `update.json` | Fixed GitHub Pages launcher self-update feed (fallback for 1.0.2+) |
| `DEPLOY.md` | Deployment checklist for maintainers |

The site is plain HTML and CSS with no build step, JavaScript, cookies or third-party embeddings. The repository also publishes the GitHub fallback server index at `index.json` and the server's static files under `servers/`; the launcher checks IPv6, the TCP file server and then this site in that order.

## For maintainers

The site is published from the `or1etap/skyloom-launcher` repository root through GitHub Pages. Keep the release wording in `index.html`, `privacy.html`, and the maintainer docs aligned with the builds actually published. Never describe an unsigned build as signed, and do not imply official Microsoft endorsement. Version 1.0.9 is Microsoft-only with no offline mode; update this page whenever a release changes that boundary.

Download aliases are replaced in place for each release; old versioned archives remain attached to their original GitHub Releases.

## Contact and legal

Email: [baijing040430@126.com](mailto:baijing040430@126.com)

© 2026 苍穹社 (Sky Community). Minecraft is a trademark of Mojang Synergies AB. Skyloom Launcher is not affiliated with or endorsed by Mojang Studios or Microsoft. Other product and company names are trademarks of their respective owners.
