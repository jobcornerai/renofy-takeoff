# Takeoff Tool — Bluebeam-style Markup & Measurement

A standalone, single-file web app for construction takeoffs: upload a PDF plan, set the scale, and click out lengths, areas, and counts. Quantities total live by takeoff item and export to CSV.

No server, no build step, no account. Everything runs in the browser.

![Design](https://img.shields.io/badge/design-dark%20toolbar%20%230f172a-blue) — Dark toolbar (`#0f172a`), light canvas area, blue accent (`#2563eb`).

## Features

- **Projects** — Create / open / delete projects. Persisted in browser `localStorage`.
- **Drawings**
  - Upload a **multi-page PDF** (rendered with PDF.js via CDN) with page navigation (‹ Page n / N ›).
  - Or start instantly on the **built-in demo kitchen plan** drawn on canvas/SVG (24′-0″ × 18′-0″ room, 15 LF cabinet run, island) — page width = 30′-0″ by default, with a red 24′-0″ calibration line.
- **Scale — per page**
  - **Preset scales:** 1/16″, 1/8″, 3/16″, 1/4″, 3/8″, 1/2″, 3/4″, 1″, 1½″, 3″ = 1′-0″, plus engineering 1″ = 10′ / 20′ / 30′ / 40′ / 50′ / 60′.
  - **Calibrate mode:** Click the two ends of a known dimension, type its real length (feet + inches), and the app computes feet-per-unit for that page.
  - **Apply to all pages** checkbox applies the chosen/calibrated scale to every page.
- **Tools:** Select, Pan, Length, Area, Count, Calibrate.
  - **Length** — polyline, labelled on the drawing in ft-in (e.g. `15'-0.0" · 15.00 LF`).
  - **Area** — polygon, gives SF plus perimeter (perimeter shown in the Markups list — handy for baseboard/trim).
  - **Count** — numbered pins per item type.
  - Zoom in / out / Fit (50%–300%), undo last point, cancel current markup (buttons, `Enter` to finish, `Esc` to cancel, `Backspace` to undo a point, double-click to finish).
- **Takeoff items / types** — Colour-coded, seeded with 5 defaults:
  1. Base Cabinets / Millwork — LF — length — `#2563eb`
  2. Wall / Partition — LF — length — `#dc2626`
  3. Flooring — SF — area — `#16a34a`
  4. Countertop — SF — area — `#d97706`
  5. Doors & Fixtures (Count) — EA — count — `#7c3aed`
  
  Add a custom item (name / colour / unit / kind), delete an item (deletes its markups), and selecting an item automatically switches to its matching tool.
- **Measurements** — Listed per page, click to select on the drawing, deletable individually or via “Delete selected markup”.
- **Summary** — Live totals across **all pages**, grouped by takeoff item, with markup counts and “needs scale” flags.
- **Export CSV** — Downloads `<Project Name>-quantities.csv` with a totals section (Item, Unit, Total Quantity, Markups, Pages) and a detail section (Item, Page, Quantity, Unit).

## How to run it

### Option 1 — Just open it
Download / clone this repo and open `index.html` in a modern browser. (PDF upload works best when served over http — see Option 2/3 if your browser blocks local PDF.js workers.)

### Option 2 — Local server
```bash
cd takeoff-tool-github
python3 -m http.server 8080
# open http://localhost:8080
```
Or `npx serve .`

### Option 3 — GitHub Pages
1. Push this folder to a GitHub repo (e.g. `takeoff-tool`).
2. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. Wait ~1 minute, then open `https://<your-username>.github.io/<repo-name>/`.

No build settings are needed — `index.html` at the root is the whole app.

## How persistence works

| Data | Where |
|---|---|
| Projects, takeoff items, measurements (normalized 0–1 points), per-page scales | `localStorage` key `takeoff_tool_v1` |
| Uploaded PDF file bytes | `IndexedDB` database `takeoff-tool-db`, store `pdfs`, keyed by project id |

This means:
- Everything survives reloads **in the same browser on the same device/origin**.
- Data does **not** sync between browsers/devices — export CSV for records you need elsewhere.
- Clearing site data / browser storage deletes projects and PDFs.
- If a PDF is missing from IndexedDB (e.g. storage was cleared but localStorage survived), the app keeps your measurements/scales and prompts you to re-upload the PDF.

## Tech / dependencies

- Single `index.html` with inline CSS + vanilla JavaScript — no framework, no `@hatch` dependencies, no build step.
- Only external dependency: **PDF.js 3.11.174** from cdnjs (`pdf.min.js` + `pdf.worker.min.js`), loaded via CDN — an internet connection is needed for PDF rendering. The demo plan and all measuring work offline once the page is cached, except PDF rendering needs that CDN file.

## Keyboard shortcuts

- `Enter` — finish current length/area
- `Esc` — cancel current markup / close calibrate dialog
- `Backspace` / `Delete` — undo last point while drawing
- Double-click — finish current length/area

## Notes / differences from the hosted version

This is a standalone copy of the hosted Takeoff Tool (same math, presets, seeded items, demo plan, CSV format, and UI). The only architectural change is storage: the hosted version used a server database + blob storage; this version uses `localStorage` + `IndexedDB` so it can run anywhere static files are served.
