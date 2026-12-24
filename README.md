<div align="center">

# Hibiki 響

**Music, the way it should sound.**

A sleek, modern, open-source music player for Android — no ads, no tracking, no data collection.

[![Latest release](https://img.shields.io/github/v/release/zephyrenf/Hibiki?label=release&color=111827)](https://github.com/zephyrenf/Hibiki/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-111827)](LICENSE)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-111827)](https://github.com/zephyrenf/Hibiki/releases/latest)
[![Website](https://img.shields.io/badge/website-zephyrenf.github.io%2FHibiki-111827)](https://zephyrenf.github.io/Hibiki/)

[**Download**](https://github.com/zephyrenf/Hibiki/releases/latest) ·
[**Website**](https://zephyrenf.github.io/Hibiki/) ·
[**Changelog**](https://zephyrenf.github.io/Hibiki/changelog.html) ·
[**Privacy**](https://zephyrenf.github.io/Hibiki/privacy.html)

</div>

---

## Download

Get the latest build from [**GitHub Releases**](https://github.com/zephyrenf/Hibiki/releases/latest):

| Build | Who it's for |
|---|---|
| **arm64** (`app-arm64-foss-release.apk`) | Almost every modern Android phone — **recommended** |
| **Universal** (`app-universal-foss-release.apk`) | Older or unusual devices; larger file |

Requires **Android 7.0 (API 24)** or newer. Hibiki checks GitHub Releases for updates, so you always get the newest version from inside the app.

## Features

- **Streaming playback** with a fast, modern player and queue
- **Synced lyrics** that follow the song line by line
- **Studio equalizer** with fine-grained sound control
- **Offline downloads** for listening without a connection
- **Modules / extensions** to extend what the app can do
- **Material You** design that adapts to your wallpaper and theme
- **Android Auto** support for the car
- **Private by design** — no ads, no tracking, your library stays on your device
- **Open source** under GPL-3.0

## Screenshots

<div align="center">

<img src="docs/assets/screenshots/home.jpg" alt="Hibiki home screen" width="180">
<img src="docs/assets/screenshots/player.jpg" alt="Hibiki player screen" width="180">
<img src="docs/assets/screenshots/lyrics.jpg" alt="Hibiki synced lyrics screen" width="180">
<img src="docs/assets/screenshots/equalizer.jpg" alt="Hibiki equalizer screen" width="180">

<img src="docs/assets/screenshots/search.jpg" alt="Hibiki search screen" width="180">
<img src="docs/assets/screenshots/modules.jpg" alt="Hibiki module manager screen" width="180">

</div>

## Build from source

Requirements: **JDK 21** and the Android SDK.

```bash
git clone https://github.com/zephyrenf/Hibiki.git
cd Hibiki

# arm64 release build (recommended)
./gradlew :app:assembleArm64FossRelease

# universal release build
./gradlew :app:assembleUniversalFossRelease
```

The APK is written to `app/build/outputs/apk/`. For a quick debug build, use `:app:assembleArm64FossDebug`.

## Contributing

Issues and pull requests are welcome.

- Found a bug? [Open an issue](https://github.com/zephyrenf/Hibiki/issues) with your Android version, Hibiki version, and steps to reproduce it.
- Sending a pull request? Keep changes focused, match the existing code style, and make sure the app still builds.

## Support

Hibiki is built and maintained by [zephyrenf](https://github.com/zephyrenf).

- [Instagram](https://instagram.com/levi.eclipsed)
- [Instagram](https://instagram.com/zephyrenf)
- [Buy Me a Coffee](https://buymeacoffee.com/levihimanshu)

## License

Hibiki is free and open-source software licensed under the [GNU General Public License v3.0](LICENSE).

Hibiki is a modified version of Mochy Music by realidkroo and contributors; see [NOTICE](NOTICE) for copyright and third-party notices.
