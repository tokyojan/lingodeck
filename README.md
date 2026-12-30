# LingoDeck — Multi-Language FSRS-5 Flashcards (iPhone 18 Pro PWA)

A free, offline-ready, extensible Anki-style spaced-repetition flashcard PWA built for GitHub Pages and iOS **Add to Home Screen** (`402×874` iPhone 18 Pro viewport with Dynamic Island & Home Indicator safe areas).

## Included Language Profiles
1. **English → Taiwanese Mandarin (`en-zh-tw`)** — TOCFL / TBCL 2026 (`Novice` to `B1-B2`):
   - Spoken/Pinyin-first learning with Pleco tone colors, Tap-Hanzi peek, and Hanzi-first modes.
   - **Taipei Anki-inspired card back**: Large Traditional Hanzi (`繁體中文`), clickable **Bopomofo (`ㄅㄆㄇ`)** with interactive **3-Tab Zhuyin Guide** (*This Card* syllable breakdown, *How It Works* + 5 SVG tone contours, *All 37* audio soundboard), character-by-character **Word Breakdown**, `🔊 Listen` + `🐢 Slow 0.7x` Taiwan Mandarin (`zh-TW`) voice bar, Pinyin-first **Everyday Example** with `漢` character toggle, **24-Radical Spotlight** with tap-to-hear examples, and Taiwan vs. Mainland usage notes.
2. **English → Dutch (`en-nl`)** — CEFR `A1–B2`:
   - **Italian Baby App theme engine**: Defaults to 🦷 **Dentist & Teeth** with frosted-glass translucent cards, Georgia serif typography, full-screen animated background canvas (glossy raining molar teeth & themed floating emojis), and a top-right single-icon floating 8-theme picker (`🦷`, `🥞`, `🐒`, `🥟`, `🍈`, `🐵`, `🐱`, `👃`).
   - Color-coded `de`/`het` article badges, separable verbs, and Dutch modal particles (`even`, `wel`, `toch`, `gewoon`, `maar`, `hoor`).
3. **Italian → English (`it-en`)** — CEFR `A1–B2`:
   - IPA pronunciation, Italian false-friend warnings, and phrasal verb tags.

## Core Engine
- **FSRS-5** (19-parameter open-spaced-repetition algorithm) with configurable retention target (85% / 90% / 95%).
- **Optional 8-question Adaptive Placement Test** per language + manual level override.
- **6 Daily-Life Thematic Decks** + Smart Interleaved Mix, Custom Card Creator, and JSON Backup/Restore.

## Deploy on GitHub Pages
1. Upload all files in this folder to your GitHub repository (e.g. `https://github.com/tokyojan/lingodeck`).
2. Go to **Settings → Pages → Deploy from a branch (`main` / `root`)**.
3. Open on iPhone Safari → **Share → Add to Home Screen**.
