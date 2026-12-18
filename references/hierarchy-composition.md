# Hierarchy and composition

## Levers of visual hierarchy (strongest first, roughly)

1. **Size** — the biggest element is read first.
2. **Contrast** (value/lightness difference against the background) — stronger than hue.
3. **Colour** (saturation/accent) — a single saturated element in a neutral layout draws the eye.
4. **Weight** — bold vs regular.
5. **Position** — top and start (left in LTR, right in RTL) are seen first; isolated elements
   stand out.
6. **Space** — whitespace around an element increases its importance.
7. **Motion** — anything moving outranks everything static (use sparingly).

Use as few levers as possible: if size already separates heading from body, don't also change
colour, weight and case. De-emphasising secondary content (muted colour, smaller size) often
works better than shouting the primary (Refactoring UI: "emphasise by de-emphasising").

**Tests**: squint test or blur the screenshot (Gaussian ~8–10 px) — the primary element and the
action should still be identifiable. Greyscale test — hierarchy must survive without colour.

## Gestalt principles applied to UI

| Principle | Meaning | UI use |
|---|---|---|
| Proximity | Close things are seen as a group | Label closer to its field than to the previous field; card padding > gap between items inside |
| Similarity | Things that look alike seem related | Same style for same function (all links look the same) |
| Common region | Things inside a boundary are grouped | Cards, panels, background tints |
| Continuity | Eye follows lines and curves | Aligned edges, carousels hinting continuation |
| Closure | Mind completes incomplete shapes | Icons, logos with negative space |
| Figure/ground | Separate object from background | Modals with scrim, elevated cards |
| Common fate | Things moving together are grouped | Animate related elements together |
| Focal point | Distinct element captures attention | The CTA |

## Reading patterns — evidence vs myth

- NN/g eye-tracking: users scan rather than read; common patterns are **F-pattern** (on
  text-heavy pages without good formatting), **layer-cake** (scanning headings), **spotted**
  (looking for specific words/links), and **commitment** (reading fully when motivated).
- NN/g's point: the F-pattern is a symptom of poor formatting, not a layout to aim for. Design
  so scanning works: front-load headings and first words, use meaningful subheads, bullets,
  bold key terms sparingly.
- "Z-pattern" for sparse pages is a reasonable heuristic, weakly evidenced.
- In RTL languages (Arabic), patterns mirror — scanning starts top-right.

## Balance, alignment, rhythm, scale

- **Alignment**: every element should align to something (grid column, another element's
  edge, a baseline). Fewer alignment lines = calmer layout. Optical alignment beats
  mathematical where shapes differ (round icons, punctuation, "A" vs "H").
- **Balance**: symmetrical (formal, stable) or asymmetrical (dynamic) — visual weight from size,
  darkness, colour and isolation.
- **Rhythm**: repeated spacing and element sizes; break the rhythm deliberately to signal a
  section change.
- **Scale contrast**: large differences (e.g. 4× heading vs body) look intentional; small
  differences (18 vs 20 px) look like mistakes.
- **Density**: dense UIs (dashboards, pro tools) need stricter alignment and fewer decorations;
  sparse marketing pages need strong focal points.
- **Golden ratio**: no good evidence that people prefer it specifically; use type/spacing scales
  for harmony instead of claiming φ.
