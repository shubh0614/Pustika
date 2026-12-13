# Pustika (पुस्तिका)

Client-side PDF imposition and study-printing studio. Turn PDFs, photos of notes, and text/Markdown files into print-ready booklets, N-up sheets, flash cards, and note-taking layouts—entirely in your browser, with zero uploads.

**Live app:** https://shubh0614.github.io/Pustika/

---

## Why

Printing PDFs double-sided in booklet or 2-up mode usually ends in upside-down back pages because browsers and printer drivers disagree on how to rotate landscape pages and what "long edge" vs "short edge" means.

Pustika fixes this at the PDF level: every output page is emitted as an upright **Portrait** sheet with all landscape and back-side rotations baked directly into the PDF content stream. Leave both Pustika and your print dialog on **Long edge** (the default on most printers) and every layout prints right-side up.

## Layouts

| Layout | Description | Good for |
| --- | --- | --- |
| **Booklet** | Saddle-stitch imposition; fold each session in half and staple | Textbooks, long chapters |
| **Pocket book** | 4 quarter-pages per side; cut once across the middle, stack, fold | Compact text notes |
| **Cut and stack** | 2 pages per side; cut the stack in half and stack piles (no folding) | Loose-leaf handouts |
| **2 / 4 / 6 per side** | Standard N-up grid in reading order | Papers (2), lecture slides (4 / 6) |
| **Page and notes** | One page per side with ruled lines beside it | Annotating readings |
| **Notes sheet** | Customisable note area (beside, below, or both; lines/dots/squares/blank; optional Cornell headings) | Structured study notes |
| **Flash cards** | 4, 8, 10, or 12 cards per sheet with backs aligned behind fronts | Spaced repetition decks |
| **1 per side** | Full-size pages, margin-trimmed and split into sessions | Clean reprints |

## Features

- **Inputs:** PDFs (copied as vectors, no rasterisation), images (JPG/PNG/WebP/HEIC in Safari, with optional shadow-removal cleanup), and `.txt` / `.md` files (typeset to exact point size; supports Devanagari and other non-Latin scripts). Multiple files merge in filename order.
- **Interactive 3D preview:** Drag to orbit sheets in 3D, click to flip front/back along the active printer flip edge, slide **Fold** in Booklet mode to check the crease, or switch to **Flat Spread** and step through every sheet.
- **Paper & margins:** A4, A5, A3, B5, US Letter, and US Legal; automatic margin trimming (uniform or per-page); fold gutter and spiral/punch binding margins.
- **Study tools:** Split long PDFs into independent print sessions, append an active-recall page with review checkboxes to each session, and preview/export in Black & white.
- **Single-file app:** Everything lives in `index.html`. Works offline once loaded.

## Flash card syntax

Write cards in a `.txt` or `.md` file separated by blank lines:

```text
Q: Where do the light reactions happen?
A: In the thylakoid membranes.

Mitochondria :: Makes ATP for the cell

Krebs cycle
---
Happens in the matrix
- makes NADH and FADH2

Water splits at photosystem II
```

- `Q:` / `A:` — question front, answer back
- `term :: definition` — keyword front, meaning back
- `---` — splits front from back
- Anything else — front-only note card

PDFs and photos can also be used as flash cards (one page per card, or paired front/back).

## Printing

1. Keep **Duplex flip edge** in Pustika matched to your print dialog (**Long edge** by default).
2. In the print dialog, select **Portrait**, **Actual size (100%)**, and the same **Paper size** you chose in Pustika.
3. Sideways layouts (like Booklet or 2 per side) will look rotated in the PDF preview—this is intentional so your printer doesn't auto-rotate them.

## Running locally

No build step or dependencies to install:

```bash
git clone https://github.com/shubh0614/Pustika.git
cd Pustika
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Built with

- [pdf-lib](https://pdf-lib.js.org/) — PDF creation and vector page embedding
- [PDF.js](https://mozilla.github.io/pdf.js/) — margin measurement and output thumbnails

## License

[GNU General Public License v2.0](LICENSE)
