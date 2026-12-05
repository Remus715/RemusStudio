# WashiVidia — The Ultimate Media Downloader

**Crafted by Remus Studio** | **100% On-Device** | **Zero Telemetry** | **Free & Private**

WashiVidia is a privacy-first Android media browser, multi-engine stream extractor, and built-in offline playback studio. Browse ad-heavy sites calmly, capture HD video and 320 kbps MP3 audio directly on your phone, and watch offline in a gesture-driven cinema player—with zero cloud proxies, zero ad SDKs, and zero tracking.

---

## Download Latest Release (`v1.0.0`)

- **Direct Signed APK (Android 10+ ARM64):**
  [Download WashiVidia-v1.0.0-arm64.apk](https://github.com/Remus715/RemusStudio/releases/download/washividia-v1.0.0/WashiVidia-v1.0.0-arm64.apk)
- **Release Notes & Version Folder:** [Version-1.0.0](./Version-1.0.0)

> **Why hosted on GitHub Releases?** WashiVidia bundles its full on-device Python, PyAV, and HLS engine (~120 MB), which exceeds GitHub's 100 MB regular repository file limit. Hosting the signed binary on GitHub Releases keeps downloads fast, permanent, and free.

---

## Key Features

- **Rem-Browser with 3-Mode Ad-Shield (`Smart` / `Compat` / `Strict`):** Neutralizes popups, click-trap overlays, and tracker scripts without breaking video players.
- **3-Tier Resilient Extraction Engine:** Combines `yt-dlp` (with SHA-256 verified OTA updates), a multi-threaded `curl_cffi` HLS downloader (split audio, AES-128, byte-range), and a live In-WebView Fetch Relay.
- **Boost Mode (2-Slot Turbo / 4-Slot Balanced):** Switch dynamically in **Settings → General** between high-speed low-RAM mode and parallel multi-downloads.
- **On-Device Media Processing:** Lossless FastStart MP4 remuxing and 320 kbps MP3 conversion via PyAV—no external servers.
- **Hardened Mobile Security:** Domain-scoped ephemeral cookies (zero-wiped after use), strict TLS verification, PyAV + magic-byte malware blocking, and origin-validated WebView messaging.
- **Built-In Video Theatre & Inline Audio Deck:** Long-press 2× speed boost, horizontal drag scrubbing, double-tap ±10s seek, `.vtt`/`.srt` subtitles, and screen lock.

---

## Installation (Android 10+ / ARM64)

1. Tap the **Download WashiVidia-v1.0.0-arm64.apk** link above.
2. Open the downloaded `.apk` file and allow **Install unknown apps** for your browser or file manager if prompted.
3. Future updates install cleanly **in-place**—no uninstall needed.

---

**Developer:** Sumer Singh • **Studio:** Remus Studio  
**Support & Feedback:** `remusstudio7@gmail.com`