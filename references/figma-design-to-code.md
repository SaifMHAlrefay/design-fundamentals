# Figma and design-to-code (state as of late 2026 — Figma ships monthly; check release notes)

## Core Figma features to use properly

- **Auto layout**: frames that behave like flexbox (direction, gap, padding, alignment, hug/fill/
  fixed sizing, wrap, min/max widths). Build every component and screen with it so designs map
  1:1 to CSS flex/grid.
- **Components and variants**: one component set per element with variant properties (size,
  type, state) plus **component properties** (boolean show/hide, text, instance swap) to avoid
  variant explosion. Use slots/instance swap for content.
- **Variables**: colour, number, string and boolean variables in **collections** with **modes**
  (light/dark, brands, density, languages). Bind fills, spacing, radius and type to variables;
  semantic variables alias primitive ones. Export to code as design tokens (DTCG JSON) through
  plugins or the REST API.
- **Styles** for text and effects (text styles can use variables).
- **Libraries**: publish components/variables to a team library; version and document.
- **Dev Mode**: inspect, measurements, generated code snippets, variables shown by name,
  "ready for dev" statuses, annotations.
- **Code Connect**: maps Figma components to real codebase components so Dev Mode (and AI tools)
  show your actual component usage instead of generic CSS.
- **Figma MCP server**: lets AI coding agents read design context (layout, variables, components,
  Code Connect mappings, screenshots) and, increasingly, write to Figma files.
- **AI and newer products** (Config 2025 onward): **Figma Make** (prompt-to-prototype/app),
  **Figma Sites** (publish responsive sites from Figma), **Figma Draw** (vector illustration),
  **Figma Buzz** (marketing asset templates), and Figma's AI media-workflow tools (Weave).
  Treat their output as drafts that still need design-system alignment and accessibility review.

## Handoff checklist (designer → developer, or Figma → your own code)

1. Every screen built with auto layout and variables (no detached magic numbers).
2. Component states defined: default, hover, focus, active, disabled, loading, error, empty.
3. Responsive behaviour shown (mobile/tablet/desktop frames or constraints notes); RTL version
   for Arabic.
4. Content limits: long text, missing image, 0/1/many items.
5. Motion specs: trigger, duration, easing token, reduced-motion alternative.
6. Accessibility annotations: headings order, landmarks, labels, focus order, alt text.
7. Assets exported as SVG (icons) and modern formats (AVIF/WebP for photos at 1×/2×).
8. Tokens exported and in sync with code (names identical).

## Translating designs into code accurately

- Map auto layout → `display: flex` (gap, padding, align-items/justify-content); nested frames →
  nested flex/grid containers; "fill container" → `flex: 1` / `width: 100%`; "hug" → `width: auto`.
- Use the token variables in CSS (custom properties) — never copy hex values from Dev Mode
  when a variable exists.
- Typography: line-height as unitless numbers; letter-spacing in `em`; check font-weight mapping.
- Check pixel-perfect only where it matters (logo, hero); otherwise prioritise responsive and
  accessible behaviour over static fidelity.
- Compare with a screenshot overlay (e.g. a browser extension or Playwright visual diff) at the
  same viewport.

## AI-assisted design: real limits

Good at: variations, first drafts, layout ideas, copy drafts, converting a clear design into code
scaffolding. Weak at: consistent systems across many screens, real content and edge cases,
accessibility details, brand nuance, RTL. Always run the critique procedure and accessibility
checks on AI output.
