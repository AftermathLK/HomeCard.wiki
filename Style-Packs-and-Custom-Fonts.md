# Style Packs & Custom Fonts

Style Packs extend HomeCard with new palettes, paper textures, metallic foils, SVG ornaments, full-colour stickers, layouts, and font pairings — all as plain JSON, SVG, and image files with **no code changes or restarts required**. HomeCard watches `/data/styles` and `/data/fonts` and live-reloads changes within a second or two.

---

## 21 Bundled Style Packs (v0.15.7)

Totals across all 21 bundled packs: **332 palettes · 228 papers/backgrounds · 45 foils · 191 ornaments · 56 stickers · 151 templates · 27 font pairings**.

The editor automatically opens packs matching the current card's occasion and folds the rest away.

| Pack Folder | Name | Ver | Palettes | Papers | Foils | Ornaments | Stickers | Layouts | Pairings | Occasions |
|---|---|---|---|---|---|---|---|---|---|---|
| `classic-paper` | Classic Paper *(starter)* | 1.0.0 | 4 | 4 | 2 | 6 | 0 | 1 | 1 | All |
| `winter-woodland` | Winter Woodland *(starter)* | 1.0.0 | 3 | 2 | 1 | 6 | 2 | 1 | 1 | Christmas, Holiday, Solstice, Hanukkah, New Year |
| `gilded-holiday` | Gilded Holiday *(starter)* | 1.0.0 | 3 | 1 | 3 | 5 | 1 | 1 | 1 | Christmas, New Year, Hanukkah, Wedding, Save the Date, Diwali, Graduation |
| `spring-garden` | Spring Garden *(starter)* | 1.0.0 | 3 | 1 | 1 | 5 | 1 | 1 | 1 | Easter, Mother's Day, Wedding, Save the Date, Birth, Thank You, Passover, 1st Birthday, Valentine's |
| `autumn-harvest` | Autumn & Thanksgiving | 1.1.0 | 27 | 18 | 2 | 14 | 4 | 11 | 0 | Thanksgiving, Thank You, Moving |
| `autumn-lanterns` | Autumn Lanterns *(v0.15.4)* | 1.0.0 | 4 | 3 | 2 | 3 | 0 | 3 | 2 | Thanksgiving, Halloween, Moving |
| `baby-birthdays` | Baby & Birthdays | 1.0.0 | 33 | 22 | 0 | 17 | 5 | 15 | 0 | Birth, First Birthday |
| `birthdays` | Birthdays | 1.1.0 | 3 | 4 | 3 | 4 | 0 | 5 | 0 | Birthday |
| `botanical-thank-you` | Botanical Thank You *(v0.15.4)* | 1.0.0 | 4 | 3 | 2 | 3 | 0 | 3 | 2 | Thank You, Mother's Day, Wedding |
| `cozy-christmas` | Cozy Christmas *(v0.15.4)* | 1.0.0 | 4 | 3 | 2 | 3 | 0 | 3 | 2 | Christmas, Holiday |
| `everyday-styles` | Everyday Styles | 1.0.0 | 42 | 28 | 12 | 15 | 7 | 18 | 15 | All |
| `halloween` | Halloween | 1.1.0 | 9 | 8 | 2 | 4 | 2 | 4 | 0 | Halloween |
| `lights-and-faith` | Festivals of Light & Faith | 1.0.0 | 27 | 18 | 0 | 14 | 5 | 11 | 0 | Hanukkah, Kwanzaa, Diwali, Eid al-Fitr, Eid al-Adha, Lunar New Year, Passover, Rosh Hashanah |
| `love-weddings` | Love & Weddings | 1.1.0 | 33 | 22 | 2 | 19 | 6 | 15 | 0 | Wedding, Save the Date, Valentine's |
| `milestones` | Graduation, Moving & Thank You | 1.0.0 | 24 | 16 | 0 | 14 | 3 | 10 | 0 | Graduation, Moving, Thank You, Save the Date |
| `modern-birthdays` | Modern Birthdays *(v0.15.4)* | 1.0.0 | 4 | 3 | 2 | 3 | 0 | 3 | 2 | Birthday, First Birthday |
| `mothers-fathers-day` | Mother's & Father's Day | 1.1.0 | 12 | 10 | 2 | 5 | 3 | 6 | 0 | Mother's Day, Father's Day, Thank You |
| `new-year-parties` | New Year & Parties | 1.1.0 | 18 | 12 | 2 | 9 | 3 | 7 | 0 | New Year, Holiday, Graduation, 1st Birthday, Wedding |
| `spring-easter` | Spring & Easter | 1.1.0 | 21 | 14 | 2 | 10 | 4 | 10 | 0 | Easter, St. Patrick's, Mother's Day, Thank You |
| `summer` | Summer & the Fourth | 1.0.0 | 18 | 12 | 0 | 12 | 5 | 7 | 0 | July 4th, Father's Day, Graduation, Thank You |
| `winter-holidays` | Winter Holidays | 1.1.0 | 36 | 24 | 3 | 20 | 5 | 16 | 0 | Christmas, Holiday, Solstice, New Year |

