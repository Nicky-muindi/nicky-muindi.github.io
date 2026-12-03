<div align="center">

# 🎬 MovieBox-BLC : Movies & TV Shows

### Movies & TV Shows — Android App

A modern, feature-rich Android application built with Jetpack Compose for discovering trending movies, TV series, cast details, streaming availability, and trailers.

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-28%20(Android%209.0%2B)-F4B400)](https://developer.android.com/about/dashboards)
[![License](https://img.shields.io/badge/License-MIT-22C55E)](LICENSE)

[**🌐 Website**](https://nicky-muindi.github.io/moviebox-blc/index.html) · [**🔒 Privacy Policy**](https://nicky-muindi.github.io/moviebox-blc/privacy-policy.html) · [**📜 ads.txt**](https://nicky-muindi.github.io/moviebox-blc/ads.txt) · [**📧 Support**](mailto:nicholasmuindi25@gmail.com)

</div>

---

## 📖 About

**MovieBox BLC** is a clean, dark-themed Android app for exploring the world of movies and TV shows. Built entirely with **Jetpack Compose** and **Material 3**, it delivers a smooth, modern experience for discovering trending content, checking where to watch, watching trailers, and saving favorites — all without requiring an account.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🎬 | **Trending & Discovery** | Explore trending media this week, popular movies, upcoming releases, and top TV series. |
| 🔍 | **Advanced Search** | Instant search across movies and TV shows, sorted by relevance and rating. |
| 📄 | **Detailed Views** | Immersive backdrop banners, ratings, release years, overviews, and top cast credits. |
| ▶️ | **Trailer Integration** | One-tap launch to official YouTube trailers. |
| 📺 | **Where to Watch** | Check and open direct links to Netflix, Prime Video, Disney+, Hulu, Max, Apple TV, and more. |
| 🔖 | **Local Watchlist** | Save and manage favorites locally using SharedPreferences — no account needed. |
| 🎨 | **Modern UI/UX** | Fully Jetpack Compose, Material 3, sleek dark theme (`#0F1014`). |
| 💰 | **Monetization Ready** | Google AdMob integration: Banner, Interstitial, App Open, and Native ads. |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **UI** | [Jetpack Compose](https://developer.android.com/jetpack/compose) · Material 3 |
| **Language** | [Kotlin](https://kotlinlang.org) 2.2.10 |
| **Async** | Coroutines · Flow |
| **Networking** | [OkHttp](https://square.github.io/okhttp/) · `org.json` |
| **Images** | [Coil Compose](https://github.com/coil-kt/coil) |
| **Ads** | [Google Mobile Ads SDK (AdMob)](https://developers.google.com/admob) |
| **Architecture** | Declarative UI · State-driven composables |
| **Min SDK** | 28 (Android 9.0) |
| **Compile SDK** | 37 |

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** — Koala / Jellyfish or newer
- **JDK 17**
- **Android SDK 37** (compile) · **Min SDK 28**

### Build & Run

```bash
# 1. Clone
git clone https://github.com/nicky-muindi/moviebox-blc.git
cd moviebox-blc

# 2. Open in Android Studio
# File → Open → select the project folder

# 3. Sync Gradle, then run the :app module
./gradlew :app:assembleDebug
