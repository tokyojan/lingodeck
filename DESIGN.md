# LingoDeck — Architecture & Design Documentation

LingoDeck is a zero-build, offline-first Progressive Web App (PWA) for spaced-repetition language learning built around the **FSRS-5** scheduling algorithm. It is designed primarily for single-handed portrait use on iPhone (iOS Safari and Home-Screen standalone PWA mode, including iPhone 18 Pro's `402 × 874 pt` logical viewport) while gracefully framing itself on desktop browsers.

---

## 1. High-Level Architecture

LingoDeck intentionally avoids bundlers, transpilers, and runtime frameworks so it can be deployed directly to GitHub Pages with zero build step:

```
lingodeck/
├── index.html          # App shell, CSS theme engine, FSRS-5 scheduler, UI views & async loader
├── sw.js               # Service Worker (v6): precaches shell + data/*.json; network-first for HTML/JSON
├── manifest.json       # Web App Manifest (standalone portrait PWA, PNG + SVG icons)
├── icon.svg            # Vector app icon (maskable)
├── icon-180.png        # 180×180 raster Apple Touch Icon (iOS Home Screen)
├── data/
│   ├── en-zh-tw.json   # 1,010 Traditional Mandarin (Taiwan) cards (TOCFL / TBCL Novice–B2)
│   ├── en-nl.json      # 1,008 Dutch cards (CEFR A1–B2)
│   └── it-en.json      # 1,073 Italian ↔ English cards (CEFR A1–B2)
├── DESIGN.md           # This document
└── README.md           # Quick-start and feature overview
```

### Why Externalize Vocabulary into `data/*.json`?
Previously, all 883 vocabulary cards were embedded as three single-line JSON literals inside `index.html` (~439 KB). Expanding to **3,091 cards** inline would have pushed `index.html` past 1 MB, slowing initial HTML parse on mobile and complicating vocabulary diffs. Externalizing into `data/<lang>.json`:
- Keeps `index.html` compact (~175 KB) for fast First Contentful Paint.
- Loads only the active language immediately via `ensureLanguageLoaded(langId)`, then prefetches the remaining two languages in the background (`requestIdleCallback` / `setTimeout`) so language switching is instant.
- Deduplicates concurrent requests via an `inFlightLoads` Promise map to prevent race conditions during rapid language switching.
- Precaches all three JSON files in `sw.js` (`CACHE_NAME = "lingodeck-v6"`) so the entire 3,091-word corpus works 100% offline after first visit.

> **Local development note:** Because browsers block `fetch("./data/...")` on the `file://` protocol, run a local HTTP server (e.g., `python3 -m http.server 8000`) when testing locally. If opened over `file://`, LingoDeck surfaces an explicit recovery message with a retry button.

---

## 2. Vocabulary Data Schema

Every file under `data/` is a UTF-8 JSON array of card objects. All three languages share 12 thematic daily-life decks (`morning`, `commute`, `work`, `restaurant`, `kitchen`, `fitness`, `evening`, `home`, `shopping`, `weather`, `health`, `social`).

### Common Fields (All Languages)
| Field | Type | Description |
|---|---|---|
| `id` | `string` | Stable, unique card identifier (`tw_*`, `nl_*`, `en_*`). **Never rename or delete existing IDs** — they are foreign keys into user FSRS state. |
| `level` | `string` | Proficiency band (`Novice`, `A1`, `A2`, `B1-B2` for `en-zh-tw`; `A1`, `A2`, `B1`, `B2` for `en-nl` and `it-en`). |
| `deck` | `string` | One of the 12 `DECK_THEMES` IDs. |
| `back` | `string` | Translation / gloss in the learner's base language. |
| `ex` | `string` | Natural example sentence in the target language. |
| `exBack` | `string` | Translation of the example sentence. |
| `note` | `string` | Cultural, grammatical, or usage tip. |

### Language-Specific Adapter Fields
1. **`tonal_cjk` (`data/en-zh-tw.json` — 1,010 cards):**
   - `hanzi`: Traditional Chinese characters (Taiwan usage).
   - `syl`: Array of `[pinyinSyllable, toneNumber]` pairs (`1–5`), used for per-syllable tone coloring (`--t1`..`--t5`). Must align 1:1 with spoken syllables.
   - `zhuyin`: Bopomofo (ㄅㄆㄇㄈ) transcription with Taiwan tone marks (`ˊ`, `ˇ`, `ˋ`, `˙`).
   - `exPinyin`: Pinyin transcription of `ex`.
   - `twTag`: Usage category (`Daily`, `Taiwan`, `Work`, `Food`, `Idiom`, etc.).
   - `parts`: Optional character breakdown array `[char, pinyin, gloss]` for radical/morpheme learning.
2. **`germanic_gender` (`data/en-nl.json` — 1,008 cards):**
   - `front`: Bare Dutch lemma (without leading article for nouns).
   - `article`: `"de"`, `"het"`, or `null` (rendered as a color-coded gender badge).
   - `tag`: Part of speech (`Noun`, `Verb`, `Adjective`, `Phrase`, `Idiom`, etc.).
3. **`romance_false_friends` (`data/it-en.json` — 1,073 cards):**
   - `front`: English word or phrase.
   - `ipa`: IPA phonetic transcription (e.g., `/ˈhelθkeər/`).
   - `tag`: Part of speech or trap label (`False Friend`, `Phrasal Verb`, `Noun`, etc.).

---

## 3. FSRS-5 Scheduling & State Persistence

### Storage Contract (`localStorage`)
All user progress is stored under a single key: **`lingodeck_state_v1`**.

```json
{
  "activeLang": "en-zh-tw",
  "activeTab": "study",
  "activeDeck": "ALL",
  "setupComplete": true,
  "userLevels": { "en-zh-tw": "Novice", "en-nl": "A1", "it-en": "A1" },
  "langThemes": { "en-zh-tw": "oled_dark", "en-nl": "dentists_teeth", "it-en": "oled_dark" },
  "langDirections": { "en-zh-tw": "fwd", "en-nl": "fwd", "it-en": "fwd" },
  "cardStates": {
    "tw_m01::fwd": { "s": 4.2, "d": 5.1, "reps": 2, "lapses": 0, "due": 1767225600000, "lastReview": 1766880000000 }
  },
  "customCards": { "en-zh-tw": [], "en-nl": [], "it-en": [] },
  "reviewLog": [{ "ts": 1766880000000, "lang": "en-zh-tw", "dir": "fwd", "cardId": "tw_m01", "grade": 3 }],
  "settings": { "desiredRetention": 0.9, "zhMode": "pinyin-first", "zhShowZhuyin": true }
}
```

### Key Invariants
- **Bidirectional independence:** Forward (`L2 → L1`) and Reverse (`L1 → L2`) recall are scheduled independently using composite keys: `${cardId}::fwd` and `${cardId}::rev` (via `getStateKey()`).
- **Backwards compatibility:** All 883 original card IDs from v1 are preserved verbatim in `data/*.json` (including 3 historical `en-zh-tw` semantic pairs kept intact so no existing FSRS state is orphaned).
- **Storage safety:** `saveState()` caps `reviewLog` to the latest **5,000 entries** and catches `QuotaExceededError`, surfacing a throttled toast prompting the user to export a JSON backup from Settings. `navigator.storage.persist()` is requested on boot to minimize iOS Safari 7-day ITP eviction risk.

---

## 4. iOS Viewport & Safe-Area Layout Model

### Root Cause of the iPhone Unused Bottom Band
In iOS Home-Screen standalone PWA mode (`navigator.standalone === true` / `display-mode: standalone`) with `viewport-fit=cover` and `apple-mobile-web-app-status-bar-style: black-translucent`, WebKit reports `window.visualViewport.height` and `window.innerHeight` roughly **60–80 pt shorter** than the physical screen (omitting the status bar / home-indicator delta). Clamping `body` to `--app-h: <visualViewport.height>px` stopped `.app-shell` and `.bottom-nav` ~80 pt above the bottom edge of the iPhone 18 Pro screen, leaving an unused black band below the tab bar.

### Fixed Layout Architecture
1. **Standalone PWA vs. Safari Browser Viewport Sizing:**
   - **Standalone PWA (`max-width: 519px` + `(display-mode: standalone)` / `html.ios-standalone`):** `html, body` use `height: 100vh; height: 100lvh;` with `body { position: fixed; top: 0; left: 0; right: 0; bottom: 0; height: var(--app-h, 100lvh); }`. `syncViewportHeight()` removes `--app-h` unless the soft keyboard is actually open (`visualViewport.height < screen.height * 0.72`), so `.app-shell` and `.bottom-nav` extend 100% edge-to-edge behind the Home Indicator.
   - **iOS Safari (with dynamic browser chrome):** `syncViewportHeight()` sets `--app-h` to `Math.round(window.visualViewport.height) + "px"`, listening to `resize`, `orientationchange` (with a 150 ms follow-up tick), and `visualViewport` `resize`/`scroll` events.
   - **Desktop (`@media (min-width: 520px)`):** `body` resets to `position: static; height: auto; min-height: 100dvh;` and `.app-shell` renders as a centered `min(874px, 95dvh)` phone frame.
2. **Flexbox Containment & Safe Areas:**
   - `.app-shell` is a `height: 100%` column flex container: `.top-bar` (`flex-shrink: 0`, top padding `--safe-top`) → `.main-view` (`flex: 1; min-height: 0; overflow-y: auto;`) → `.bottom-nav` (`flex-shrink: 0`, bottom padding `--safe-bottom`).
   - `--safe-top` uses `max(calc(env(safe-area-inset-top, 0px) + 8px), 14px)` so the header cleanly clears the Dynamic Island and iOS status-bar edge blur; `--safe-bottom` uses `max(env(safe-area-inset-bottom, 0px), 12px)` so tab icons sit cleanly above the Home Indicator while `.bottom-nav`'s translucent background fills to the physical bottom edge.
   - `.flashcard` uses `flex: 1; min-height: 150px; overflow-y: auto;` so long cards scroll internally rather than pushing `.grade-area` or `.bottom-nav` off-screen.

---

## 5. Service Worker & Caching Strategy (`sw.js`)

- **Cache version:** `lingodeck-v7` (older caches such as `lingodeck-v6` and `lingodeck-v5` are purged on `activate`).
- **Precached assets:** `./`, `./index.html`, `./manifest.json`, `./icon.svg`, `./icon-180.png`, and all three `data/*.json` files.
- **Fetch routing:**
  - **HTML & JSON (`navigate`, `.html`, `.json`, `/`):** Network-first with cache update on 200 OK, falling back to cache when offline. This ensures vocabulary expansions and layout fixes take effect immediately on reload without sacrificing offline reliability.
  - **Static icons/assets:** Cache-first with network fallback and runtime caching.

---

## 6. Adding a 4th Language

LingoDeck's language layer is data-driven. To add a new language pair (e.g., `en-ja`):
1. Create `data/en-ja.json` following one of the existing adapter schemas (`tonal_cjk`, `germanic_gender`, or `romance_false_friends`, or add a new renderer branch in `renderStudyView`).
2. Add a new entry to `LANGUAGE_PROFILES`, `DIRECTION_META`, and `PLACEMENT_BANKS` in `index.html`, setting `dataUrl: "./data/en-ja.json"` and `expectedCount`.
3. Add `"./data/en-ja.json"` to `ASSETS` in `sw.js` and bump `CACHE_NAME`.
4. Add the language card metadata to `langCardsMeta` inside `renderSetupPage()`.
