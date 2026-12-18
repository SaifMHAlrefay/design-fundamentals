# Colour

## Useful theory

Think in **lightness, chroma (colourfulness) and hue**. Hierarchy and legibility come from
**lightness contrast**; hue mostly carries identity and meaning. A palette with good lightness
steps works even in greyscale.

## Why OKLCH (and OKLab)

HSL's "lightness" is not perceptual: `hsl(60 100% 50%)` (yellow) looks far lighter than
`hsl(240 100% 50%)` (blue). **OKLCH** (Björn Ottosson's Oklab, in CSS Color 4) is
perceptually uniform-ish: same L ≈ same perceived lightness across hues, so generated scales
are even and contrast is predictable. Supported in all modern browsers.
```css
--brand-500: oklch(62% 0.19 250);
--brand-600: oklch(55% 0.19 250);       /* hover: just lower L */
--brand-tint: color-mix(in oklch, var(--brand-500) 15%, white);
```
Watch gamut: high chroma at some hues exceeds sRGB; browsers clip/map it (P3 screens show more).

## Building a palette

1. **Brand/accent hue** (one primary; optionally one secondary).
2. **Tonal scale** of 10–12 steps per hue (e.g. 50–950): roughly even L steps from ~97% to
   ~15%; reduce chroma at the very light and very dark ends.
3. **Neutrals**: a grey scale slightly tinted toward the brand hue (chroma ~0.005–0.02) feels
   cohesive; pure grey feels sterile.
4. **Semantic roles**: success (green), warning (amber), danger (red), info (blue) — each with
   a subtle background, a border and a text step meeting contrast.
5. **Map scale steps to roles** (tokens): background, surface, surface-raised, border,
   text-primary, text-muted, accent, accent-hover, on-accent… Components use roles, never raw steps.
Radix Colors' 12-step system documents a role per step (1–2 backgrounds, 3–5 component
backgrounds, 6–8 borders, 9–10 solid fills, 11–12 text) — a good template.

## Dark mode

Not an inversion. Use dark greys (e.g. L 15–20%) rather than pure black for large surfaces
(OLED-black is fine for media-heavy/cinematic designs); raise elevation by making surfaces
**lighter**, not by shadows; desaturate and lighten accents slightly to avoid vibrating on dark;
reduce pure-white text to off-white for long reading; recheck every contrast pair; provide
`color-scheme` and test images/illustrations on dark.

## Contrast

- **WCAG 2.x (the legal/compliance standard)**: 4.5:1 for normal text, 3:1 for large text
  (≥24 px or ≥18.66 px bold), 3:1 for UI component boundaries, focus indicators and meaningful
  graphics. AAA: 7:1 / 4.5:1.
- **APCA** (Advanced Perceptual Contrast Algorithm) models perception better (polarity,
  font size/weight) but is **not part of any W3C standard** as of December 2026 and was removed
  from WCAG 3 drafts; use it only as an extra readability check, never instead of WCAG 2 ratios.
- Tools: WebAIM contrast checker, browser DevTools contrast readouts, Stark/Contrast plugins in Figma.

## Colour-blind-safe design

~8% of men and ~0.5% of women of Northern European ancestry have colour-vision deficiency
(mostly red–green). Never encode meaning in hue alone: add icons, labels, patterns, position.
Use palettes that differ in lightness (e.g. blue/orange rather than red/green for good/bad);
simulate with Figma plugins or Chrome DevTools' vision-deficiency emulation. For charts, use
tested categorical palettes (e.g. Okabe–Ito).

## Cultural and regional notes (handle as tendencies, not rules)

- In the Gulf/Arab world, green is associated with Islam and prosperity and appears in national
  flags; gold/sand/deep teal and maroon palettes are common in premium and hospitality brands.
- White can signify purity/peace; black elegance or mourning depending on context.
- Red for danger and sale is widely understood in UI regardless of culture.
- Test with real users of the target audience; avoid stereotyped "Arabian" palettes for modern brands.

## Colour psychology — be careful

Claims like "blue builds trust" or "orange increases conversions" have weak, inconsistent
evidence; context, contrast and brand consistency matter more. Button colour tests usually
measure contrast/visibility, not hue magic.

## Tools

OKLCH pickers (oklch.com), Radix Colors, Tailwind's OKLCH palette (v4), Adobe Color, Coolors
(exploration), Huetone/Leonardo (accessible scale generation), Figma variables for modes.
