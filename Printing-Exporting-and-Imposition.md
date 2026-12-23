# Printing, Exporting & Imposition

HomeCard uses the **exact same DOM + SVG renderer** in your browser editor and inside headless Chromium on the server — guaranteeing pixel-for-pixel parity between what you design and what prints.

---

## Card Print Anatomy (Bleed, Trim, Safe & Crop Marks)

![Diagram showing slug, crop marks, bleed zone, trim line, and safe zone on a 5x7 card](images/bleed-trim-safe.png)

---

## Export Formats

| Format | Details | Best For |
|---|---|---|
| **PDF 300 DPI** | Vector text with **embedded fonts**, inline vector SVGs & QR codes, `TrimBox` + `BleedBox`, optional crop/fold marks, **sRGB** or **CMYK** (Ghostscript + optional custom ICC profile) | Print shops, Staples/FedEx, Vistaprint, local presses, N-up home printing |
| **PNG 300 DPI** | Lossless exact pixels (e.g. `1575 × 2175 px` for 5×7 with bleed), sRGB ICC profile, 300 DPI density tag | Zazzle, Canva Print, borderless home print |
| **JPEG 300 DPI** | Quality 98–100 with **4:4:4 chroma subsampling** (keeps red and green lettering sharp without colour bleed) | Mpix, Shutterfly, Walgreens, CVS, Costco |
| **Digital Share Pack** | 1080 px short-edge images, trimmed (no bleed) | Texting, email, and social media |
| **Interactive HTML E-Card** *(v0.15.6)* | Single self-contained, zero-dependency `.html` file. Works **100% offline** in any browser — recipients flip flat cards or open folded cards in 3D, with zero external requests or server exposure. | Emailing/sending an interactive digital card |

---

## Printer Vendor Presets

Choose a preset when creating a card (or later in **Card setup**). Presets automatically configure bleed, safe margin, colour space, and recommended format.

| Preset | Bleed | Safe Margin | Recommended Format | Notes |
|---|---|---|---|---|
| **Generic 300 DPI** | `0.125"` | `0.25"` | PDF (sRGB) | Industry standard for most labs & print shops |
| **Mpix** | `0.125"` | `0.25"` | JPEG 100 (4:4:4) | sRGB, 300 DPI |
| **Shutterfly** | `0.125"` | `0.25"` | JPEG | Upload-your-own-design; 25 MB upload cap |
| **Walgreens / CVS / Costco** | `0"` | `0.20"` | JPEG | Photo print at exact size; choose *Fit / No crop*; flat cards only (20 MB cap) |
| **Vistaprint** | `0.105"` | `0.21"` | PDF | Upload-your-design template spec |
| **Staples / FedEx Office** | `0.125"` | `0.25"` | PDF (CMYK, crop marks) | Recommended for in-store production |
| **Zazzle / Canva Print** | `0.125"` | `0.25"` | PNG (or PDF) | Full-bleed 300 DPI upload |
| **Borderless Home Print** | `0"` | `0.20"` | PNG | Exact size; accounts for slight borderless expansion |

> *Specs reflect published vendor guidance when written — always double-check your printer's current template before placing a large order.*

---

## Expected 300 DPI Pixel Dimensions

| Card | Output Page | Exact Pixels @ 300 DPI |
|---|---|---|
| 5×7 flat, 0.125″ bleed | 5.25 × 7.25″ | **1575 × 2175** |
| 5×7 flat, no bleed (photo lab) | 5 × 7″ | 1500 × 2100 |
| 5×7 flat, bleed + crop marks | 5.9 × 7.9″ | 1770 × 2370 |
| 4×8, bleed | 4.25 × 8.25″ | 1275 × 2475 |
| 5×5, bleed | 5.25 × 5.25″ | 1575 × 1575 |
| A2 (4.25×5.5), bleed | 4.5 × 5.75″ | 1350 × 1725 |
| 6×8, bleed | 6.25 × 8.25″ | 1875 × 2475 |
| 5×7 folded spread, bleed | 10.25 × 7.25″ | **3075 × 2175** |
| 7×5 landscape tent spread, bleed | 7.25 × 10.25″ | **2175 × 3075** |

