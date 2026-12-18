# Design critique procedure

## Steps (in order)

1. **Five-second test**: what is this, who is it for, what should I do? If unclear, that's the
   top issue.
2. **Hierarchy**: squint/blur — does the most important element win? Is there one primary action?
3. **Layout & alignment**: grid adherence, consistent spacing scale, grouping by proximity,
   alignment lines, breathing room.
4. **Typography**: number of sizes/weights, scale consistency, line length, leading,
   contrast with background, orphan/widow lines in headings, RTL handling.
5. **Colour & contrast**: roles used consistently, one accent, WCAG contrast, dark-mode parity,
   colour not used alone for meaning.
6. **Imagery & icons**: one style, consistent stroke/size, quality and relevance, cropping.
7. **Interaction**: states (hover, focus, active, disabled, loading, empty, error), target sizes,
   affordances (buttons look clickable), motion purpose and duration.
8. **Accessibility**: contrast, focus visibility, labels, text size, reduced motion.
9. **Content**: real copy, scannable headings, clear CTAs, no lorem ipsum.
10. **Consistency**: same component looks/behaves the same everywhere.

## Severity scale

- **Critical**: blocks the goal or excludes users (unreadable CTA, missing labels, broken flow).
- **Major**: significantly hurts comprehension or conversion (competing focal points).
- **Minor**: polish (1–2 px misalignments, slight spacing inconsistency).
- **Opportunity**: not wrong, could be better.

## Feedback format

`[Severity] Problem → Principle → Fix (with values)`
e.g. "[Major] The hero headline (40 px) and the photo caption (36 px) compete → hierarchy needs
scale contrast → set caption to 18 px muted, keep headline at 48–56 px."

## "Looks amateur" tells → fixes

| Tell | Fix |
|---|---|
| Too many font sizes/weights | Cut to a scale of 4–6 sizes and 2–3 weights |
| Random spacing | Adopt an 8-pt scale; inner < outer spacing |
| Everything centred | Start-align body and lists; centre only short headings |
| Low-contrast grey text on colour | Raise contrast to ≥4.5:1; use tinted neutrals |
| Borders everywhere | Use spacing and subtle background shifts instead |
| Mixed icon styles | One set, one stroke weight, one size grid |
| Generic stock photos | Real photos of the business, or consistent illustration |
| Pure black on pure white everywhere, harsh | Near-black text (#111–#222) and off-white or tinted surfaces |
| Drop shadows that are dark and hard | Soft, low-opacity, layered shadows; or none |
| Weak buttons (tiny, low contrast, vague label) | 44–48 px tall, accent fill, verb + object label |
| Long lines of text across the screen | Max 65–75ch |
| Inconsistent corner radii | One radius scale; nested radius = outer radius − padding |
| Text over busy images | Scrim/gradient overlay or place text beside the image |
| Unbalanced logo/heading lock-ups | Align optical centres and baselines |
| Gradients/glass/glow on everything | One effect, used where it carries meaning |
