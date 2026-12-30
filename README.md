# LingoDeck — Multi-Language FSRS-5 Flashcards (iPhone Pro PWA)

A free, zero-dependency, offline-ready Spaced Repetition (FSRS-5) flashcard web app designed for GitHub Pages and iPhone 18 Pro (`402×874`, Dynamic Island & Home Indicator safe areas).

## Built-In Language Profiles
1. **English → Taiwanese Mandarin (`en-zh-tw`)** — Aligned with **TOCFL / TBCL 2026** (`Novice`, `Band A1`, `Band A2`, `Band B1-B2`). Defaults to **Audio & Pinyin-First** with Pleco-standard tone colors while keeping **Traditional Hanzi (`繁體中文`)** visible below, optional **Zhuyin (`注音`)**, and authentic Taiwan vocabulary (`捷運`, `便利商店`, `內用/外帶`, `垃圾 lèsè`, `微糖去冰`, `載具`, `晶片`).
2. **English → Dutch (`en-nl`)** — CEFR `A1–B2` with color-coded **`de` / `het` article recall**, **modal particles** (`even`, `wel`, `toch`, `gewoon`, `hoor`), and **separable verb** word-order examples.
3. **Italiano → Inglese (`it-en`)** — CEFR `A1–B2` with **IPA phonetics**, **Italian false-friend warnings** (`actually`, `eventually`, `library`, `sensible`, `preservatives`), and high-frequency **phrasal verbs**.

## Deploy to GitHub Pages (Free)
1. Create a new public repository on GitHub (e.g., `github.com/tokyojan/lingodeck`).
2. Upload all files in this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `.nojekyll`, `README.md`) to the `main` branch.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)**.
4. Open `https://tokyojan.github.io/lingodeck/` in **Safari on iPhone**, tap **Share → Add to Home Screen** for full-screen standalone mode and offline caching.

## Adding a New Language
Open `index.html`, locate `LANGUAGE_PROFILES`, and append a new language key with `ttsLang`, `adapter` (`"tonal_cjk"`, `"germanic_gender"`, or `"romance_to_english"`), `levels`, and `cards`, plus an entry in `PLACEMENT_BANKS`.

## Expanding Vocabulary with Open Databases
- **Taiwanese Mandarin (TBCL 2026 Revised Edition — 13,290 words):** Official download from NAER (`coct.naer.edu.tw/page.jsp?ID=41`) or community CSV/JSON repos (`ivankra/tocfl`, `PSeitz/tocfl`).
- **English (CEFR A1–B2):** `openlanguageprofiles/olp-en-cefrj` (CEFR-J v1.5 CSV).
- **Dutch (CEFR A1–B2):** `NT2Lex` (UCLouvain CENTAL, CC BY-NC-SA 4.0) and `hermitdave/FrequencyWords` (`nl_50k.txt`).