The Export dialog's **You'll get** summary always displays the exact calculated dimensions before you run the export.

---

## Folded Cards: Spreads vs. Panels

![Side-fold versus top-fold tent card spread layout diagram](images/fold-spreads.png)

* **Print spreads** (what most labs expect): exports two pages — *Outside (back | front)* and *Inside (left | right)*. Bleed is applied on **outer edges only** (never across the crease). With crop marks enabled, a **dashed fold mark** marks the centre line.
* **Top-fold (tent) landscape cards:** HomeCard automatically prints the outside **back panel upside-down (180°)** above the front so it reads right-side-up after folding.
* **Separate panels:** exports four individual files (Front, Inside Left, Inside Right, Back) plus a ZIP download.

---

## Home-Printer Sheet Imposition (N-up & Duplex) *(v0.15.5)*

![Home-printer 4-up duplex sheet imposition diagram](images/duplex-imposition.png)

Print cards at home on full-size sheets straight from the PDF export dialog:

* **5 sheet sizes:** US Letter (`8.5 × 11"`), US Legal (`8.5 × 14"`), Tabloid / Ledger (`11 × 17"`), **A4**, and **A3**.
* **Grids:** `1-up`, `2-up`, `4-up`, `6-up`, `8-up`, or **Fit max** (automatically selects the highest count that fits with ≥ 0.125″ sheet margins).
* **Smart orientation:** automatically picks portrait or landscape sheets and rotates cards 90° when it yields larger printer margins.
* **Live sheet diagram:** previews exact card placement right inside the Export dialog.
* **Duplex flip alignment:** matches **Long-edge** or **Short-edge** printer duplexing automatically so fronts and backs line up behind each other.
* **Gutter & Nudge:** configurable gap between cards (default `0.125"`) plus **back-side X / Y nudge in millimetres** to compensate for paper-tray drift.
* **Saved defaults:** configure your preferred sheet size, flip edge, gutter, and nudge once in **Settings → Printing** so every export reuses them.

> **Printing tip:** Always print imposed PDFs at **100% scale ("Actual Size")** — never *"Fit to Page"*.

---

## CMYK & Custom ICC Profiles

Switch the PDF colour space from **sRGB** to **CMYK** to convert using Ghostscript inside the container.

* Drop your print shop's `.icc` profile into `/data/config/icc/`.
* Select it in the Export dialog — HomeCard converts with that profile and updates the PDF `OutputIntent`.

---

## Export Verification

![Export dialog after PNG export showing verified size, DPI, colour space, and per-photo effective DPI](images/export.png)

After every export, HomeCard **reads the output files back from disk** and displays:

1. Exact dimensions, pixel size, DPI tag, and colour space (`sRGB` / `CMYK`).
2. **PDF checks:** `TrimBox ✓`, `BleedBox ✓`, and every font listed with embedded confirmation (`emb`).
3. **Photo resolution table:** source file used (`original file`, `RAW fullsize`, or a warning if preview fell back), pixels drawn, and effective DPI (green ≥ 250, amber 180–249, red < 180).
4. **Metadata check:** confirms **`Metadata: none`** (EXIF, GPS, XMP, and IPTC stripped).
5. **100% pixel proof viewer:** click any exported thumbnail (or Ghostscript rasterization of the actual PDF) to inspect at 1:1 device pixels before sending to print.

### Export Pipeline

```mermaid
flowchart LR
  A["POST /api/exports"] --> B["ExportRunner Queue\n(RENDER_CONCURRENCY)"]
  B --> C["Headless Chromium\n/render.html (deviceScaleFactor = dpi/96)"]
  C --> D["PNG / JPEG via Sharp\n(sRGB ICC · 300 DPI · 4:4:4)"]
  C --> E["Vector PDF via pdf-lib\n(TrimBox · BleedBox · OutputIntent)"]
  E --> F["Optional Ghostscript\n(CMYK · PDF proofs)"]
  D --> G["Metadata Scrub\n(EXIF/XMP/IPTC/Info)"]
  F --> G
  G --> H["Read-back Verification\n+ Ephemeral Cleanup"]
```
