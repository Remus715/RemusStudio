# 🐺 Remus VoiceCraft — The Audio Storyteller (v1.0.0)

**Remus VoiceCraft** is a premium, privacy-first, offline-capable Text-to-Speech (TTS) engine built for Android. It transforms articles, documents, and raw text into natural, human-level audio stories using advanced neural voice models.

Crafted by **Remus Studio** (Sumer), VoiceCraft operates on pure local logic. There is zero data harvesting, zero cloud tracking, and complete user privacy.

---

## 🚀 Key Features

* **Multi-Format Extraction:** Seamlessly extract and synthesize readable text from:
  * Raw Text (Copy & Paste)
  * URLs (Web Articles, Stories, Blogs)
  * Files (`.pdf`, `.docx`, `.srt`, `.txt`, `.html`)
* **Bulletproof Web Scraping:** Bypasses basic WAFs and Cloudflare protections to extract clean `h1, h2, p` tags without ads or boilerplate junk.
* **Smart Language Detection & Hinglish Support:** Automatically detects Devanagari Hindi, Standard English, and Romanized Hindi (Hinglish). It utilizes a custom 2,188-row local SQLite phonetic database (`hinglish_words.db`) to ensure perfect Hindi pronunciations even when written in English letters.
* **Pro Studio Equalizer & Theming:** Customize your listening experience with 12 distinct Narrative Genres (e.g., Romantic, Horror, Suspense) that dynamically adjust vocal pitch, speed, and UI colors.
* **Offline Audio Deck:** A premium local library featuring a 42-band reactive spectrum player, full background playback, Wake-Lock support, and interactive Android notifications.
* **Flight Data Telemetry:** Automatically logs detailed performance metrics (filtering time, synthesis time, total CPU load, file sizes) locally to `voicecraft_log.json`.

---

## 🛠️ How to Use

1. **Download & Install:** Download the `app-release.apk` from this folder and install it on your Android device. *(You may need to allow installation from unknown sources).*
2. **Grant Permissions:** On first launch, grant the required Notification and Storage permissions so the app can run in the background and save your MP3s.
3. **Studio Tab:** 
   * Select **TEXT**, **URL**, or **FILES**.
   * Input your content.
   * Select a Persona Target, Narrative Genre, and Engine Voice. *(Use the Dialect Mode Fail-Safe if the auto-detector misidentifies your text).*
   * Tap **GENERATE AUDIO**.
4. **Library Tab (Audio Deck):** 
   * View live queue progress.
   * Tap any finished track to expand the Pro Player.
   * Listen seamlessly in the background with full notification controls.

---

## ⚠️ Limitations (What Works & What Doesn't)

**Supported Payload Types:**
✅ Public Blog URLs, Story Sites, News Articles (bypasses most Cloudflare 403s).
✅ `.docx` (Microsoft Word documents).
✅ `.pdf` (Standard text-based PDFs).
✅ `.txt` & `.srt` (Plain text and subtitle files).

**Unsupported Payload Types:**
❌ **Image Files / Scanned PDFs:** The app does not currently feature OCR (Optical Character Recognition). PDFs must contain highlightable text.
❌ **Google Docs URLs / Private Links:** The extractor cannot bypass Google accounts, paywalls, or authenticated private drives. You must download the Google Doc as a `.docx` or `.pdf` first.
❌ **Offline Synthesis:** While the *Library* works offline, generating *new* audio requires an active internet connection to stream the Microsoft Edge TTS neural voices.

---

## ⚙️ Core Technologies & Architecture

* **Frontend Framework:** Flutter / Dart (Material 3, Custom Glassmorphism UI)
* **Backend Engine:** Python 3 (Integrated via Chaquopy)
* **Voice Models:** Microsoft Edge TTS (`edge_tts`)
* **Databases:** Local SQLite3 (`packs.db`, `english_words.db`, `hinglish_words.db`)
* **Web Extraction:** `BeautifulSoup4`, `urllib`, `zlib`, with dynamic AllOrigins proxy fallback.
* **Document Parsing:** `pypdf`, native `zipfile` XML parsing for DOCX.
* **Language Processing:** `indic-transliteration`

---

*Special thanks to the Microsoft Edge TTS Engine for the incredible voice models, and profound gratitude to Google Gemini and ChatGPT for their AI assistance in bridging complex Python logic with Flutter UI.*