> **Version-aware upgrades:** HomeCard compares pack `version` numbers on startup so updated bundled packs refresh cleanly while keeping your own custom packs untouched.

---

## Adding Custom Fonts

1. Drop `.ttf`, `.otf`, `.woff`, or `.woff2` files into your `fonts` volume (`/data/fonts`), **or** upload them via **Settings → Fonts → Upload**.
2. They appear immediately under **Your fonts** (marked with a `★`) across every font picker for all household users.
3. Exported PDFs embed custom fonts as real, selectable, searchable **vector text** (subset TrueType/CFF).

Only install fonts and artwork you are licensed to print.

---

## Three Ways to Add Artwork / Style Packs

| Goal | How |
|---|---|
| **Upload a few textures, SVGs, or stickers** | **Settings → Style packs → Upload assets** (or use Decor panel upload buttons). Files land in `/data/styles/_uploads/<kind>/` under a **My Uploads** pack. |
| **Import a `.zip` or `.json` pack** | **Settings → Style packs → Import pack** (admins only — packs are shared). Limits: **150 MB** upload / **300 MB** unpacked. Paths are checked against zip-slip; only `.json`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.md`, and `.txt` are extracted. |
| **Author your own pack folder** | Create `/data/styles/<pack-id>/pack.json` and place assets relative to that folder. |

---

## Pack Folder Structure & Manifest

```text
/data/styles/
├─ style-pack.schema.json       ← JSON Schema for VS Code autocomplete & validation
├─ my-pack/
│  ├─ pack.json                 ← also accepted: style-pack.json, stylepack.json
│  ├─ textures/linen.jpg        ← seamless tiles: tileSizeIn × 300 px (e.g. 600×600 for 2")
│  ├─ ornaments/corner.svg      ← recolourable vector SVG (needs viewBox)
│  ├─ stickers/mitten.png       ← full-colour PNG/SVG (300 px per printed inch)
│  └─ templates/hero.json       ← external template file
└─ just-palettes.json           ← single-file pack (palettes/pairings) also works
```

Minimal `pack.json`:

```jsonc
{
  "$schema": "../style-pack.schema.json",
  "id": "my-pack",                       // unique; letters, numbers, - and _; ≤ 64 chars
  "name": "My Pack",
  "version": "1.0.0",
  "author": "You",
  "license": "CC0-1.0",
  "occasions": ["christmas", "new-year"], // omit or [] to show on every occasion
  "palettes": [
    {
      "id": "forest-night",
      "name": "Forest Night",
      "colors": {
        "background": "#132a1f",         // background, text, and accent are required
        "text": "#f2ede1",
        "accent": "#d9b765",
        "accent2": "#9fc2a8",            // optional (derived automatically if omitted)
        "surface": "#1b382a"
      }
    }
  ]
}
```

Templates use **normalised `[x, y, width, height]` coordinates (0–1)** relative to the trim box, so one layout automatically adapts to 5×7, A2, 6×8, square, and ISO sizes. Use theme tokens (`@background`, `@text`, `@textMuted`, `@accent`, `@accent2`, `@surface`, `@onPhoto`, `@scrim`) and dynamic text tokens (`{{year}}`, `{{nextYear}}`, `{{lastYear}}`, `{{family}}`, `{{initial}}`).

### Rules for Recolourable SVG Ornaments
* Use `fill` and `stroke` **attributes** (not inline `style="fill:…"`).
* Add `class="tone2"` to shapes that should follow **colour 2** (`@accent2`).
* Always include a `viewBox` (HomeCard strips fixed `width`/`height`).
* For artwork that must keep its own colours/gradients, set `"recolorable": false`.
* All SVGs are strictly sanitised (`<script>`, event handlers, `<foreignObject>`, external `href`/`url()`, and `@import` are stripped).

For the complete schema reference, see [`docs/STYLE_PACKS.md`](https://github.com/AftermathLK/HomeCard/blob/main/docs/STYLE_PACKS.md).

---

## Deterministic Mega Layout Generator

HomeCard includes a built-in parametric layout library generator (`scripts/generate-mega-layouts.mjs`) that builds:

* `layouts-generic-0p` … `layouts-generic-6p` — 50 layouts per photo count (0–6) for every occasion
* `layouts-<occasion-id>` — 12 themed layouts per photo count for each of the 29 occasions (with 5 recolourable occasion ornaments each)

```sh
npm run layouts:mega                               # writes dist/mega-layouts + zip
npm run layouts:mega -- --per-occasion-count=15    # 10–20 themed layouts per count
npm run layouts:mega -- --generic-count=60 --no-zip
npm run layouts:mega -- --review=dist/review       # also generates contact sheets
```

Extract `dist/homecard-mega-layouts.zip` into `/data/styles` to install; delete the `layouts-*` folders to remove. The generator validates distinct geometry, safe zones, contrast ratios, zero hardcoded years, SVG sanitisation, and schema compliance before writing.
