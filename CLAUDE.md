# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained HTML file (`index.html`) — a mobile-first travel guide/itinerary for a family Italian Riviera cruise (Celebrity Xcel, July 2026). It's published as a static site via GitHub Pages, meant to be opened on phones and added to the home screen (see the `#install` A2HS instructions section in the page itself).

There is no build system, package manager, or test suite — this is a hand-authored static HTML/CSS/JS artifact treated as a finished, static asset.

## Deployment

**Live URL**: https://mattix013.github.io/riviera-app/

Hosted on GitHub Pages from the public repo `mattix013/riviera-app`, serving from the `main` branch, root `/`. Pages auto-rebuilds on every push to `main` (~30–90 seconds to go live).

- **Preview locally**: open `index.html` directly in a browser (`open index.html` on macOS), or serve it (`python3 -m http.server`) if testing service-worker/A2HS-style behavior that needs `http://` rather than `file://`.
- **Deploy an update**: overwrite `index.html` with the newer version, then from this folder:
  ```bash
  git add index.html
  git commit -m "Update travel guide"
  git push
  ```
  The same live URL updates automatically — no need to touch GitHub Pages settings again.
- No lint/build/test commands exist for this repo.

## Architecture

Everything lives in one ~3,500-line HTML file with inline `<style>` and `<script>` blocks (Leaflet.js is vendored inline as well, not loaded from a CDN, so the page works with just one file and no external JS dependency at runtime beyond Google Fonts and OpenStreetMap tiles).

The page is one long scrolling document, not a JS-routed SPA:
- `#cover` — a card grid linking (via plain `<a href="#anchor">`) to each day/section.
- `#install` — Add-to-Home-Screen instructions (dismissible, no persistence).
- A `.day-block` per day/port (`#ship`, `#day2`…`#day6`, `#essentials`), each containing:
  - A `.hero` header.
  - One or more `.stop` sections (a stop = a sight/place/restaurant write-up).
  - A `<nav class="stops-strip">` — an in-page jump list of stops for that day.

**Per-day maps are independent, duplicated blocks.** Each day/port group (Nice/Èze/Monaco, Cinque Terre, Portofino, Rome, Capri) has its own `<script>` block with:
- An `ALL` array of POI objects (`{n, city, t, c, lat, lng, q, pid, d}` — name, city-tag for filtering/coloring, title, color, coordinates, Google Maps query, optional Google place ID, description).
- Its own `makeMap(elId, stops, fit)` and `initMaps()` functions that instantiate a Leaflet map into a specific `<div>`, pinning that day's `ALL` stops.

This pattern is copy-pasted per day rather than shared/parameterized — when adding or editing a stop, find the correct day's `<script>` block (search by `city:` tag or place name) and edit its `ALL` array; don't assume one shared data source drives all maps.

Each place link uses Google's `pid` (place ID) when available for a precise Maps deep link, falling back to the `q` text query otherwise.

## Working with this file

- Treat `index.html` as a finished asset: prefer surgical edits over rewrites, and preserve the existing structure/patterns (per-day script blocks, `.stop` section format, `stops-strip` nav) when adding content.
- Because the whole app is one file, use line-anchored search (e.g. `grep -n "id=\"day4"` ) to jump to a section rather than reading the file in full.
