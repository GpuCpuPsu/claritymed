# ClarityMed

Electron desktop app that explains medical documents and scans in plain language, using the Claude API. Plain JavaScript, with no build step, tests, or linter.

## Run

```bash
npm install
npm start
```

Real analysis needs `ANTHROPIC_API_KEY` in `.env` (copy `.env.example`). Demo Mode works without a key.

## How it fits together

- `main.js`: main process. Creates the window, extracts PDF text, and calls Claude. The model ID and system prompt are constants near the top.
- `preload.js`: exposes `window.clarityAPI`, the only link between the interface and the main process.
- `renderer/`: the interface. `app.js` holds the tabs, demo data, and result rendering.

All four inputs (text, PDF, image, screenshot) end in `callClaude()` in `main.js`, which returns one JSON object. To change its fields, update `SYSTEM_PROMPT` in `main.js`, plus `renderResults()`, Copy Results, and the demo data in `renderer/app.js`.

## Rules

- Keep the API key and all Claude calls in the main process. Keep `contextIsolation: true` and `nodeIntegration: false`.
- Show model output with `textContent`, never `innerHTML`.
- This is health information. Never hide missing, cut-off, or unclear results: say so on screen. Keep the disclaimer visible.
- This repository is public. Never commit `.env` or real patient data, including in samples and screenshots.

## Status (2026-12-27)

Checked by running the app on Linux with Electron 33.4.11 and no API key. Real analysis has not been checked.

Working: the app starts, and Demo Mode shows results on all four tabs.

Known problems, most important first:

1. **Unclear urgency shows as "Routine".** `renderResults()` in `renderer/app.js` uses the Routine style for any level it doesn't recognize (even `URGENT`), and the Routine label too when the level is missing.
2. **Long PDFs are cut off without warning.** `analyze-pdf` in `main.js` sends only the first 15,000 characters.
3. **Screenshot tab fails outside Demo Mode** with `Cannot read properties of undefined (reading 'getSources')`. `preload.js` uses `desktopCapturer`, which is only available in the main process. Move the capture into an IPC handler in `main.js`, then see whether `sandbox: false` can be removed.
4. **Error messages are technical.** A missing API key, for example, shows a raw SDK error.
5. **Dependencies are out of date.** `npm audit` reports 5 issues (4 high, 1 moderate), and fixing all of them needs a newer major version of Electron.
