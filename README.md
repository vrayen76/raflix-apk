<p align="center">
  <img src="docs/brand/raflix-icon.png" width="112" alt="Raflix logo" />
</p>

<h1 align="center">Raflix</h1>

<p align="center">
  <strong>Movies, series, anime and live TV in one app, for Android phones, tablets and Android TV.</strong>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-12.0.0-D89838?style=for-the-badge&labelColor=111315">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%20%7C%20Tablet%20%7C%20Android%20TV-D89838?style=for-the-badge&labelColor=111315">
  <img alt="Android 7.0+" src="https://img.shields.io/badge/Android-7.0%2B-D89838?style=for-the-badge&labelColor=111315&logo=android&logoColor=white">
  <img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-D89838?style=for-the-badge&labelColor=111315">
</p>

<p align="center">
  <a href="https://github.com/vrayen76/raflix-apk/releases/download/v12.0.0/Raflix-v12.0.0.apk">
    <img alt="Download the Raflix APK" src="https://img.shields.io/badge/Download%20APK-v12.0.0-D89838?style=for-the-badge&labelColor=111315&logo=android&logoColor=white" height="40">
  </a>
</p>

<p align="center">
  <a href="#-highlights">Highlights</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-privacy">Privacy</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-whats-new">What's new</a>
</p>

---

## ✨ Highlights

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🎬 Everything in one place</h3>
      Movies, TV series, anime and live channels, with search, daily updates and title pages full of artwork and details.
    </td>
    <td width="33%" valign="top">
      <h3>📺 Phone, tablet and TV</h3>
      A touch interface for phones and tablets, and a remote-friendly 10-foot interface for Android TV.
    </td>
    <td width="33%" valign="top">
      <h3>🧩 Bring your own sources</h3>
      Stremio addons, Nuvio scrapers, Plex, Jellyfin / Emby, WebDAV and Google Drive join the same source list.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🤖 Raflix AI</h3>
      Ask in plain words and get movie, series or anime suggestions with poster artwork.
    </td>
    <td width="33%" valign="top">
      <h3>⬇️ Watch offline</h3>
      Download supported movies and episodes, with subtitles and audio language, and play them anywhere.
    </td>
    <td width="33%" valign="top">
      <h3>🔒 Private by design</h3>
      Local profiles, no usage analytics, an optional app lock, and keys kept in secure storage.
    </td>
  </tr>
</table>

---

## 📸 Screenshots

<p align="center">
  <img src="assets/screenshots/home.jpg" width="19%" alt="Raflix home screen with content filters, a featured title, and Continue Watching" />
  &nbsp;
  <img src="assets/screenshots/my-raflix.jpg" width="19%" alt="My Raflix with a profile, Continue Watching, Watchlist, and liked titles" />
  &nbsp;
  <img src="assets/screenshots/title-details.jpg" width="19%" alt="Movie details with artwork, synopsis, Resume, Download, and title actions" />
  &nbsp;
  <img src="assets/screenshots/live-tv.jpg" width="19%" alt="Live TV channel page with available backup streams" />
</p>

<p align="center"><sub>Home · My Raflix · Title details · Live TV</sub></p>

<p align="center">
  <img src="assets/screenshots/landscape-player.jpg" width="82%" alt="Raflix landscape player with playback controls, subtitles, and video options" />
</p>

<p align="center"><sub>The landscape player, with on-screen controls and subtitle options</sub></p>

---

## 🧭 Features

### Find something to watch

- **Discover across formats:** browse and search movies, series, anime and live channels.
- **Stay current:** Daily Updates brings trending titles, recent releases, new episodes and upcoming movies.
- **Raflix AI:** chat for varied suggestions and open any match straight from its poster.
- **Your library:** favourites, likes, dislikes, a watchlist, custom lists and favourite cast.
- **Profiles:** up to five local profiles with names, avatars, an optional four-digit PIN, import / export and quick switching.

### Watch your way

- **One source list:** choose from the available sources for a title, including the plugins and addons you add.
- **Built-in player:** playback controls, subtitles where the source offers them, double-tap seeking and optional automatic landscape for movies.
- **Offline downloads:** save supported movies and episodes and find them in your library.
- **Live TV:** channels with backup streams, so a dead stream doesn't end the show.
- **Voice:** dictate in Search and Raflix AI; the microphone is only requested when you tap it.

### Plugins, sync and backup

- **Plugins & addons:** add a link and Raflix recognises it: Stremio addons, Nuvio repositories, Plex, Jellyfin / Emby, WebDAV and Google Drive.
- **Tracking:** connect Trakt, Simkl or AniList to scrobble what you watch and sync your watchlist; updates made offline are sent later.
- **Google Drive backup:** back up each profile to Drive's private app folder, with a daily automatic backup on Wi-Fi.
- **Notifications:** new episodes, released movies and finished downloads.

