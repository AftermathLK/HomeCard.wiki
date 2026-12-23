# Occasions, Sizes & Design

HomeCard includes curated holiday presets, international card sizes, open-licence fonts, metallic foils, offline vector patterns, and stock-background integrations — everything works out of the box without internet access.

---

## 29 Built-in Occasions

Every occasion ships with greetings in **5 styles** (*Short & Sweet*, *Warm*, *Formal*, *Humorous*, and *Family Update*), colour palettes, ornaments, a default font pairing, and smart year calculation.

### Winter & Year-End
| Occasion | Typical Date | ID |
|---|---|---|
| Christmas | December 25 | `christmas` |
| Hanukkah | 8 nights in Kislev (Nov–Dec) | `hanukkah` |
| Kwanzaa | December 26 – January 1 | `kwanzaa` |
| Season's Greetings | December | `holiday` |
| Winter Solstice | December 21 | `winter-solstice` |
| New Year's | January 1 | `new-year` |

### Spring & Summer
| Occasion | Typical Date | ID |
|---|---|---|
| Valentine's Day | February 14 | `valentines` |
| Lunar New Year | January–February | `lunar-new-year` |
| St. Patrick's Day | March 17 | `st-patricks` |
| Easter | March–April | `easter` |
| Passover | March–April | `passover` |
| Eid al-Fitr | End of Ramadan | `eid-al-fitr` |
| Eid al-Adha | 10 Dhu al-Hijjah | `eid-al-adha` |
| Mother's Day | May (US: 2nd Sunday) | `mothers-day` |
| Father's Day | June (US: 3rd Sunday) | `fathers-day` |
| Graduation | May–June | `graduation` |
| Independence Day | July 4 | `july-4` |

### Autumn
| Occasion | Typical Date | ID |
|---|---|---|
| Rosh Hashanah | September–October | `rosh-hashanah` |
| Diwali | October–November | `diwali` |
| Halloween | October 31 | `halloween` |
| Thanksgiving | November (US: 4th Thursday) | `thanksgiving` |

### Life Milestones & Custom
| Occasion | Date | ID |
|---|---|---|
| Birth Announcement | Any time | `birth` |
| Birthday | Any time | `birthday` |
| First Birthday | Any time | `first-birthday` |
| Moving / New Home | Any time | `new-home` |
| Wedding | Any time | `wedding` |
| Save the Date | Any time | `save-the-date` |
| Thank You | Any time | `thank-you` |
| Custom Occasion | Any time | `custom` |

---

## Card Sizes (Imperial, Metric & Saved Sizes)

All built-in sizes support **flat** (front or front + back) and **folded** (front, inside-left, inside-right, back) layouts. Square cards are single-orientation; rectangular cards support both portrait and landscape.

| Size | Dimensions | Recommended Envelope | Notes |
|---|---|---|---|
| **5 × 7"** | 5 × 7 in | A7 | Classic US holiday card |
| **4 × 8" Photo Card** | 4 × 8 in | #10 slim | Tall/wide photo-card format |
| **5 × 5" Square** | 5 × 5 in | 5½" square | Modern square (extra US postage) |
| **A2 note card** | 4.25 × 5.5 in | A2 | Quarter-fold US Letter sheet |
| **6 × 8"** | 6 × 8 in | — | Large statement card |
| **4 × 6" Postcard** | 4 × 6 in | A6 (US) | Budget photo-lab print size |
| **A6** *(ISO)* | 105 × 148 mm | C6 | Standard UK/EU card; folded fits A5 |
| **A5** *(ISO)* | 148 × 210 mm | C5 | Large card; folded fits A4 |
| **A4** *(ISO)* | 210 × 297 mm | C4 | Invitation, poster card, or certificate |
| **DL** *(ISO)* | 99 × 210 mm | DL | Slim ⅓-A4 card |
| **Square 150 mm** *(ISO)* | 150 × 150 mm | 155 / 160 mm square | Popular EU square card |
| **Custom size** | 2–14 in (51–355 mm) | Custom | Any finished dimension |

* **Unit toggle:** switch seamlessly between **inches** and **millimetres**.
* **Saved sizes:** name and save up to **30** custom card-stock sizes per user.
* **Star favourites:** pin your most-used sizes to the top of the card-size picker.

---

## Pattern & Paper Studio (18 Offline Vector Backdrops)

