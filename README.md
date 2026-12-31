# LingoDeck — Multi-Language FSRS-5 Flashcards PWA

**LingoDeck** is an offline-first, mobile-optimized spaced-repetition flashcard Progressive Web App built for iPhone (Safari & Home-Screen standalone mode) and desktop browsers, powered by **FSRS-5**.

## Vocabulary Corpus (3,091 Curated Words)

Vocabulary is externalized into per-language JSON files under `data/` and precached by the Service Worker for full offline study:

| Language Pair | File | Words | Levels | Highlights |
|---|---|---|---|---|
| 🇬🇧 → 🇹🇼 **Taiwanese Mandarin** | `data/en-zh-tw.json` | **1,010** | Novice – B1-B2 (TOCFL / TBCL) | Tone-colored Pinyin, Bopomofo (ㄅㄆㄇㄈ), character breakdowns, Taiwan-specific usage |
| 🇬🇧 → 🇳🇱 **Dutch (Nederlands)** | `data/en-nl.json` | **1,008** | CEFR A1 – B2 | `de`/`het` article badges, separable verbs, modal particles, playful animated themes |
| 🇮🇹 ↔ 🇬🇧 **Italian – English** | `data/it-en.json` | **1,073** | CEFR A1 – B2 | IPA pronunciation, false friends, phrasal verbs, idiomatic usage |

All three languages are organized into **12 daily-life decks** (*Morning, Commute, Work, Restaurant, Kitchen, Fitness, Evening, Home, Shopping, Weather, Health, Social*) and support **bidirectional study** (`L2 → L1` and `L1 → L2`) with independent FSRS-5 memory states.

## Key Features

- **FSRS-5 Spaced Repetition:** Adaptive stability/difficulty scheduling with configurable desired retention (default 90%) and 4-button grading (*Again, Hard, Good, Easy*).
- **iPhone-First Fullscreen Layout:** Dynamic `visualViewport` height synchronization (`--app-h`), `viewport-fit=cover` safe-area insets for Dynamic Island & Home Indicator, and zero bottom cut-off in both Safari and standalone PWA mode.
- **Offline-First PWA:** Service Worker (`lingodeck-v6`) precaches the app shell, icons (`icon.svg` + `icon-180.png`), and all 3,091 words in `data/*.json`.
- **Web Speech TTS:** Built-in pronunciation playback (`zh-TW`, `nl-NL`, `en-US`) with slow/normal speed toggle.
- **100% Local & Portable:** Progress is saved in `localStorage` (`lingodeck_state_v1`) with JSON export/import backups and custom card creation.

## Running Locally

Because vocabulary is loaded via `fetch("./data/*.json")`, serve the folder over HTTP rather than opening `index.html` via `file://`:

```bash
cd lingodeck
python3 -m http.server 8000
# Open http://localhost:8000
```

On iPhone, open the deployed GitHub Pages URL in Safari and tap **Share → Add to Home Screen** for full-screen standalone mode.

## Architecture & Design

See **[DESIGN.md](./DESIGN.md)** for full architecture documentation, JSON schemas, FSRS-5 state invariants, iOS viewport layout details, and instructions for adding a new language.
