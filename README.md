<h1 align="center">Raflix</h1>

<p align="center">
  <strong>Your place to discover and watch movies, series, anime, and live TV.</strong>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-11.0.0-D89838?style=for-the-badge&labelColor=111315">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%20%7C%20Tablet%20%7C%20Android%20TV-D89838?style=for-the-badge&labelColor=111315">
</p>

---

## Get Raflix

Download **[Raflix v11.0.0 for Android](https://github.com/vrayen76/raflix-apk/releases/download/v11.0.0/Raflix-v11.0.0.apk)** or visit the [latest release](https://github.com/vrayen76/raflix-apk/releases/latest). Install the APK on your Android device; Android may ask you to allow installs from the browser or file manager you used to download it.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/home.jpg" width="150" alt="Raflix home screen with content filters, a featured title, and Continue Watching" />
  <img src="assets/screenshots/my-raflix.jpg" width="150" alt="My Raflix with a profile, Continue Watching, Watchlist, and liked titles" />
  <img src="assets/screenshots/title-details.jpg" width="150" alt="Movie details with artwork, synopsis, Resume, Download, and title actions" />
  <img src="assets/screenshots/live-tv.jpg" width="150" alt="Live TV channel page with available backup streams" />
</p>

<p align="center"><em>Browse your library, explore title details, and choose a live stream.</em></p>

<p align="center">
  <img src="assets/screenshots/landscape-player.jpg" width="720" alt="Raflix landscape player with playback controls, subtitles, and video options" />
</p>

<p align="center"><em>Landscape playback with on-screen controls and subtitle options.</em></p>

---

## Find something to watch

Raflix brings movies, TV series, anime, and live TV together in one app. Browse and search the catalog, explore popular and recently updated picks, and open title pages for artwork and details before choosing an available way to watch.

- **Discover across formats:** Find movies, series, anime, and live channels, with browsing and search to help narrow down your next watch.
- **Stay current:** Daily Updates surfaces trending titles, recent releases, new episodes, and upcoming movies.
- **Get ideas from Raflix AI:** Ask for diverse movie, series, or anime suggestions in a chat and explore matching recommendations with poster artwork.
- **Keep your own lists:** Save favorites, likes, dislikes, and titles to watch later in your personal library.
- **Use profiles:** Manage up to five local identities with custom names, usernames, built-in or gallery avatars, optional in-app four-digit PIN protection, profile import/export, and Switch Profile.

## Watch your way

Choose an available source from a title's playback options and use the built-in player for playback controls. Subtitle options are available where the selected source supports them. Save supported movies and episodes for offline viewing, then find completed downloads in your library. What can play or download depends on the title and the available source.

Raflix adapts to Android phones, tablets, and Android TV, so browsing and playback fit a range of screen sizes and input styles.

Choose the Raflix, Netflix, Prime Video, or Calculator launcher icon in Settings → App Icon. Android does not let an app replace its installed launcher icon with an arbitrary gallery image.

Use voice dictation in Search and Raflix AI when you prefer speaking; microphone access is requested only when you tap the microphone. Playback settings include an optional automatic landscape mode for movies.

Advanced Settings lets you add personal TMDB and Groq API keys. Raflix keeps those credentials in secure storage on your device and uses its built-in services unless you choose a personal key.

## Your privacy

Local profiles, preferences, and subtitle choices stay with Raflix when you install an in-place app update. Catalog browsing and artwork require online services.

Raflix sends no usage analytics. The analytics service in the app is a local no-op, so no screen views, searches, or watch history leave your device.

By default, Raflix AI chat goes through Raflix's Cloudflare proxy and is forwarded to Groq to produce a response. If you configure your own Groq API key, AI chat is sent directly to Groq under that key instead; a rejected personal key is reported rather than silently replaced. AI chat requires an internet connection.

Read the full [Privacy Policy](PRIVACY.md).

## Trakt

Raflix uses Trakt but is not endorsed or certified by Trakt

## v11.0.0

🚀 **Raflix 11.0**: seven missions, one flagship release for phone and TV.

- 🧭 Architecture & Docs: every layer mapped and documented
- 🔒 Security & Privacy: safer backups, verified updates, no cleartext
- 🎬 Playback & TV: smarter stream checks, auto fallback, leaner code
- 🧊 Frosted Glass UI: one design system across phone and TV
- 🤖 AI & Caching: one AI contract, cached TMDB, CI hardening
- 🐞 Bug Fixes & Polish: smoother transitions, clearer AI results
- ✅ Stabilization: full test sweep and the v11.0 release

## v10.9.7

This release rebuilds the APK with Jetifier enabled and the normal Gradle project settings. It has no app behavior changes from 10.9.6.

## v10.9.6

This release brings TV mode up to parity with mobile and makes provider playback identity-aware.

- Saved local profiles now appear when you switch to TV mode. A remote-friendly profile selector, PIN pad, edit profile screen, backup import/export and profile deletion are included.
- TV mode gains downloads, Daily Updates, Raflix AI search, likes and dislikes, sharing, subtitle/API/theme/app-icon settings, startup profile and launch mode controls.
- TV home, library, search and details screens have new shortcuts, focus fixes and empty-state actions.
- Playback now validates the title and episode identity before choosing a provider, and keeps the played provider sticky per title.

---

<p align="center">
  <a href="https://t.me/rayen76">Telegram</a> ·
  <a href="https://www.instagram.com/vrayen76/">Instagram</a>
</p>
