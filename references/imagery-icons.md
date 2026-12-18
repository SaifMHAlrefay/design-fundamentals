# Imagery, icons and illustration

## Icons

- Use **one icon set** per product. Reputable open sets and licences: **Lucide** (ISC),
  **Phosphor** (MIT, 6 weights), **Material Symbols** (Apache 2.0, variable axes),
  **Tabler Icons** (MIT), **Heroicons** (MIT), **Remix Icon** (Apache 2.0). Check the licence
  file in the repo for the current terms.
- Grid: 24 × 24 px with ~2 px padding (20 px live area); consistent stroke (1.5–2 px at 24 px);
  consistent corner style; optical sizing (circles slightly larger than squares).
- Sizes: 16, 20, 24, 32 px; align icons to text cap-height/line-height; icon + label beats icon
  alone (icon-only buttons need an accessible name).
- Mirror directional icons (arrows, back) in RTL; don't mirror icons of real objects or
  non-directional symbols (checkmark, play button).

## Photography

- Real photos of the actual business, people and products outperform generic stock in trust.
- Consistent treatment: same lighting direction/temperature, colour grade, framing and
  background style across the site.
- Cropping: rule of thirds or centred for products; leave negative space where text will sit.
- People looking toward the content/CTA can guide attention (weakly evidenced, but harmless).
- Retouch lightly; avoid misleading edits of products (also a consumer-law issue).

## Illustration

One style (line weight, palette, perspective, level of detail) across the product; use for
concepts that photos can't show (empty states, onboarding, abstract ideas); keep file sizes small
(SVG, or Lottie/Rive for animated illustration with reduced-motion fallbacks).

## Formats

| Content | Format |
|---|---|
| Photos | AVIF (best compression), WebP fallback, JPEG last resort; serve responsive sizes with `srcset`/`sizes` |
| Icons, logos, simple illustration | SVG (optimise with SVGO; remove metadata) |
| Screenshots / UI with text | PNG or lossless WebP/AVIF |
| Animation | Video (MP4/WebM) instead of GIF; Lottie/Rive for vector animation |
Always set `width`/`height` (or `aspect-ratio`) to avoid layout shift; lazy-load below-the-fold
images; never lazy-load the hero image.

## Licensing

- **Stock**: Unsplash and Pexels have permissive licences (no attribution required, but no
  selling unaltered copies or implying endorsement); paid stock (Adobe Stock, Shutterstock,
  Getty) has standard vs extended licences — check usage (merchandise, templates, unlimited print).
  Model/property releases matter for commercial use of people and private property.
- **Fonts and icons**: see licences above and in `typography.md`.
- **AI-generated images**: check the tool's commercial-use terms; purely AI-generated images may
  not be protected by copyright in some jurisdictions (US Copyright Office 2025 guidance), so a
  competitor may reuse them; avoid generating real people, logos, trademarked products or
  recognisable copyrighted characters; disclose where platforms require it.
- Keep a licence log per project (asset, source, licence, date, proof of purchase) and hand it to
  the client.
