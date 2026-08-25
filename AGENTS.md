# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single-file, dependency-free static web app: everything lives in `index.html`
(inline CSS + vanilla JS, ~600 lines). There is no `package.json`, no lockfile, no build step, and no
backend. State (reading progress, vocabulary notebook) is persisted in the browser via `localStorage`,
and the "精听" (listen) step uses the browser's Web Speech Synthesis API. `vercel.json` only configures
zero-config static hosting on Vercel.

### Running it (development)

Serve the repo root over HTTP and open `index.html`; there is nothing to install or compile.

```bash
python3 -m http.server 8000   # then open http://localhost:8000/
```

Opening `index.html` directly via `file://` also works offline, but a local HTTP server better matches
how it is hosted. Because it is pure static assets, there is no hot-reload server — after editing
`index.html`, just refresh the browser.

### Lint / test / build

There is no lint config, no automated test suite, and no build command in this repo. Verification is
manual: load the page in a browser and exercise the four-step flow
(盲读 → 查词自测 → 精听 → 复述).

### Non-obvious notes

- Speech synthesis (Step 3 精听) depends on browser TTS voices, which may be unavailable in a headless
  container; do not treat missing audio as an app bug when testing.
- Progress and the vocabulary notebook are stored under the `localStorage` key `b2reader_v1`; clearing
  browser storage resets all progress.
