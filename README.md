# MyBbook
<div align="center">

# MyBbook

**Offline-First, Zero-Bloat Android E-Book & Manga Reader**  
*Powered by **Mysivate Elite V5 (C++17 NDK)** · Built for Speed, Clarity & OLED Perfection*

[![Latest Release](https://img.shields.io/github/v/release/Tshusui/MyBbook?style=for-the-badge&color=7C4DFF&label=Release)](https://github.com/Tshusui/MyBbook/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9335)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Tshusui/MyBbook/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-Mysivate%20Elite%20V5%20(C%2B%2B17)-111118?style=for-the-badge)](#architecture)
[![Privacy](https://img.shields.io/badge/Offline--First-Zero%20Ads%20%C2%B7%20Zero%20Telemetry-00BFA5?style=for-the-badge)](#privacy--distribution)

[**Download Latest APK**](https://github.com/Tshusui/MyBbook/releases/latest) · [**Official Website**](https://tshusui.github.io/) · [**Report an Issue**](https://github.com/Tshusui/MyBbook/issues)

</div>

---

## Preview

<p align="center">
  <img src="screenshots/library.png" width="31%" alt="MyBbook Library Grid with Dynamic Material You 3" />
  <img src="screenshots/reader.png" width="31%" alt="MyBbook Reading Experience" />
  <img src="screenshots/settings.png" width="31%" alt="MyBbook Flat Settings Panel" />
</p>

---

## Why MyBbook?

Most Android readers force a trade-off: bloated engines trapped in decade-old UIs, or minimalist apps that choke on large comics, PDFs, and multi-format libraries. **MyBbook** eliminates that compromise by pairing a **C++17 NDK native core** with a distraction-free **Jetpack Compose + Material You 3** interface.

- **Dynamic Material You 3 from Book Covers:** Pure Kotlin tonal palette engine extracts accent colors directly from your active or last-read book cover, smoothly tinting the entire UI while preserving a true `#000000` OLED reading canvas.
- **Zero-Clutter Modern Controls:** Pill & circular control language, flattened single-plane Settings panel (no nested menus), bottom-anchored Bookmark button for effortless one-handed reading, and full Landscape 2-column support.
- **Smart Local Full-Text Search:** Built-in SQLite indexing (`FTS5` with automatic safe fallback) for instant offline keyword lookup and exact position jumping across chapters.
- **Custom Typography:** Import any `.ttf` or `.otf` font directly from device storage alongside full-width horizontal sliders for font size, margins, line spacing, and screen brightness.
- **Natural Reading Controls:** Smooth Slide, Fade, and Page-Turn animations, double-tap & pinch-to-zoom without gesture conflicts, tap zones, and optional **Tilt-to-Turn** via hardware gyroscope/accelerometer.
- **Built for Massive Offline Libraries:** Supports SAF single-file import, recursive folder scanning, and multi-volume storage discovery without needlessly duplicating large archives into internal storage.

---

## Supported Formats

| Category | Formats | Notes |
| :--- | :--- | :--- |
| **E-Books & Reflowable** | `EPUB 2/3`, `MOBI`, `AZW3`, `FB2`, `TXT`, `MD`, `HTML` | Dynamic repagination, TOC navigation, custom fonts & cover extraction |
| **Comics & Manga** | `CBZ`, `CBR`, `CB7`, `CBT` | Natural page sorting, memory-safe downscaled decoding & LRU caching |
| **Fixed-Layout Docs** | `PDF`, `DjVu` | Hardware-friendly rendering with OLED, Dark & Sepia color filters |

*(Note: DRM-protected files are detected early and intentionally not bypassed.)*

---

## Architecture

- **Core Engine:** `Mysivate Elite V5` (`C++17 NDK`, `arm64-v8a` & `armeabi-v7a`, 16 KB memory page-size ready)
- **UI Layer:** 100% Kotlin & Jetpack Compose (Edge-to-Edge, Material 3)
- **Storage & Search:** Local SQLite FTS index + lightweight offline persistence
- **Performance Target:** Smooth 60–120 Hz reading and low RAM footprint on mid-range Android devices

---

## Privacy & Distribution

- **100% Offline-First:** Your books, notes, bookmarks, and reading progress stay strictly on your device.
- **Zero Ads · Zero Tracking · Zero Cloud Accounts:** No analytics SDKs, no telemetry, no forced sign-ins.
- **Distribution:** MyBbook is a **closed-source** Android application published officially via [GitHub Releases](https://github.com/Tshusui/MyBbook/releases/latest) and [tshusui.github.io](https://tshusui.github.io/).

---

## Mysivate Ecosystem

Part of the **Mysivate by Tshusui** indie software ecosystem:

- **[MyBbook](https://github.com/Tshusui/MyBbook)** — Offline multi-format e-book & manga reader (`Mysivate Elite V5`)
- **[tsusuicide](https://tshusui.github.io/)** — Offline Hi-Res & Bit-Perfect audio player (`Mysivate Core v5`)
- **[tsuvio](https://tshusui.github.io/)** — Offline media & video suite (`Mysivate Hybrid Core V5`)
- **[tsuspek](https://tshusui.github.io/)** — Audio spectrogram analyzer
- **[tsurose](https://tshusui.github.io/)** — Lightweight browser

---

<div align="center">
Developed by <a href="https://www.instagram.com/tshusui_/"><b>Tshusui</b></a> · © 2026 Tshusui. All rights reserved.
</div>
