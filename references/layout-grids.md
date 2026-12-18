# Layout and grids

## Spacing system

- **4/8-point system**: all spacing and component sizes are multiples of 4 (fine) or 8 (coarse).
  A practical scale: `4, 8, 12, 16, 24, 32, 48, 64, 96, 128` px. Each step should be visibly
  different from its neighbour — skip values rather than using 20 next to 24.
- Inner spacing ≤ outer spacing: padding inside a card < gap between cards < gap between
  sections (proximity principle).
- Section spacing on marketing pages is generous: 64–160 px vertically on desktop, roughly half
  on mobile.

## Grids

- **Column grid**: 12 columns on desktop (divisible by 2, 3, 4, 6), 8 on tablet, 4 on mobile;
  gutters 16–32 px; outer margins 16–24 px mobile, 32–80 px desktop.
- **Container widths**: content max width ~1200–1440 px for layouts; reading text max ~65–75ch
  (~640–720 px at 16–18 px body).
- **Baseline grid**: vertical rhythm on a 4 px (or 8 px) baseline; line-heights as multiples of 4
  (e.g. 16/24, 20/28, 32/40).
- **Modular grid**: columns + rows forming modules — editorial layouts, galleries, bento grids.
- **Swiss/editorial thinking** (Müller-Brockmann, *Grid Systems in Graphic Design*): the grid
  creates order and lets you break it intentionally; asymmetry within a strict grid looks
  designed rather than random.

## Breakpoints and responsive layout

- Design for content, not devices; common breakpoints around 640, 768, 1024, 1280, 1536 px.
- Mobile-first CSS: base styles for small screens, `min-width` queries to add layout.
- **Container queries** for components that live in different widths (cards in sidebars vs main).
- **Fluid values** with `clamp()`: `font-size: clamp(1rem, 0.9rem + 0.5vw, 1.25rem)`;
  spacing tokens can be fluid too (Utopia.fyi generates fluid type and space scales).
- **Intrinsic layout** (Jen Simmons): let content size itself — `grid-template-columns:
  repeat(auto-fit, minmax(16rem, 1fr))` gives responsive card grids without breakpoints.

## CSS mapping

```css
.page   { display: grid; grid-template-columns: [full-start] minmax(1rem, 1fr)
          [content-start] min(72rem, 100% - 2rem) [content-end] minmax(1rem, 1fr) [full-end]; }
.page > * { grid-column: content; }
.full-bleed { grid-column: full; }
.cards  { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); }
.stack > * + * { margin-block-start: var(--space, 1rem); }   /* "stack"/owl spacing */
```
Use logical properties (`margin-inline-start`, `padding-block`) so layouts mirror for RTL.
Flexbox for one-dimensional rows/columns of items; Grid for two-dimensional layout; `gap`
everywhere instead of margins between siblings.

## Common layout mistakes

Everything centred; inconsistent gaps; text running full-width on large screens; cramped
padding inside buttons/cards (buttons need horizontal padding ≈ 1.5–2× vertical); elements
that almost-but-don't align; nested cards in cards with borders on each; no breathing room
around the primary CTA.
