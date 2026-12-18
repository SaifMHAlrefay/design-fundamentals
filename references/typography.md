# Typography

## Choosing and pairing

- Start with **one high-quality family** with enough weights (and ideally a variable version).
  Add a second only for clear contrast (e.g. a serif or display face for headings with a sans
  for UI/body, or a mono for code/data).
- Pair by contrast of style but similarity of proportions (x-height, width); avoid two faces
  that are similar-but-different (two geometric sans).
- Choose for the job: UI and small sizes need open apertures, generous x-height, clear
  distinctions (Il1, 0O) — e.g. Inter, IBM Plex Sans, Source Sans 3, Noto Sans, SF Pro (Apple
  platforms only), Roboto Flex. Display faces can be expressive.
- Check language support (Arabic, extended Latin), weights, italics, numerals (tabular/
  proportional), and licence (desktop vs web vs app embedding).

## Scale

Modular scale ratios (Tim Brown): 1.125 (major second), 1.2 (minor third), 1.25 (major third),
1.333 (perfect fourth), 1.5 (perfect fifth), 1.618. Dense UIs use 1.125–1.2; marketing pages
1.25–1.333 or more for headings. Example (16 px base, 1.25): 12.8, 16, 20, 25, 31.25, 39, 48.8.
Round to whole pixels/rems and keep **4–6 sizes** in active use.

## Measure, leading, tracking

- **Measure** (line length): 45–75 characters for body text, ~66 ideal (Bringhurst); set with
  `max-width: 65ch`.
- **Leading** (line-height): body 1.4–1.6; headings 1.0–1.25 (tighter as size grows); long
  lines need more leading.
- **Tracking** (letter-spacing): body default 0; large headings −0.01 to −0.03em; ALL CAPS and
  small labels +0.04 to +0.1em. **Never letter-space Arabic** (breaks connected script).
- Paragraph spacing ≈ one line; avoid both indent and space.
- Weight: 400 body, 500–600 for UI emphasis, 700+ for headings; avoid weights below 300 for small text.
- Numbers: `font-variant-numeric: tabular-nums` in tables, prices, timers.
- Practical Typography (Butterick) rules: one space after a period, real quotes/apostrophes
  (“ ” ’), en dash for ranges, avoid underlines except links, avoid faux bold/italics.

## Fluid type and variable fonts

```css
:root { --step-0: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
        --step-3: clamp(1.75rem, 1.4rem + 1.6vw, 2.75rem); }
```
Keep the minimum readable and let users zoom (never `maximum-scale=1`). Variable fonts deliver
many weights/widths in one file and allow optical sizing (`font-optical-sizing: auto`).

## Web font loading

WOFF2 only; subset to needed scripts with `unicode-range` (Latin and Arabic as separate files);
preload only the 1–2 fonts used above the fold; `font-display: swap` with a metrics-matched
fallback (`size-adjust`, `ascent-override`) to avoid layout shift — or `optional` for
non-critical fonts; self-host rather than third-party CDNs (performance and privacy).

## Arabic and bilingual (Arabic/English) typography

- Arabic is **right-to-left**, cursive (letters join), with no capital letters and no true italics;
  vowel marks (harakat) sit above/below and need vertical room.
- Arabic glyphs appear **smaller** at the same font size than Latin in many fonts — set Arabic
  ~10–20% larger or pick a pair designed to harmonise; increase line-height (1.6–1.8 for body).
- Emphasis with **weight or colour**, not italics, letter-spacing or ALL CAPS equivalents.
- Justified Arabic may use **kashida** (tatweel) elongation — browsers' support is limited; prefer
  start-aligned text on the web.
- Choose superfamilies with matching Latin and Arabic: **IBM Plex Sans Arabic**, **Noto Sans Arabic /
  Noto Naskh Arabic** (pair with Noto Sans), **Readex Pro**, **Cairo**, **Tajawal**, **Almarai**,
  **Rubik**, **Alexandria**, **Vazirmatn** (all on Google Fonts); commercial options include
  29LT and Monotype families. Dubai Font (free from the Government of Dubai) — check its licence
  terms for your use.
- Numerals: Western (0–9) vs Eastern Arabic (٠–٩) — pick per brand/audience and apply consistently.
- Bidirectional text: mark language (`lang="ar"`), direction (`dir="rtl"`); use `<bdi>` or
  `dir="auto"` for user-generated strings; mirror layouts with logical CSS properties; don't
  mirror logos, media controls, clocks or graphs with time axes (time still runs left-to-right in
  most Arabic charts — verify with the audience).

## Licensing basics

Free: Google Fonts (mostly SIL Open Font License — free for commercial use, embedding allowed),
Fontshare (check terms). Commercial fonts have separate licences for desktop, web (by pageviews),
app embedding and broadcast — buy the right one in the client's name.
