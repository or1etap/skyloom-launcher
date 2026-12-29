# Skyloom Launcher

**A focused Windows launcher for modded Minecraft: Java Edition.**  
Modpacks, verified file sync, per-instance settings and official Microsoft sign-in — in one place.

[Website](https://or1etap.github.io/skyloom-launcher/) · [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) · [Release notes 1.0.2](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.2) · [Contact Sky Community](mailto:baijing040430@126.com)

![Skyloom Launcher home screen](./assets/home-greg.png)

## About

Skyloom Launcher is an independent desktop launcher for Minecraft: Java Edition on Windows 10 and Windows 11 (64-bit), built by 苍穹社 (Sky Community).

It turns a modpack into a ready-to-play instance: it reads a pack manifest, downloads the required files to the right places, checks what arrived against expected hashes, and starts the game with the right Java version, memory and window settings. You can keep several instances side by side and tune each one independently.

## Highlights

- **One home for modpacks** — community packs and collections are presented as instances, with illustrated key art for the featured packs.
- **Verified downloads** — manifest-driven file sync with SHA-1/SHA-256 checks, resumable transfers and clean cancellation.
- **Faster Minecraft downloads in 1.0.1** — automatic source selection prefers BMCLAPI for metadata, assets and libraries while keeping official fallback; large official objects prefer direct download with mirror fallback. Slow or stalled mirrors are retried by range.
- **Resilient launcher updates in 1.0.2** — automatic checks and downloads fall back across the project server, an frp mirror and GitHub Pages; size and SHA-256 are verified before an update can become ready.
- **Per-instance control** — Java runtime, memory allocation, window size, launch version and instance isolation.
- **Flexible networking** — download source and proxy selection with CurseForge preferred and community mirrors as fallback.
- **Microsoft sign-in only** — OAuth 2.0 device-code flow with official Xbox Live, XSTS and Minecraft services for authentication, entitlement checks and profile lookup. Local offline profiles are not supported in 1.0.2.
- **Everyday details** — readable logs, tray support, update checks and a launcher updater with SHA-256 verification.

## Microsoft sign-in and privacy

Skyloom uses Microsoft's official OAuth 2.0 device authorization flow. You complete sign-in on Microsoft's own page in your browser, so the launcher never receives your Microsoft password. For play, the launcher verifies Minecraft: Java Edition entitlement and retrieves your Minecraft profile before launching the game.

Saved sessions are stored locally on your PC and encrypted with Electron `safeStorage` (Windows DPAPI). Skyloom does not operate an account or token-collection backend and does not include advertising or analytics SDKs.

Read the full [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) for details on local data, network requests and your choices.

## Download Skyloom Launcher 1.0.2

Version **1.0.2** is the current official release for Windows 10/11 x64. It is based on the Microsoft-only build: it accepts Microsoft accounts only, has no offline profiles, and keeps launcher self-update enabled with multi-source fallback. Both downloads are **unsigned**, so Windows may show an unknown-publisher warning.

The website buttons use stable `downloads/` links on this site. The [v1.0.2 GitHub Release](https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.2) keeps the versioned archives and release notes.

| File | Size | SHA-256 |
| --- | ---: | --- |
| [Installer (`Skyloom-win-x64-setup.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe) | 90,711,990 B | `332ba80a04d01e2c5e1a7b970639a9f6d1a72c36bf60b664a9b05c6eb198b450` |
| [Portable (`Skyloom-win-x64-portable.exe`)](https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe) | 82,450,652 B | `44b426852a54901cd9386d1941fb4429757ec462127fb980b3de9ab09a7c1c51` |

The stable [SHA-256 checksum file](https://or1etap.github.io/skyloom-launcher/downloads/SHA256SUMS.txt) lists both aliases. Launcher 1.0.2 checks the project update server first and falls back through its frp mirror and this site's [update.json](https://or1etap.github.io/skyloom-launcher/update.json); the manifests share the same version, byte size and SHA-256. The GitHub Pages manifest points its primary installer URL at the stable alias above, so it also works with the single-source updater in 1.0.1. You need a Microsoft account that owns Minecraft: Java Edition and an internet connection for sign-in, downloads and updates.

Version **1.0.0** had an empty default update source. To upgrade a 1.0.0 installation, open **Settings → General → Update feed**, enter `https://or1etap.github.io/skyloom-launcher/update.json`, then check for updates. Installations already on 1.0.1 have this Pages feed configured and can update to 1.0.2 from it; fresh 1.0.2 installations default to the project server feed with automatic fallback.

The 0.2.x public builds with optional offline profiles and the 0.3.0 AppID review build remain historical releases; they are superseded by 1.0.2 and are not current downloads.

## What this repository contains

This repository publishes the Skyloom Launcher product page and release downloads; it is separate from the launcher's source tree.

| Path | Purpose |
| --- | --- |
| `index.html` | Public product page: overview, feature list, sign-in explanation, screenshots and 1.0.2 downloads |
| `privacy.html` | Privacy policy for Skyloom Launcher 1.0.2 and this website |
| `styles.css` | Shared styles for both pages (responsive, keyboard-focus and reduced-motion aware) |
| `assets/` | App icon, product screenshots and account-page screenshot |
| `downloads/` | Stable download aliases and their SHA-256 checksums for the current release |
| `update.json` | Fixed GitHub Pages launcher self-update feed (primary for 1.0.1, fallback for 1.0.2) |
| `DEPLOY.md` | Deployment checklist for maintainers |

## For maintainers

The site is published from the `or1etap/skyloom-launcher` repository root through GitHub Pages. Keep the release wording in `index.html`, `privacy.html`, and the maintainer docs aligned with the builds actually published. Never describe an unsigned build as signed, and do not imply official Microsoft endorsement. Version 1.0.2 is Microsoft-only with no offline mode; update this page whenever a release changes that boundary.

The site is plain HTML and CSS, with no build step, JavaScript, cookies or third-party embeddings. Download aliases are replaced in place for each release; the old versioned archives remain attached to their original GitHub Releases.

## Contact and legal

Email: [baijing040430@126.com](mailto:baijing040430@126.com)

© 2026 苍穹社 (Sky Community). Minecraft is a trademark of Mojang Synergies AB. Skyloom Launcher is not affiliated with or endorsed by Mojang Studios or Microsoft. Other product and company names are trademarks of their respective owners.