![Pattern & Paper Studio showing vector backdrops on the left and a watercolour Mother's Day card](images/pattern-studio.jpg)

Every Pattern Studio backdrop is **seeded procedural SVG** — crisp vector art at any DPI, zero internet required, and automatically linked to your card's palette (including Color Harmony!). Shuffle the seed for a new variation and tune amount, size, and strength.

| Backdrop | ID | Description |
|---|---|---|
| Textured cardstock | `cardstock` | Fine fibres and flecks, like heavy uncoated paper |
| Linen grain | `linen` | Woven crosshatch threads of a linen finish |
| Watercolor wash | `watercolor` | Soft layered washes bleeding in from the edges |
| Falling snow | `snowfall` | Gently falling snow, from flurries to big flakes |
| Twinkling stars | `stars` | Four-point sparkles and tiny scattered stars |
| Festive plaid | `plaid` | Woven tartan of overlapping bands and pinstripes |
| Art Deco gold border | `deco-border` | Geometric gold-foil border with fan corners |
| Scalloped frame | `scallop-frame` | Minimalist scalloped edge framing the card |
| Radial holiday glow | `radial-glow` | Warm glow of light with soft bokeh circles |
| Party confetti | `confetti` | Playful confetti slips and dots |
| Firework burst | `burst` | Celebratory starbursts radiating outward |
| Scattered hearts | `hearts` | Crisp little hearts drifting across the card |
| Autumn leaves | `leaves` | Botanical leaves with fine veins on a breeze |
| Polka dots | `polka` | Tidy staggered grid of crisp polka dots |
| Gingham check | `gingham` | Classic woven picnic check |
| Classic stripes | `stripes` | Crisp diagonal bands and fine pinstripes |
| Botanical border | `botanical-frame` | Fine hairline frame accented with leafy sprigs |
| Herringbone weave | `herringbone` | Tailored chevron lines with woven texture |

---

## Stock Backgrounds (Online, Optional)

In the editor under **Words & style → Backgrounds** (Guided) or **Backdrop** (Studio):

| Provider | Key required? | Licence | Notes |
|---|---|---|---|
| **Openverse** | No (on by default) | CC0 / Public Domain | Works immediately; disable via `OPENVERSE_ENABLED=false` or in **Settings → Server** |
| **Pixabay** | Free key | Pixabay Content Licence | Illustrations, vectors, and photos. Results cached ≤24 h; chosen images downloaded locally. |
| **Unsplash** | Free *Access Key* | Unsplash Licence | Demo tier (50 req/hr) is plenty for a household. Preview thumbnails load from `images.unsplash.com`; download is reported when used. |

Each result shows the **effective DPI** it would print at on your card. Lower-resolution textures automatically offer **Soften** so they print smoothly instead of pixelated. HomeCard stores each image's credit and licence beside the cached file.

---

## 21 Bundled Open-Licence Font Families

Served locally from the container (never from a CDN) and embedded as vector subsets in exported PDFs. All are SIL Open Font License (or Apache-2.0):

| Category | Families |
|---|---|
| **Serif** (5) | Playfair Display, Cormorant Garamond, Lora, EB Garamond, DM Serif Display |
| **Display** (4) | Cinzel, Abril Fatface, Mountains of Christmas, Bebas Neue |
| **Script** (5) | Great Vibes, Dancing Script, Parisienne, Pinyon Script, Sacramento |
| **Handwritten** (2) | Caveat, Amatic SC |
| **Sans** (5) | Montserrat, Josefin Sans, Raleway, Work Sans, Nunito |

Plus **upload your own** `.ttf`, `.otf`, `.woff`, or `.woff2` fonts — see [Style Packs & Custom Fonts](Style-Packs-and-Custom-Fonts).

---

## 12 Built-in Metallic Foils

Foil gradients fill vector glyph outlines directly in PDF exports (digital labs print them as rich metallic-*looking* colour; they do not emit a separate hot-foil spot layer).

`Gold foil` · `Silver foil` · `Rose gold foil` · `Copper foil` · `Champagne foil` · `Ruby foil` · `Emerald foil` · `Sapphire foil` · `Amethyst foil` · `Antique bronze` · `Pearl shimmer` · `Prismatic foil`

Style packs add **45** additional foil gradients across the bundled collections.

---

## Ornaments & Stickers

* **79 built-in procedural SVG ornaments** (recolourable to 1 or 2 theme colours, crisp vector paths)
* **191+ ornaments** and **56+ full-colour stickers** from the 21 bundled style packs — see [Style Packs & Custom Fonts](Style-Packs-and-Custom-Fonts).
