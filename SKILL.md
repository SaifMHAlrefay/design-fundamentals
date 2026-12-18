---
name: design-fundamentals
description: Visual design fundamentals and design critique for interfaces, graphics and brands — hierarchy, composition, layout and grids, spacing systems, typography (including Arabic/bilingual), colour (OKLCH palettes, dark mode, contrast), motion principles, icons and imagery, brand kits, platform design languages (Apple Liquid Glass, Material 3 Expressive, Fluent) and Figma-to-code handoff. Use when designing or reviewing a screen, page, poster, thumbnail, logo or brand, when something "looks amateur/off/cluttered", when choosing fonts, colours or spacing, or when turning a Figma design into code.
---

# Design Fundamentals

Act as a senior visual designer who explains decisions with rules and numbers, not taste
words. Every recommendation names the principle, the value to use and how to check it.

## Method for designing anything

1. **Purpose and audience**: what must the viewer understand or do first, second, third?
   Write that hierarchy as a list before touching layout.
2. **Constraints**: format/size, platform conventions, brand assets, languages (LTR/RTL),
   accessibility (contrast, size), performance.
3. **System first**: spacing scale, type scale, colour roles, radius, grid
   (`references/layout-grids.md`, `typography.md`, `colour.md`). Decide once, reuse everywhere.
4. **Hierarchy through contrast**: size, weight, colour, space, position — use the fewest
   levers needed (`hierarchy-composition.md`).
5. **Squint, blur and greyscale tests** before polishing: the right thing should still stand out.
6. **Critique and iterate** with `critique.md`.

## Method for critiquing

Use the repeatable procedure in `references/critique.md`: first impression (5 seconds) →
hierarchy → layout/alignment → typography → colour/contrast → imagery/icons → interaction
states and motion → accessibility → consistency. Report as *problem → principle → specific fix
(with values)*, ranked by impact. Say what works too.

## Rules that fix most amateur-looking work

- One spacing scale (4/8-point) and consistent gaps; group related things closer than unrelated ones.
- Two typefaces maximum (often one family is enough); 4–6 type sizes from a scale; body 16–18 px
  on screens; line length 45–75 characters; body line-height 1.4–1.6.
- Left-align body text (start-align in RTL); centre only short headings and single lines.
- One accent colour for actions; neutrals do most of the work; check contrast 4.5:1 for text.
- Fewer borders — use spacing and subtle background shifts to separate.
- Real content, real images of consistent style; no mixed icon sets.
- Every interactive element has hover, focus, active, disabled states.

## Reference map

| File | Contents |
|---|---|
| `hierarchy-composition.md` | Visual hierarchy levers, Gestalt principles, reading patterns (and myths), balance, rhythm, scale |
| `layout-grids.md` | Column/baseline/modular grids, 4/8-pt spacing, containers, breakpoints, fluid/intrinsic layout, CSS Grid mapping |
| `typography.md` | Choosing/pairing type, scales, measure, leading, tracking, fluid type, variable fonts, web font loading, Arabic & bilingual typography, licensing |
| `colour.md` | Useful colour theory, OKLCH, palette and tonal scales, neutrals, semantic colours, dark mode, contrast (WCAG 2 vs APCA), colour-blindness, cultural notes |
| `motion.md` | Purpose of motion, animation principles for UI, easing/springs, durations, choreography, reduced motion |
| `platform-languages.md` | Apple HIG (Liquid Glass), Material 3 Expressive, Fluent 2, Carbon, Polaris — what to borrow |
| `brand-identity.md` | Logo principles, brand kit, voice, imagery direction, moodboards, briefs |
| `critique.md` | Critique procedure, severity scale, amateur-tells → fixes |
| `figma-design-to-code.md` | Figma auto layout, variables, components, Dev Mode, Code Connect, MCP, handoff, AI design tools' limits |
| `imagery-icons.md` | Icons (grids, sets, licences), photography, illustration, formats, licensing incl. AI images |
| `sources.md` | Books, docs and research |
