<h1 align="center">Raflix</h1>

<p align="center">
  <strong>Movies, series, anime, and live TV in a polished Android and Android TV app.</strong>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-10.7.1-D89838?style=for-the-badge&labelColor=111315">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android%20%7C%20Tablet%20%7C%20Android%20TV-D89838?style=for-the-badge&labelColor=111315">
  <img alt="Refresh Rate" src="https://img.shields.io/badge/display-Up%20to%20120Hz-D89838?style=for-the-badge&labelColor=111315">
</p>

---

## Download

Download **[Raflix v10.7.1 for Android](https://github.com/vrayen76/raflix-apk/releases/download/v10.7.1/Raflix-v10.7.1.apk)** from the [latest GitHub release](https://github.com/vrayen76/raflix-apk/releases/latest).

This patch release includes a higher Android build number than v10.7.0, so it can be installed as an update over the earlier v10.7.0 build. Android may ask you to allow installation from your browser or file manager.

---

## What's new in v10.7.1

- **Raflix AI is connected to its Cloudflare Worker proxy.** The Android app sends chat requests to the public proxy endpoint; the Groq API key remains server-side and is not included in the APK.
- **A distinct patch version and Android build number** allow v10.7.0 installations to recognize this AI-configured APK as an update.
- Includes the v10.7.0 features below: Daily Updates, AI movie and series recommendations with tappable posters, saved likes and dislikes, and the unified rounded interface.

## v10.7.0 features

- **Daily Updates:** An in-app feed for trending titles, recent releases, new episodes, and upcoming movies.
- **Raflix AI:** Chat-based movie and series suggestions with poster artwork that opens the matching title in the app.
- **Likes and dislikes:** Reactions persist in their own My Raflix sections and are included in local backups.
- **Consistent interface:** Rounded selectors and headers, smoother reduced-motion-aware transitions, and refined layouts across screens.
- **Movies, series, anime, and live TV:** Discovery, multi-source playback, schedules, and offline downloads where supported.
- **Multiple form factors and languages:** Android phones, tablets, Android TV, and six supported interface languages.

## Privacy and AI

Raflix keeps profiles, library state, and reactions on the device. Daily Updates and title artwork use online catalog services. When you use Raflix AI, your chat is sent to Raflix's Cloudflare Worker and forwarded to Groq for a response; the Groq credential stays on the server and is never placed in the APK. AI features require an internet connection.

The app's update checker reads [`version.json`](https://raw.githubusercontent.com/vrayen76/raflix-apk/main/version.json), which identifies the latest release and download link.