### Make it yours

- **Launcher icon (phone):** Raflix, Netflix, Prime Video or Calculator, in Settings → App Icon.
- **Advanced settings:** add your own TMDB and Groq API keys; they are kept in secure storage on your device.

> [!NOTE]
> What can play or download depends on the title and on the sources available for it.

---

## 🛡️ Privacy

- **No analytics.** The analytics service in the app is a local no-op: no screen views, searches or watch history leave your device.
- **Local first.** Profiles, preferences and subtitle choices stay on your device and survive in-place app updates. Catalog browsing and artwork need online services.
- **Your secrets stay secret.** Account tokens, plugin credentials and API keys live in secure storage and are never included in backups.
- **Raflix AI.** By default, AI chat goes through Raflix's Cloudflare proxy and is forwarded to Groq. With your own Groq API key, chat goes straight to Groq under that key; a rejected key is reported, never silently replaced. AI chat needs an internet connection.
- **App lock (phone).** Optionally open Raflix with your fingerprint, face or device screen lock.

Read the full [Privacy Policy](https://github.com/vrayen76/raflix-apk/blob/main/PRIVACY.md).

## Trakt

Raflix uses Trakt but is not endorsed or certified by Trakt

---

## 📲 Install

1. Download **[Raflix v12.0.0 for Android](https://github.com/vrayen76/raflix-apk/releases/download/v12.0.0/Raflix-v12.0.0.apk)**, or open the [latest release](https://github.com/vrayen76/raflix-apk/releases/latest).
2. Open the APK on your device. Android may ask you to allow installs from the browser or file manager you used.
3. Updates are announced inside the app, so you can install each new version over the old one and keep your data.

**Requires** Android 7.0 or newer, on a phone, a tablet or an Android TV device.

---

## 🆕 What's new

## v12.0.0

🚀 **Raflix 12.0**: everything since 11.0, in one update.

**🧩 Plugins & sources**
- Add Stremio addons, Nuvio scraper repositories, Plex, Jellyfin / Emby, WebDAV and Google Drive; they join the same source list as the built-in sources
- Nuvio scrapers really play now, and a repository plays what its fast scrapers find instead of timing out
- Choose Built-in sources, Plugins or both, and switch single sources off
- New anime, movie, series and live TV sources; dead ones retired

**🎬 Player**
- Choose one scraper of a repository, right from the source list
- **Wrong video?** One tap skips that scraper or source for this title and plays the next one; re-enable it from the list any time
- The scraper that played a title is tried first next time
- The player says why a source failed: debrid needed, timeout, no match…

**🔄 Tracking & backup**
- Trakt, Simkl and AniList tracking, with updates made offline kept until they can be sent
- Google Drive backup, without your tokens or keys

**📺 TV**
- Addon titles in Search, source and scraper menus built for the remote
- Phone-only features such as App lock stay off the TV

**🧭 Setup**
- A skippable first-launch setup for sources, addons, keys and accounts

**🔒 Security**
- App lock with fingerprint, face or screen lock (phone)
- Android cloud backup and device transfer no longer copy app data; use the app's own backup

**🐞 Fixes**
- Trakt, Simkl and Google Drive sign-in, new-episode alerts with the app closed, Raflix AI finds more of the titles it suggests, and many smaller fixes

<details>
<summary><strong>Previous release</strong></summary>

## v11.0.0

🚀 **Raflix 11.0**: seven missions, one flagship release for phone and TV.

- 🧭 Architecture & Docs: every layer mapped and documented
- 🔒 Security & Privacy: safer backups, verified updates, no cleartext
- 🎬 Playback & TV: smarter stream checks, auto fallback, leaner code
- 🧊 Frosted Glass UI: one design system across phone and TV
- 🤖 AI & Caching: one AI contract, cached TMDB, CI hardening
- 🐞 Bug Fixes & Polish: smoother transitions, clearer AI results
- ✅ Stabilization: full test sweep and the v11.0 release

</details>

<sub>Older release notes are in the [changelog](CHANGELOG.md).</sub>

---

## 📄 License

Raflix is released under the [GNU General Public License v3.0](LICENSE). Catalog data and artwork come from [TMDB](https://www.themoviedb.org/); Raflix is not endorsed or certified by TMDB.

---

<p align="center">
  <a href="https://t.me/theraflix"><img alt="Telegram community" src="https://img.shields.io/badge/Telegram-Community-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="https://t.me/rayen76"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-@rayen76-26A5E4?style=for-the-badge&logo=telegram&logoColor=white"></a>
  <a href="https://www.instagram.com/vrayen76/"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-@vrayen76-E4405F?style=for-the-badge&logo=instagram&logoColor=white"></a>
</p>

<p align="center"><sub>Made with ❤️ for movie nights.</sub></p>
