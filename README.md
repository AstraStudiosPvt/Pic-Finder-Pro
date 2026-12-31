# PicFinder Pro

<p align="center">
  <a href="https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest">
    <img src="https://img.shields.io/badge/Download%20Latest%20Version-v4.6.0-38BDF8?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest Version" />
  </a>
</p>

<p align="center">
  <strong><a href="https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest">➡️ Download Latest Version (PicFinder Pro v4.6.0 APK)</a></strong>
</p>

---

**PicFinder Pro** is a minimalist, ultra-fast **iPhone-Style Crystal White Liquid Glass** image discovery, Vault & Batch HD app for Android by **Astra Studios**. Features **silky 60fps cubic-ease-out animated Gaussian blur crossfades** (`280ms` in / `250ms` out) across **Search**, **3-Line Drawer**, **Settings**, **Wallpaper Studio**, **Vault & Batch HD**, **Image Quality**, **Privacy Policy**, and every popup — with zero hard pops or flashes.

> **Official Releases Only • Closed Source:** This repository hosts official signed APK releases of **PicFinder Pro** only. Source code and private assets are **not** published. All rights reserved by **Astra Studios**.

---

## App Details

| Detail | Value |
| :--- | :--- |
| **App Name** | PicFinder Pro |
| **Latest Version** | `v4.6.0` (`versionCode 284`) |
| **Package ID** | `com.picfinder.pro` |
| **Platform** | Android `7.0+` (API 24 – API 37) |
| **APK Size** | `~10.1 MB` (`10,629,120` bytes) |
| **Developer / Brand** | Astra Studios |
| **APK SHA-256** | `dd925b06d69bf8a019923185d1f45e466070bf601e7500de4f502264ccd166f1` |

---

## What's New in `v4.6.0`

- **Silky 60fps Animated Blur Crossfade (No More Hard Pop)** — Upgraded the wallpaper engine to dual stacked `ImageView` layers (sharp base + pre-bound `~55dp` Gaussian blur overlay) with smooth **cubic ease-out** alpha interpolation (`280ms` in / `250ms` out) and `sBoundHome`/`sBoundHeavy` caching for zero-jank crossfades
- **Smooth Animated Modal Card Scale + Fade** — Every dialog (**Wallpaper**, **Vault & Batch HD**, **Image Quality**, **Privacy Policy**, **Update Board**) smoothly fades and scales (`0.93f → 1f`) in sync with the animated `0px → 96px` `RenderEffect` blur behind it
- **Smooth Top-Right `Wallpaper` Pill Fade & Scale** — Gracefully fades and shrinks out when opening Search, Drawer, Settings, or popups — zero flicker
- **Nested Dialog Debounce (`70ms`)** — Switching between blur chips or Vault sub-dialogs stays seamlessly blurred with zero 1-frame flash
- **Preserved `v4.5.0` Turbo Core** — Universal Gaussian blur across ALL Android `7–16` phones, crisp `1080p` default (JPEG `98%` + gentle clarity sharpen) / `4K Ultra HD`, OkHttp `96/32/48` + `10`-thread thumbnail pre-warming, clean obsidian default canvas, empty bottom, decluttered 6-row Settings, and `FileProvider.c` auto-installer fix

---

## How to Install

1. Tap **[Download Latest Version](https://github.com/AstraStudiosPvt/Pic-Finder-Pro/releases/latest)** above.
2. Download **`PicFinder_Pro_v4.6.0.apk`**.
3. Open the APK to install *(from `v4.2.1+` onward, in-app updates launch the Android installer automatically right after SHA-256 verification).*
