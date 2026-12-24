<p align="center">
  <img src="icon/birdium-atom-2048.png" alt="Birdium Logo" width="144" />
</p>

<h1 align="center">Birdium</h1>

<p align="center">
  <strong>A fast, lightweight Android browser built with microG integration and desktop-grade extension support.</strong>
</p>

<p align="center">
  <a href="https://github.com/BIRDY141/birdium/releases/latest">
    <img src="https://img.shields.io/github/v/release/BIRDY141/birdium?style=flat-square&label=Release&color=ff3b2e" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-10%2B%20(API%2029%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-blue?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/microG-Supported-4285F4?style=flat-square" alt="microG Supported" />
  <img src="https://img.shields.io/badge/Extensions-Supported-orange?style=flat-square" alt="Extensions Supported" />
</p>

<p align="center">
  <a href="#features">Features</a> &bull;
  <a href="#download--installation">Installation</a> &bull;
  <a href="#adding-google-as-a-search-engine">Add Google Search</a> &bull;
  <a href="#installing-extensions">Extensions</a> &bull;
  <a href="#specifications">Specifications</a> &bull;
  <a href="#faq">FAQ</a>
</p>

---

## Overview

**Birdium** (`com.birdium.browser`) is a modern, lightweight web browser for Android designed around speed, low resource usage, **microG** compatibility, and full **browser extension support**.

Unlike standard mobile browsers that lock out desktop add-ons or rely on heavy background services, Birdium gives you a clean, distraction-free Chromium engine where you can run your favorite extensions and integrate seamlessly with microG.

---

## Features

### 1. Native microG Support
- Designed to work smoothly with **microG Services** instead of requiring proprietary Google Play Services.
- Keeps account integration and compatibility working on devices using microG-based setups without heavy background drain.

### 2. Desktop-Class Extension Support
- Full support for Chromium browser extensions on Android, including Manifest V3 add-ons.
- Install extensions directly or sideload `.crx` and `.zip` packages through `chrome://extensions` Developer Mode.
- Run content blockers, userscript managers, dark-mode tools, password managers, and productivity add-ons right on your phone.

### 3. Lightweight & Responsive
- Stripped of unnecessary telemetry, bloatware, and background wakeups.
- Fast cold starts, smooth tab switching, and minimal memory overhead for everyday browsing.

### 4. Modern Android Packaging
- **Standalone Package (`com.birdium.browser`)**: Installs cleanly alongside Chrome or any other browser without package or data conflicts.
- **16 KB Page-Aligned**: Built and aligned (`zipalign -P 16`) for modern 64-bit Android devices and kernels.
- **Adaptive & Monochrome Icon**: Properly proportioned adaptive launcher icon with themed/monochrome icon support across Android launchers.

---

## Download & Installation

1. Visit the **[Releases](https://github.com/BIRDY141/birdium/releases)** page and download `Birdium.apk` from the latest release ([**v1.12**](https://github.com/BIRDY141/birdium/releases/tag/v1.12)).
2. On your Android device, open your file manager or browser downloads and tap **`Birdium.apk`**.
3. If prompted, enable **Install unknown apps** for your browser or file manager.
4. Tap **Install** and launch **Birdium**.
5. *(Optional)* If you want account sign-in via **microG**, make sure microG Services (`GmsCore`) is installed and configured on your device prior to signing in.

---

## Guides & Configuration

### Adding Google as a Search Engine

If you want to use **Google** as your default address-bar search engine, you can add it directly in Birdium's settings in less than a minute:

1. Open **Birdium** and tap the **three-dot menu (`⋮`)** in the top-right corner.
2. Go to:
   > **Settings** → **Search engine** → **Manage search engines and site search**
3. Under **Site search**, tap **Add site** (or **Add**).
4. Fill in the fields with the exact values below:

   | Field | Value |
   | :--- | :--- |
   | **Name** | `Google` |
   | **Shortcut** | `google.com` |
   | **URL** | `https://www.google.com/search?q=%s` |

5. Tap **Save**.
6. Find **Google** in your site search list, tap the **three dots (`⋮`)** next to it, and select **Make default**.

---

### Installing Extensions

Birdium lets you manage extensions just like a desktop Chromium browser:

1. Tap the **three-dot menu (`⋮`)** → **Extensions** *(or type `chrome://extensions` into the address bar)*.
2. **To install from a `.crx` or `.zip` file**:
   - Toggle **Developer mode** on in the top-right corner.
   - Tap **Load** / **+ (from .crx/.zip/.user.js)** and pick your extension package from device storage.
3. Toggle extensions on/off or tap **Details** to configure site permissions and extension options.

---

## Specifications

| Property | Details |
| :--- | :--- |
| **App Name** | Birdium |
| **Package Name** | `com.birdium.browser` |
| **Latest Release** | [`v1.12`](https://github.com/BIRDY141/birdium/releases/tag/v1.12) |
| **Architecture (ABI)** | `arm64-v8a` (64-bit ARM) |
| **Minimum Android Version** | Android 10+ (API 29) |
| **Memory Page Alignment** | 16 KB aligned |
| **APK Signing** | APK Signature Scheme v1 / v2 / v3 |

---

## FAQ

<details>
<summary><strong>Can I install Birdium alongside Google Chrome or other Chromium browsers?</strong></summary>
<br />
Yes. Birdium uses its own package identifier (<code>com.birdium.browser</code>), so it installs independently and keeps its own profile, extensions, and site data without interfering with any other browser on your phone.
</details>

<details>
<summary><strong>Do I have to install microG to use Birdium?</strong></summary>
<br />
No. Birdium works out of the box as a fast, standalone browser without microG. Installing microG is completely optional and only needed if you want microG-backed account integration.
</details>

<details>
<summary><strong>Which Android devices are supported?</strong></summary>
<br />
Any 64-bit ARM (<code>arm64-v8a</code>) Android phone or tablet running <strong>Android 10 or newer</strong>.
</details>

---

## Acknowledgements

Built on [ungoogled-software/ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium).
