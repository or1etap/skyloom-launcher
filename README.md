# Skyloom Launcher

**A focused Windows launcher for modded Minecraft: Java Edition.**  
Modpacks, verified file sync, per-instance settings and official Microsoft sign-in — in one place.

[Website](https://or1etap.github.io/skyloom-launcher/) · [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) · [AppID Review build 0.3.0-appid-review.1](https://github.com/or1etap/skyloom-launcher/releases/tag/v0.3.0-appid-review.1) · [Contact Sky Community](mailto:baijing040430@126.com?subject=Skyloom%20build%20request)

![Skyloom Launcher home screen](./assets/home-greg.png)

## About

Skyloom Launcher is an independent desktop launcher for Minecraft: Java Edition on Windows 10 and Windows 11 (64-bit), built by 苍穹社 (Sky Community).

It turns a modpack into a ready-to-play instance: it reads a pack manifest, downloads the required files to the right places, checks what arrived against expected hashes, and starts the game with the right Java version, memory and window settings. You can keep several instances side by side and tune each one independently.

## Highlights

- **One home for modpacks** — community packs and collections are presented as instances, with illustrated key art for the featured packs.
- **Verified downloads** — manifest-driven file sync with SHA-1/SHA-256 checks, resumable transfers and clean cancellation.
- **Per-instance control** — Java runtime, memory allocation, window size, launch version and instance isolation.
- **Flexible networking** — mirror and proxy selection with CurseForge preferred and community mirrors as fallback.
- **Official Microsoft sign-in** — OAuth 2.0 device-code flow, with official Xbox Live, XSTS and Minecraft services for authentication and profile lookup.
- **Everyday details** — readable logs, tray support, update checks and, in the public build, a launcher updater with SHA-256 verification.

## Microsoft sign-in and privacy

Skyloom uses Microsoft's official OAuth 2.0 device authorization flow. You complete sign-in on Microsoft's own page in your browser, so the launcher never receives your Microsoft password. For Microsoft-account play, the launcher verifies Minecraft: Java Edition entitlement and retrieves your Minecraft profile before launching the game.

Saved sessions are stored locally on your PC and encrypted with Electron `safeStorage` (Windows DPAPI). Skyloom does not operate an account or token-collection backend and does not include advertising or analytics SDKs.

Read the full [Privacy Policy](https://or1etap.github.io/skyloom-launcher/privacy.html) for details on local data, network requests and your choices.

## Download and AppID review

Skyloom Launcher has two separate Windows x64 release channels:

- **Public build 0.2.1** — for general play, with optional local offline profiles, Microsoft sign-in and launcher self-update. It is distributed through Sky Community channels and is not the AppID review build.
- **AppID review build 0.3.0-appid-review.1** — Microsoft accounts only, with no offline profiles and no launcher self-update. It is published as an unsigned [GitHub pre-release](https://github.com/or1etap/skyloom-launcher/releases/tag/v0.3.0-appid-review.1) for AppID review and Microsoft-only testing.

For the public 0.2.1 installer or AppID test notes, email [baijing040430@126.com](mailto:baijing040430@126.com?subject=Skyloom%20build%20request). The public page is at [the repository's GitHub Pages site](https://or1etap.github.io/skyloom-launcher/). You will need an internet connection for sign-in and downloads; public-build updates also require a network connection.

## What this repository contains

This repository publishes the Skyloom Launcher product page; it is separate from the launcher's source tree.

| Path | Purpose |
| --- | --- |
| `index.html` | Public product page: overview, feature list, sign-in explanation, screenshots and clearly separated release channels |
| `privacy.html` | Privacy policy covering both the public and AppID review builds |
| `styles.css` | Shared styles for both pages (responsive, keyboard-focus and reduced-motion aware) |
| `assets/` | App icon, product screenshots and account-page screenshot |
| `DEPLOY.md` | Deployment checklist for maintainers |

## For maintainers

The site is published from the `or1etap/skyloom-launcher` repository root through GitHub Pages. Keep the release-channel wording in `index.html`, `privacy.html`, and the maintainer docs aligned with the builds actually published. Never describe the public 0.2.1 build as the AppID review build: the public build retains offline profiles and the public updater.

The site is plain HTML and CSS, with no build step, JavaScript, cookies or third-party embeddings.

## Contact and legal

Email: [baijing040430@126.com](mailto:baijing040430@126.com)

© 2026 苍穹社 (Sky Community). Minecraft is a trademark of Mojang Synergies AB. Skyloom Launcher is not affiliated with or endorsed by Mojang Studios or Microsoft. Other product and company names are trademarks of their respective owners.
