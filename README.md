<div align="center">

<img src="assets/logo/logo-mark.svg" width="96" alt="AaryanTube logo" />

# AaryanTube

**The YouTube Music catalog and your own library in a fast, native Android app.**<br/>
A rebranded, Android-focused build of [ShadeTube](https://github.com/shadesofdeath/ShadeTube), written in C++.

[![Android](https://img.shields.io/badge/Android-10%2B%20arm64-DDFF47?style=flat-square&labelColor=0F0D0B)](#-android)
[![License](https://img.shields.io/badge/license-BSD--4--Clause-DDFF47?style=flat-square&labelColor=0F0D0B)](LICENSE)

[**Releases**](https://github.com/aaryaninvincible/AaryanTube/releases) ·
[**Build from source**](#-build-from-source) ·
[**Upstream ShadeTube**](https://github.com/shadesofdeath/ShadeTube)

</div>

---

AaryanTube browses YouTube Music or the open MusicBrainz catalog without an account, keeps your library on your
phone and plays every song from its matching YouTube recording. It is the same native C++ app as ShadeTube with an
Android-native shell: adaptive launcher icon (with a themed monochrome layer), Android 12+ splash screen, edge-to-edge
transparent system bars, a media notification with its own icon and accent colour, and Android's system file picker.

## ✨ Highlights

- **Open catalog** — YouTube Music by default (search, albums, artists, playlists, moods, home feed) or MusicBrainz.
- **Your library on the phone** — playlists, Liked Songs, saved albums and followed artists, kept on the device.
- **Import your Spotify library** — pick `my_spotify_data.zip` from Spotify's *Account → Privacy → Download your
  data* export: liked songs, playlists, saved albums and followed artists are matched on YouTube Music and added to
  your library. Songs that don't match are kept by name. Nothing is sent to Spotify.
- **Offline downloads, synced lyrics (LRCLIB), SponsorBlock, equalizer, BPM/key analysis, listening stats, podcasts,
  internet radio, audiobooks and local files** — the full ShadeTube feature set.
- **Private** — no telemetry and no accounts of ours.

## 📱 Android

Requires Android 10 or newer on a 64-bit ARM phone.

1. Open the [latest release](https://github.com/aaryaninvincible/AaryanTube/releases/latest).
2. Download **`AaryanTube-<version>-android.apk`** (the release also lists its `.sha256`).
3. Open the APK on the phone and allow installs from your browser or file manager when Android asks.

The in-app updater checks this repository's releases and installs new versions in place, signed with the same key.
Because updates need an APK signed with the key the app was first installed with, release builds are signed with the
`ANDROID_KEYSTORE` / `ANDROID_KEY_PASS` repository secrets; without them CI falls back to a debug key (fine for
testing, but such a build cannot update an installed release).

**Spotify import:** Spotify emails you a data export ZIP (it can take a few days). In AaryanTube open
**Your Library → Import → Import your Spotify library…** and choose `my_spotify_data.zip`. Only the catalog is
queried to match the songs.

**Where the app keeps its files:** everything is in the app's private storage
(`/data/data/com.aaryaninvincible.aaryantube/`): the library and offline downloads under `files/data/AaryanTube/`,
settings under `files/config/AaryanTube/`, logs under `files/state/AaryanTube/logs/`, and caches (including copies of
picked files) under `cache/`. Files downloaded with "Make available offline" stay inside the app for offline playback.

## 🛠 Build from source

Android builds run in GitHub Actions (`.github/workflows/android.yml`): it sets up the NDK and vcpkg, compiles
`libshadetube.so`, packages the APK and uploads it as the `aaryantube-android` artifact
(`AaryanTube-<version>-android.apk` + `.sha256`). Start it from **Actions → Android → Run workflow**, or push to `main`;
version tags (`v*`) also attach the build to a release.

Local prerequisites for the Android script are listed at the top of `tools/build-android.sh`. Desktop builds are
unchanged from upstream; architecture, conventions and tests are described in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## 📄 License & attribution

[BSD 4-Clause](LICENSE) © shadesofdeath.

AaryanTube is an independent rebrand of [ShadeTube](https://github.com/shadesofdeath/ShadeTube) and is not affiliated
with, endorsed by or sponsored by Spotify, YouTube, Google or any other service it connects to; all trademarks belong
to their owners. It uses YouTube's and YouTube Music's web endpoints unofficially — use it at your own risk and
respect the terms of the services you use and the rights of the artists.
