# PicFinder Pro

<p align="center">
  <a href="https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest">
    <img src="https://img.shields.io/badge/Download%20Latest%20Version-v4.1.0-38BDF8?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest Version" />
  </a>
</p>

<p align="center">
  <strong><a href="https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest">➡️ Download Latest Version (PicFinder Pro v4.1.0 APK)</a></strong>
</p>

---

**PicFinder Pro** is an ultra-fast, flagship **Liquid Glass** image discovery, Collections Vault, and batch HD download app for Android by **Astra Studios**. Built around a luminous **Dark Obsidian Frost + Electric Ice Blue/Cyan** aesthetic with crisp **Inter** typography, smart **1080p / 2K / 4K** search & batch downloads, sub-second image loading, and live **2-minute in-app + 15-minute background** verified updates.

> **Official Releases Only • Closed Source:** This repository hosts official signed APK releases of **PicFinder Pro** only. Source code and private assets are **not** published. All rights reserved by **Astra Studios**.

---

## App Details

| Detail | Value |
| :--- | :--- |
| **App Name** | PicFinder Pro |
| **Latest Version** | `v4.1.0` (`versionCode 278`) |
| **Package ID** | `com.picfinder.pro` |
| **Platform** | Android `7.0+` (API 24 – API 37) |
| **APK Size** | `~10.1 MB` (`10,612,736` bytes) |
| **Developer / Brand** | Astra Studios |
| **APK SHA-256** | `7c258a518930f2bf53d7cc6cf780b89f7c21bf617b25d76f5bfbfb6f15d51a26` |

---

## Key Features

- **Supercharged Electric Liquid Glass UI** — Higher-refresh glowing ambient backdrop with vibrant Ice Blue, Cyan, Cobalt, and Violet orbs, twinkling bokeh motes, crystalline top sheen, taller glowing search pill, brighter frosted Settings cards, and a sleek new **PicFinder Pro** globe-lens icon.
- **Floating Collapsible Liquid Glass Quick-Dock** — Instant pill dock for **Vault**, **Batch** (with live captured image count), **1080p / 2K / 4K** toggle, and live **Update** pulse badge. Collapses cleanly into a glowing bubble and auto-hides whenever the keyboard opens.
- **Collections / Favorites Vault & Batch Grabber (10–50 Images)** —
  - Automatically captures live search results so you can batch-select **10, 25, 50, or All** images at once.
  - Downloads in parallel (6 threads) in **1080p Full HD**, **2K QHD**, or **4K Ultra HD** directly to Gallery folders under `Pictures/PicFinder Pro/<Folder>/`.
  - Organize favorites inside custom Glass folders (**Wallpapers**, **References**, **Ideas**, plus create/delete custom folders) with one-tap **Download HD**, **Set Wallpaper**, **Share Link**, and **Move Folder**.
- **Sub-Second Turbo Image Engine** — Removes debug HTTP logging overhead, boosts concurrent HTTP/2 networking (64 max / 24 per host, 32 keep-alive connections), expands disk cache (`64 MB – 384 MB`), pre-warms image CDN DNS at launch, and adds a 120-bitmap in-memory + disk thumbnail cache.
- **Dual Auto-Updater (2-Min Live + 15-Min Background Heads-Up Alerts)** —
  - Checks GitHub Releases every **2 minutes** while open (zero API quota usage).
  - Lightweight **WorkManager** background job checks every **15 minutes** even when the app is closed and triggers a top **heads-up notification** with **SHA-256** verification before install.
- **1080p / 2K / 4K HD Engine** — Defaults automatically to **1080p Full HD (`2MP+`)**; switch anytime via the Quick-Dock or **Settings → Image Quality** (`2K QHD` / `4K Ultra HD`).
- **In-App Privacy Policy Board & Inter Typography** — Bundled **Inter** & **Inter Display** fonts, scrollable in-app Liquid Glass Privacy Policy, and no open-source license clutter.
- **Reverse Image & Visual Lens Search** — Keyword, image file, URL, and camera search with full filters, history, wallpaper setter, and offline folders.

---

## What's New in `v4.1.0`

- **Exact Branding & New App Icon** — Renamed to **PicFinder Pro** with the new custom globe + lens **Pro** icon across all launcher densities
- **Upgraded Electric Liquid Glass UI** — Richer ~36fps ambient backdrop with twinkling motes, brighter `58dp` glowing search pill, elevated Settings cards, and a floating collapsible **Quick-Dock**
- **Collections Vault + Batch Multi-Select Download** — Save and parallel-download **10–50** images at once in **1080p / 2K / 4K** into custom Glass folders (`Wallpapers`, `References`, `Ideas`, + custom)
- **15-Min Background Heads-Up Update Alerts** — Lightweight `WorkManager` job sends top heads-up notifications even when the app is closed (alongside the 2-min live checker)
- **Turbo Sub-Second Image Loading** — Stripped `HttpLoggingInterceptor`, raised OkHttp concurrency (`64 / 24` per host), 32-socket keep-alive pool, CDN DNS warmup, expanded `64–384 MB` Coil disk cache, and memory/disk thumbnail cache

---

## How to Install

1. Tap **[Download Latest Version](https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest)** above.
2. Download **`PicFinder_Pro_v4.1.0.apk`**.
3. Open the APK (installs directly over `v4.0.0` keeping your local history & data; allow *Install from this source* if prompted).
4. Future releases will alert you automatically via top heads-up notifications (every 15 min in background) and inside the app (every 2 min when active).
