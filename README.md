# Luxury Vault

A private catalogue for your **watches and straps** — one self-contained HTML file. No account, no backend, no tracking, no build step. AI-assisted recognition is optional and uses your own Google Gemini API key.

> The example watch and strap you see on first launch (and their pictures) are original illustrations for demonstration only. Delete them whenever you like.

## Features

- **Two collections** — watches and straps — with live search, favourites, a reorderable edit mode and bulk delete
- **Detail pages** with swipeable photo galleries (several photos per item)
- **Scan** — take or upload a photo and let Google Gemini suggest brand, model, reference number and specifications; review and edit everything before saving
- **Value tracking** — estimated value per item and for the whole collection, with an optional AI refresh
- **19 languages** — English (default), Czech, German, Slovak, Polish, Spanish, Danish, French, Hindi, Italian, Mongolian, Dutch, Norwegian, Russian, Swedish, Turkish, Ukrainian, Chinese, Vietnamese
- Dark and light theme, five accent colours, configurable position of the value widget
- **Backup & restore** to a JSON file (photos included)
- An **AI Output** log that shows the raw API responses, handy for diagnosing quota or key problems
- Mobile-first layout; can be added to the home screen

## Quick start

Open `index.html` in a modern browser, or host it (see below). Everything works without an API key except scanning and value refresh.

## Optional: enable AI scanning

1. Create a free API key in [Google AI Studio](https://aistudio.google.com/).
2. In the app open **Settings → Search AI → Google API Key** and paste it.
3. Use the **Scan** tab.

Notes:

- The key is stored only in your browser's `localStorage` and is sent only to Google's API. It is not part of backups.
- Free keys have rate limits (HTTP 429). The **AI Output** screen shows the raw responses, which helps to tell quota problems from bugs.
- **Value refresh** is token-heavy and switched off by default. Enable it under **Settings → Search AI → Value Refresh Button**; it usually does not work with a free key.
- The Gemini model name is a single constant, `GEMINI_MODEL`, near the top of the script. Change it if Google retires the model.

## Privacy

- Your collection (text in `localStorage`, photos in `IndexedDB`) stays in your browser.
- Photos and item details are sent to Google Gemini only when you use scan or value refresh, with your own key.
- No analytics, no cookies, no tracking.
- The fonts (Inter, Playfair Display, IBM Plex Mono) are loaded from Google Fonts, so Google sees the visitor's IP address. Self-host the fonts if that matters for your deployment.

## Your data and backups

Browsers can clear site data, and Safari may delete it after about a week without use unless the app is added to the home screen. Use **Settings → Data → Backup Collection** regularly. **Restore Collection** loads a backup and replaces the current collection.

## Publish on GitHub Pages

1. Put the file in the repository root and name it `index.html`.
2. **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Open `https://<your-user>.github.io/<your-repo>/`.

HTTPS (provided by GitHub Pages) is required for the camera.

## Add a language

1. Use the English strings as a template: the `const i18n` block plus the `Object.assign(i18n.en, …)` blocks near the top of the script. All languages share the same keys; a missing key falls back to English.
2. Add `i18n.xx = { … }` after the existing dictionaries (before `const LOCALES`). Keep `{placeholders}` unchanged; use plain text only (no HTML, no double quotes).
3. Add `xx` to `LANG_NAMES`, `LOCALES` and `AI_LANG_NAMES` (the last one tells Gemini which language to answer in).
4. Add a button with `data-lang="xx"` to the language list in `#view-language`.

## Known limitations

- Values and prices are in Czech koruna (CZK) only.
- AI results (recognition and values) can be wrong. They are estimates, not appraisals.
- To ship without the examples, empty `defaultWatches`, `defaultStraps` and `EXAMPLE_PHOTOS` in the script.
- Brand names mentioned by users are trademarks of their respective owners; this project is not affiliated with any watch brand.

## Tech

Plain HTML, CSS and JavaScript. No dependencies, no build. Storage: `localStorage` and `IndexedDB`. AI: Google Gemini API (`generateContent`) with Google Search grounding.
