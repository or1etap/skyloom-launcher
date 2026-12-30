# Skyloom Launcher

**A focused Windows launcher for modded Minecraft: Java Edition.**  
Modpacks, verified file sync, per-instance settings and official Microsoft sign-in — in one place.

[Website](https://or1etap.github.io/skyloom-launcher/) · [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) · [Release notes 1.0.5](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.5) · [Contact Sky Community](mailto:baijing040430@126.com)

![Skyloom Launcher home screen](./assets/home-greg.png)

## About

Skyloom Launcher is an independent desktop launcher for Minecraft: Java Edition on Windows 10 and Windows 11 (64-bit), built by 苍穹社 (Sky Community).

It turns a modpack into a ready-to-play instance: it reads a pack manifest, downloads the required files to the right places, checks what arrived against expected hashes, and starts the game with the right Java version, memory and window settings. You can keep several instances side by side and tune each one independently.

## Highlights in 1.0.5

- **Fixed self-update recovery** — the updater now verifies the running installation directory and passes it explicitly to the installer. When that directory or its uninstall registration is missing, the installer continues as a fresh installation instead of reporting a failed data backup; genuine backup failures still stop the update. If your launcher directory is already missing, run the 1.0.5 installer manually and leave the game instances in AppData untouched.
- **Safe launcher self-update** — the installer snapshots and restores user files inside the installation folder before and after replacing launcher files. Instances, saves, configurations, state and modpack data are not deleted by an update. The new uninstaller only removes launcher-owned files, and the updater refuses layouts where the data directory overlaps launcher-managed folders.
- **mc-mirror for Minecraft files** — automatic download mode prefers `https://us-west-01.mc-mirror.com` for vanilla metadata, libraries, assets and supported Fabric/Quilt files, with official fallback.
- **Three-source server index** — remote server indexes are checked in the fixed order IPv6 → `frp-add.com:64611` → GitHub Pages, moving to the next source on failure and caching the source that worked.
- **Faster first paint** — the launcher renders from cached or built-in index data first and refreshes remote data in the background instead of blocking the window on network timeouts.
- **Verified downloads** — manifest-driven file sync with SHA-1/SHA-256 checks, resumable transfers and clean cancellation.
- **Resilient updates** — size and SHA-256 are verified before an update can become ready; update feeds fall back through the project IPv6 server, the frp endpoint and GitHub Pages.
- **Microsoft sign-in only** — OAuth 2.0 device-code flow with official Xbox Live, XSTS and Minecraft services for authentication, entitlement checks and profile lookup. Local offline profiles are not supported in 1.0.5.

## Microsoft sign-in and privacy

Skyloom uses Microsoft's official OAuth 2.0 device authorization flow. You complete sign-in on Microsoft's own page in your browser, so the launcher never receives your Microsoft password. For play, the launcher verifies Minecraft: Java Edition entitlement and retrieves your Minecraft profile before launching the game.

Saved sessions are stored locally on your PC and encrypted with Electron `safeStorage` (Windows DPAPI). Skyloom does not operate an account or token-collection backend and does not include advertising or analytics SDKs.

Read the full [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) for details on local data, network requests and your choices.

## Download Skyloom Launcher 1.0.5

Version **1.0.5** is the current official release for Windows 10/11 x64. It is Microsoft-only: it accepts Microsoft accounts only and has no offline profiles or offline launch path. Both downloads are **unsigned**, so Windows may show an unknown-publisher warning. You need a Microsoft account that owns Minecraft: Java Edition and an internet connection for sign-in, downloads and updates.

The website buttons use stable `downloads/` links on this site. The [v1.0.5 GitHub Release](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.5) keeps the versioned archives, checksum files, update metadata and release notes.

| File | Size | SHA-256 |
| --- | ---: | --- |
| [Installer (`Skyloom-win-x64-setup.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe) | 90,714,966 B | `5485ad452c7be4f143fda7889e25acef7e8fa4f14745481c5d9f929bfef23e0b` |
| [Portable (`Skyloom-win-x64-portable.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe) | 82,449,337 B | `e7607077764f921f95237e5ff84d6ea0d023d861741fc141e504ae6aeb015d04` |

The stable [SHA-256 checksum file](https://or1etap.github.io/skyloom-launcher/downloads/SHA256SUMS.txt) lists both aliases. Fresh 1.0.5 installations default to the project IPv6 update feed and fall back through the frp endpoint and this site's [update.json](https://or1etap.github.io/skyloom-launcher/update.json). The update manifests share the same version, byte size and SHA-256. The GitHub Pages manifest points its primary installer URL at the stable alias above so it also works with older single-source updaters.

Installations on 1.0.2 or 1.0.3 already use the multi-source updater and can discover 1.0.5 from the project feed or this Pages feed. A running 1.0.5 launcher passes its installation directory explicitly to the updater. The installer path protects user files kept inside the installation folder; the portable build does not run a self-update installer.

Historical releases (`1.0.3`, `1.0.2`, `1.0.1`, `1.0.0`, `0.3.0-appid-review.1`, `0.2.x`) remain available as versioned archives or old channels but are not the current download.

## What this repository contains

This repository publishes the Skyloom Launcher product page and release downloads; it is separate from the launcher's source tree.

| Path | Purpose |
| --- | --- |
| `index.html` | Public product page: overview, feature list, sign-in explanation, screenshots and 1.0.5 downloads |
| `privacy.html` | Privacy policy for Skyloom Launcher 1.0.5 and this website |
| `styles.css` | Shared styles for both pages (responsive, keyboard-focus and reduced-motion aware) |
| `assets/` | App icon, product screenshots and account-page screenshot |
| `downloads/` | Stable download aliases and their SHA-256 checksums for the current release |
| `update.json` | Fixed GitHub Pages launcher self-update feed (fallback for 1.0.2+) |
| `DEPLOY.md` | Deployment checklist for maintainers |

The site is plain HTML and CSS with no build step, JavaScript, cookies or third-party embeddings. The repository does not currently publish a server-index `index.json`; the launcher's GitHub server-index fallback requires that index and the server's static files to be deployed separately.

## For maintainers

The site is published from the `or1etap/skyloom-launcher` repository root through GitHub Pages. Keep the release wording in `index.html`, `privacy.html`, and the maintainer docs aligned with the builds actually published. Never describe an unsigned build as signed, and do not imply official Microsoft endorsement. Version 1.0.5 is Microsoft-only with no offline mode; update this page whenever a release changes that boundary.

Download aliases are replaced in place for each release; old versioned archives remain attached to their original GitHub Releases.

## Contact and legal

Email: [baijing040430@126.com](mailto:baijing040430@126.com)

© 2026 苍穹社 (Sky Community). Minecraft is a trademark of Mojang Synergies AB. Skyloom Launcher is not affiliated with or endorsed by Mojang Studios or Microsoft. Other product and company names are trademarks of their respective owners.
