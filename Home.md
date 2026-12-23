# HomeCard Wiki

**Self-hosted, print-ready holiday and occasion cards, made from your own photos.**

![A Christmas card in HomeCard's mockup preview on a wooden desk](images/preview.jpg)

HomeCard is a greeting card studio you run on your own server in a single Docker container. Pick photos from **Immich**, a read-only photo folder, your phone, or past cards; choose an occasion; customize the layout, colours, polish, and wording; then export real **300 DPI** files accepted directly by print labs or optimized for duplex home printing.

> **Version:** `0.15.7` · **Licence:** MIT · **Platform:** Any Docker host (with a ready-made script for Unraid)  
> **Privacy:** No cloud account · No telemetry · Read-only Immich · Metadata-scrubbed exports

---

## Why HomeCard?

* **One Docker container.** No external cloud account, no subscription, no tracking.
* **Built for the whole household.** Invite-only accounts with private-by-default cards, uploads, exports, Immich libraries, and encrypted address books.
* **Print-lab quality.** Real 300 DPI output, bleed and safe zones, `TrimBox` / `BleedBox`, vector text with embedded fonts, sRGB or CMYK (via Ghostscript), and 4:4:4 JPEG chroma.
* **Read-only Immich.** Two independent enforcement layers block every mutating request and refuse API keys with write permissions.
* **Home-printer friendly.** Multi-up sheet imposition (1/2/4/6/8-up on Letter, Legal, Tabloid, A4, A3) with duplex flip alignment and millimetre nudge.
* **Clean files.** Exports carry no EXIF, GPS, XMP, or camera serial metadata.
* **Digital sharing too.** Send a self-contained, offline interactive **HTML E-Card** (3D flip or folded open view) or 1080 px share images.

---

## Quick Navigation

| Guide | What you'll find |
|---|---|
| **[Installation & Deployment](Installation-and-Deployment)** | Docker Compose, plain `docker run`, Unraid script, reverse proxy/HTTPS, updates, and backups |
| **[Configuration Reference](Configuration-Reference)** | Complete table of environment variables, defaults, and precedence rules |
| **[Getting Started & Editor](Getting-Started-and-Editor)** | First-run setup, Guided vs Studio modes, Smart Crop, Photo Polish, QR codes, Print Guardian |
| **[Occasions, Sizes & Design](Occasions-Sizes-and-Design)** | All 29 occasions, card sizes (imperial & metric), 21 fonts, 12 foils, 18 Pattern Studio backdrops, stock images |
| **[Immich Integration](Immich-Integration)** | Read-only API key setup, exact scope checklist, dual-layer security model, albums/tags/memories |
| **[Address Book, Envelopes & Mail Merge](Address-Book-Envelopes-and-Mail-Merge)** | Encrypted contacts, CSV import/export, `{{salutation}}` mail merge, 14 envelope sizes, 12 Avery label sheets |
| **[Printing, Exporting & Imposition](Printing-Exporting-and-Imposition)** | PDF/PNG/JPEG/Share/HTML E-Card, 8 vendor presets, spreads, N-up duplex imposition, Past cards reuse |
| **[Style Packs & Custom Fonts](Style-Packs-and-Custom-Fonts)** | All 21 bundled style packs, uploading artwork, `pack.json` schema, SVG rules, mega layout generator |
| **[Security & Privacy](Security-and-Privacy)** | Multi-user isolation, Argon2id/CSRF/CSP, AES-256-GCM secrets, container hardening, self-verification |
| **[Troubleshooting & Verification](Troubleshooting-and-Verification)** | Common issues, CLI recovery commands, `/health` & System status, post-install checklist |
| **[Development & Architecture](Development-and-Architecture)** | Monorepo layout, one-renderer pipeline, PDF fidelity rules, dev commands, screenshot credits |

---

## At a Glance

| | |
|---|---|
| ![Guided editor showing photo panel and card front](images/editor.jpg) **Guided & Studio Editors.** Start with 4 guided steps or switch to free-form layers, inspector, snap guides, and undo/redo. | ![Print Guardian traffic light checks](images/checks.jpg) **Print Guardian.** Checks effective DPI, safe zones, faces, contrast, overflow, and fonts before you export. |
| ![Pattern and Paper Studio with watercolour wash](images/pattern-studio.jpg) **18 Offline Vector Backdrops.** Cardstock, linen, watercolour, snow, plaid, Art Deco borders, gingham, stripes, and more. | ![Verified PNG export dialog showing 1575 by 1575 px at 300 DPI](images/export.png) **Verified Exports.** Reads back every file for exact pixel size, DPI, colour space, photo DPI, and stripped metadata. |

---

## Links

* **Source code & releases:** [github.com/AftermathLK/HomeCard](https://github.com/AftermathLK/HomeCard)
* **Bug reports & feature requests:** [GitHub Issues](https://github.com/AftermathLK/HomeCard/issues)
* **Support the project:** [Ko-fi](https://ko-fi.com/aftermathlk)
