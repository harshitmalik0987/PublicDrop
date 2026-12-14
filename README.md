<div align="center">

<img src="assets/icon.png" alt="PublicDROP logo" width="110" />

# PublicDROP for Android

**Movies, Web Series, Anime, Cartoons & Live Sports — free, with a built-in ad blocker.**

[![Platform](https://img.shields.io/badge/platform-Android%207.0%2B-3DDC84?logo=android&logoColor=white)](#-requirements)
[![Version](https://img.shields.io/badge/version-2.4-E50914)](#-whats-new)
[![Kotlin](https://img.shields.io/badge/built%20with-Kotlin-7F52FF?logo=kotlin&logoColor=white)](#-tech-stack)
[![Ads](https://img.shields.io/badge/ads-blocked-brightgreen)](#-built-in-ad-blocker)
[![Permissions](https://img.shields.io/badge/permissions-internet%20only-blue)](#-privacy--permissions)
[![Website](https://img.shields.io/badge/website-publicdrop.in-0b0b0f)](https://publicdrop.in)

[🌐 Website](https://publicdrop.in) · [⬇️ Install](#-install) · [✨ Features](#-features) · [🛡️ Ad blocker](#-built-in-ad-blocker) · [🔒 Privacy](#-privacy--permissions) · [💬 Telegram](https://t.me/PublicDROPflix)

<br />

<img src="assets/banner.jpg" alt="PublicDROP — Movies, Web Series, Anime & Live Sports. Watch free at publicdrop.in" width="820" />

</div>

---

## 📖 About

**PublicDROP** is a free streaming-discovery platform at **[publicdrop.in](https://publicdrop.in)** made for viewers in India and around the world. This repository contains the **official Android app**: a fast, lightweight wrapper around the site with a powerful **built-in ad, tracker and popup blocker**, so you get a clean viewing experience without installing a separate blocker or browser.

- 🎬 Browse thousands of titles with posters, ratings, cast, genres and episode lists
- 🌍 Hindi and other language audio where available
- 💸 No subscription and no payment
- 📱 Small install, only two Android permissions

<div align="center">
<img src="assets/site-navigation.png" alt="PublicDROP navigation bar: Home, Movies, Series, Anime, Cartoons, Sports, Explore, My List" width="900" />
<br />
<sub>The PublicDROP site, as it appears inside the app.</sub>
</div>

---

## ✨ Features

### 🎞️ What you can watch

| Section | What's inside |
|---|---|
| **🎬 Movies** | Hollywood, Bollywood, regional and dubbed movies |
| **📺 Web Series** | TV shows and web series with full season and episode lists |
| **🍥 Anime** | Anime series and movies, with sub and dub where available |
| **🧸 Cartoons** | Cartoons and kids' shows |
| **🏆 Live Sports** | Live and upcoming sports |
| **🔎 Explore & Search** | Trending and popular picks, genre browsing, instant search |
| **❤️ My List** | Save favourites and come back to them later |

Every title page shows the story, year, cast, rating and genres. You can pick from **multiple streaming servers** and choose audio language **where available**.

### 📱 App experience

| | Feature | Details |
|---|---|---|
| 🛡️ | **Built-in ad blocker** | Blocks ads, trackers and popups before they load (see below) |
| 🚫 | **Popup & redirect protection** | New windows and ad redirects of the whole page are blocked |
| 🔓 | **Start watching without signing up** | Browse and watch as a guest. Free sign-in is optional (see [Login](#-login)) |
| 📴 | **Auto-reconnect** | If your internet drops, a "No connection" screen shows and the site reloads by itself when you're back online |
| 🎥 | **Fullscreen landscape player** | Stays in portrait while browsing, turns landscape only when the video goes fullscreen |
| 🪟 | **Picture-in-Picture** | Press Home while a video is fullscreen to keep watching in a floating window |
| ⚡ | **Fast start** | Page loads first; filter lists and update checks run in the background |
| 🔗 | **Share links open in the app** | `publicdrop.in/share/movie/…` and `/share/tv/…` links open straight in PublicDROP |
| 📤 | **Native share sheet** | Share any title with friends using Android's share menu |
| 🎨 | **Adaptive icon & splash screen** | Modern Android look, dark theme |
| ↩️ | **Double-back to exit** | No accidental exits |
| 🔔 | **In-app update prompts** | Get notified when a new version is available |

---

## 🛡️ Built-in ad blocker

Every request the app makes, **including requests inside video-player frames**, is checked against the same kind of public filter lists that popular blockers use:

| List | Purpose |
|---|---|
| EasyList | Ads |
| EasyPrivacy | Trackers |
| uBlock Origin filters, badware, privacy and unbreak | Ads, malware domains, privacy, site fixes |
| Peter Lowe's Ad Server List | Ad and tracker hosts |
| Brave Unbreak | Fixes for sites broken by blocking |

**How it behaves**

- ✅ A small built-in list protects you **instantly** on first launch. The full lists download in the background and **refresh every 3 days** (not on mobile data).
- ✅ Blocked requests get a valid **empty reply** (empty script, 1px image, blank frame), so players and pages never see a failed request and keep working.
- ✅ Video, audio and subtitle files are **never blocked**, so playback is not affected.
- ✅ Shows no counters or "popup blocked" messages. It stays out of your way.
- ✅ Hides "ad blocker detected" walls that some player pages show.
- 🛠️ **Shield panel**: long-press the app icon → **Shield** for stats, an **Ad blocker ON/OFF** switch, list update, reload, clear cache and open in browser.

> **Honest note:** the engine handles the network rules that matter most (host and path rules, exceptions, third-party). It is not Brave's full engine, so a few exotic rules (regex, `domain=`, scriptlets, cosmetic hiding) are skipped. A rare ad may still get through.

---

## 🔓 Login

- **No account is needed to start.** Open the app and browse or watch as a guest.
- A free account (email sign-in) lets you sync favourites and your list across devices.
- The site owner can change guest rules from the admin panel, for example by setting a free watch-time limit for guests, so a free sign-in may be asked for later.
- **Google sign-in** can be refused inside any Android WebView (`disallowed_useragent`). Use **email sign-in** in the app.

---

## 🔒 Privacy & permissions

**Only two Android permissions.** No contacts, location, camera, microphone, storage, SMS or phone access.

| Permission | Why |
|---|---|
| `INTERNET` | Load the site and streams |
| `ACCESS_NETWORK_STATE` | Detect when you're offline so the app can reconnect |

**Safe by design**

- 🚫 No JavaScript bridge between web pages and the app
- 🚫 No file access
- ✅ Google Safe Browsing enabled
- ✅ Bad TLS certificates are rejected
- ✅ Backups off (`allowBackup=false`)
- ✅ No advertising SDKs, no ad network, and ad/tracker requests are blocked

**What is sent (kept small and anonymous)**

- On app open, the app sends the PublicDROP server a **random install ID, app version, Android version and phone model**. It has no name, email or phone number, and it is not linked to your account. It is used to count installs and to decide when to show update prompts.
- The website itself uses basic **site analytics and a device report** (browser, OS, screen, language, timezone) to keep the service healthy and to fix errors.
- Third-party **player servers** are run by other parties and have their own policies.

---

## ⬇️ Install

> **Requirements:** Android 7.0 (API 24) or newer · internet connection

1. **Download** the latest `.apk` from the **[Releases](../../releases)** page.
2. Open the file on your phone. If asked, allow **Install unknown apps** for your browser or file manager.
3. Tap **Install**, then open **PublicDrop**.

**Updating:** install the new APK over the old one. Releases are signed with the same key, so your data stays.

<details>
<summary><b>⚠️ Play Protect shows a warning?</b></summary>

<br />

Android and Google Play Protect can warn about apps from developers they don't know yet. This is common for apps shared outside the Play Store. It does not mean the app is harmful. You can tap **More details → Install anyway**. The app asks for internet access only and has no JavaScript bridge or file access.

</details>

---

## 🛠️ Build it yourself

### Option A: GitHub Actions (no Android Studio needed)

1. Create a free GitHub account and a new repository.
2. Upload everything in this folder (keep the `.github` folder).
3. Go to **Actions → Build APK → Run workflow**.
4. After about 4 minutes, open the finished run → **Artifacts** → download **PublicDROP-apk**, unzip it and install the `.apk`.

### Option B: Locally

```bash
# Requires JDK 17 and Gradle 8.7
gradle :app:assembleRelease
# APK: app/build/outputs/apk/release/
```

### Keep one permanent signing key

Updating with a different key forces users to uninstall first. To keep one key forever, create a keystore once and add these as **repository secrets**:

| Secret | Value |
|---|---|
| `PD_KEYSTORE_B64` | Base64 of your `.jks` file |
| `PD_KS_PASS` | Keystore password (the key alias must be `pd`) |

> 🔐 Keep the keystore and its password private. Never commit them. Back them up: if you lose the key, every user must reinstall.

---

## 🧱 Tech stack

| | |
|---|---|
| **Language** | Kotlin |
| **UI** | Android WebView with AndroidX (`core-ktx`, `appcompat`, `webkit`, `core-splashscreen`) |
| **Min / Target SDK** | 24 / 34 |
| **Build** | Gradle 8.7, JDK 17, GitHub Actions |
| **Blocker** | Custom filter engine (`FilterEngine.kt`, `AdBlocker.kt`, `ListUpdater.kt`) |
| **Website** | Single-page web app (PWA ready), movie data from [TMDB](https://www.themoviedb.org) |

```text
app/src/main/
├── java/app/publicdrop/android/
│   ├── MainActivity.kt     # WebView, player, PiP, rotation, splash, shortcuts
│   ├── AdBlocker.kt        # Request checks, never-block list
│   ├── FilterEngine.kt     # Fast filter-list matching
│   ├── ListUpdater.kt      # Downloads and refreshes filter lists
│   └── AppUpdater.kt       # Update prompts and anonymous install ping
├── assets/seed.txt         # Instant built-in blocking rules
└── AndroidManifest.xml     # Internet + network-state only
```

---

## 🆕 What's new

**v2.4**
- Portrait lock while browsing; the player turns landscape only in fullscreen and flips back cleanly
- Faster start: the page loads first, lists and update checks wait in the background
- Faster blocking: instant built-in list, smaller pre-filtered stored lists, quicker parsing

**v2.3**
- Update popups: one-time, every time, or forced
- Share links open inside the app (verified App Links)
- Adaptive icon, native share sheet, double-back to exit

**v2.0**
- Quiet blocking with valid empty replies, Shield panel, loading bar, splash screen
- Fullscreen landscape video, Picture-in-Picture, auto-reconnect

---

## ❓ FAQ

<details>
<summary><b>Is it really ad-free?</b></summary>
<br />
The app blocks ads, trackers and popups using the public filter lists above, and it works very well. No blocker is perfect, so a rare ad can slip through. You can check the Shield panel to see the blocker status.
</details>

<details>
<summary><b>A video won't play. What do I do?</b></summary>
<br />
Try another streaming server on the title page. You can also open <b>Shield</b> and switch the ad blocker off briefly to test whether blocking is the cause, then reload.
</details>

<details>
<summary><b>Does PublicDROP host the videos?</b></summary>
<br />
No. PublicDROP shows titles and information from TMDB and links to third-party streaming servers. See the disclaimer below.
</details>

<details>
<summary><b>Can I use it on iPhone?</b></summary>
<br />
This is an Android app. On iPhone, open <a href="https://publicdrop.in">publicdrop.in</a> in Safari and use <b>Share → Add to Home Screen</b> to install the web version.
</details>

---

## ⚖️ Disclaimer

PublicDROP **does not host, upload or store any video files.** Titles, posters and metadata come from [TMDB](https://www.themoviedb.org), and playback is provided by independent third-party servers that PublicDROP does not control. This product uses the TMDB API but is not endorsed or certified by TMDB. If you are a copyright owner and want a link removed, please contact us through the community channel below. You are responsible for following the laws of your country.

---

## 💬 Community & support

- 🌐 Website: **[publicdrop.in](https://publicdrop.in)**
- 💬 Telegram: **[t.me/PublicDROPflix](https://t.me/PublicDROPflix)**
- 🐞 Found a bug? Open an **[issue](../../issues)** with your Android version, phone model and what happened.

<div align="center">

<br />

**If you like PublicDROP, give the repo a ⭐ and share it with friends.**

<sub>Made with ❤️ for movie lovers.</sub>

</div>
