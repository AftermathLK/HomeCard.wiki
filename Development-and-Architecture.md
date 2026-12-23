# Development & Architecture

HomeCard is a TypeScript monorepo built around one key principle: **there is a single card renderer, and it runs in a browser in both the editor and the print engine.**

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Web UI** | React 19 · TypeScript · Vite · Tailwind CSS v4 · Zustand / Immer | Fast HMR, typed document model, structural-sharing undo/redo |
| **Card Renderer** | DOM + inline SVG in physical CSS units (`in`, `pt`) | Exact parity between browser editor and 300 DPI export |
| **Backend** | Node.js **24.7+** · Fastify 5 · SQLite (`node:sqlite`) · `crypto.argon2` | Single language across stack; zero external DB container |
| **Imaging** | Sharp / libvips · `heic-convert` | Lanczos resampling, EXIF orientation, ICC profiles, density tags |
| **Print Engine** | Headless Chromium (Playwright) | Device-pixel screenshots & vector PDF text/SVG |
| **PDF Post-Processing** | `pdf-lib` · Ghostscript | `TrimBox` / `BleedBox`, `OutputIntent`, CMYK conversion, PDF proofs |
| **Face Detection** | Immich face boxes → bundled `@vladmandic/face-api` → saliency | Fully offline fallback; never uploads photos |
| **Storage** | JSON card docs on disk (atomic writes + snapshots) + SQLite | Easy to back up, inspect, and isolate per user |

---

## The "One Renderer" Pipeline

```mermaid
flowchart TB
  DOC["CardProject JSON\n(inches, pt, theme tokens, resolution-independent crops)"]
  DOC --> ED["Browser Editor\n&lt;CardSurface mode='editor'&gt;\n96 CSS px/in · CSS transform scale(zoom)\n≤1600 px previews · Web Worker polish"]
  DOC --> PR["Server Print Engine\nHeadless Chromium → /render.html\n&lt;CardSurface mode='print'&gt;\ndeviceScaleFactor = 300 / 96 = 3.125\nFull-res originals · Server polish"]
  PR --> OUT1["PNG / JPEG via Sharp\n(exact px · sRGB · 4:4:4 JPEG)"]
  PR --> OUT2["PDF via pdf-lib + Ghostscript\n(vector text · TrimBox/BleedBox · CMYK)"]
```

Why the export matches the editor pixel for pixel:
1. **Physical units everywhere** (`in`, `pt`): zooming uses CSS `transform`, so line breaks and `fitTextSize()` auto-fit never reflow between screen and print.
2. **Exact DPI scaling:** `deviceScaleFactor = 300 / 96 = 3.125` turns a `5.25 × 7.25″` page into exactly `1575 × 2175` pixels.
3. **Shared font stylesheet:** both browsers load `/api/fonts/fonts.css` and wait on `document.fonts.load()`.
4. **Shared pixel polish:** `packages/shared/src/adjustments.ts` runs identically in the browser Web Worker and on the server's full-resolution source — **never** CSS `filter`, which forces Chromium to rasterize text/vector subtrees in PDFs.
5. **Vector fidelity:** text, foil gradients (`background-clip: text`), inline SVG ornaments, QR codes, clip paths, scrims, and crop/fold marks stay vector in exported PDFs.

---

## Repository Layout

```text
HomeCard/
├─ Dockerfile                multi-stage build (web + server → slim runtime w/ Chromium + Ghostscript)
├─ docker-compose.yml        hardened single-container deployment
├─ docker/                   entrypoint.sh (PUID/PGID + privilege drop) & unraid.sh
├─ packages/shared/          pure TS shared by BOTH web & server:
│  └─ src/                   types, formats, units, color, harmony, adjustments, crop, fonts,
│                            holidays, ornaments, templates, guardian, immich allowlist,
│                            backdrops, qr, addresses, mailing, csv, render, stylepack, project
├─ apps/server/              Fastify 5 API, auth guard, SQLite, Argon2id/AES-256-GCM,
│  └─ src/                   ReadOnlyImmichClient, stock providers, media, fonts, styles,
│                            projects, addresses, render (Chromium/Sharp/pdf-lib/Ghostscript/HTML E-Card)
├─ apps/web/                 React 19 editor, auth.html, render.html (headless print entry)
│  └─ src/                   CardSurface, home, setup, addresses, editor panels, picker, export, settings
├─ data/styles/              21 bundled CC0 style packs seeded into /data/styles
├─ scripts/                  collect-fonts, collect-vendor, generate-textures, generate-mega-layouts
└─ docs/                     ARCHITECTURE, SECURITY, STYLE_PACKS, VERIFICATION, public-domain screenshots
```

---

## Local Development

**Requirements:** Node.js **24.7+**, npm 10+, Chrome/Chromium (or `npx playwright install chromium`). Ghostscript is optional (needed only for CMYK and PDF proofs).

```sh
npm install
npm run dev          # API on :8787 + Vite HMR on :5173 (open http://localhost:5173)
```

| Script | Description |
|---|---|
| `npm run assets` | Copies bundled OFL fonts and face-detection model files into build paths |
| `npm run build` | Builds assets, web app (Vite), and server bundle (esbuild) |
| `npm start` | Runs the production server on `:8787` |
| `npm run typecheck` | Type-checks `shared`, `server`, and `web` |
| `npm test` | Runs unit tests (layout, crop, colour, Print Guardian, templates, backdrops, QR, imposition, HTML E-Card, mail merge, snapshots, read-only Immich allowlist, auth, isolation, SVG sanitising, metadata scrubbing) |
| `npm run layouts:mega` | Generates the deterministic mega layout style-pack library |

In development, data is stored in `./.devdata` with an auto-generated dev encryption key.

---

## Legal & Third-Party Notes

* **Not affiliated** with Immich, Pixabay, Unsplash, Openverse, Lime Technology (Unraid), Avery, or any named print vendor.
* **Bundled fonts:** SIL Open Font License (or Apache-2.0).
* **Bundled style packs:** CC0 (collections created with AI assistance; see [`THIRD_PARTY_NOTICES.md`](https://github.com/AftermathLK/HomeCard/blob/main/THIRD_PARTY_NOTICES.md)).
* **Ghostscript:** AGPL-3.0, invoked as a separate unmodified program in the Docker image.
* **Licence:** HomeCard is released under the [MIT Licence](https://github.com/AftermathLK/HomeCard/blob/main/LICENSE).

---

## Screenshot Credits

All UI screenshots in this wiki were captured on a demo install with the fictional *"Rivera Family"*. Every photo shown is public domain (CC0 1.0 or Public Domain Mark), found via HomeCard's built-in Openverse search:

| Photo | Photographer / Source | Licence |
|---|---|---|
| Snow Globe | Travel Photographer (StockSnap) | CC0 1.0 |
| Snow Winter | Ostap Senyuk (StockSnap) | CC0 1.0 |
| Hot Chocolate | Tohm Brigitte (StockSnap) | CC0 1.0 |
| Hot Chocolate | Anthony Delanoix (StockSnap) | CC0 1.0 |
| Cabin Woods | Spencer Selover (StockSnap) | CC0 1.0 |
| Spring Flowers Garden | rawpixel | CC0 1.0 |
| Pink Peonies, Stratford Ontario | Onasill / Bill Badzo (Flickr) | Public Domain Mark |
| White Tulips | amalthus (Flickr) | CC0 1.0 |

Technical diagrams (`bleed-trim-safe.png`, `fold-spreads.png`, `duplex-imposition.png`) were created specifically for this wiki.
