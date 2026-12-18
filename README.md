# Design Fundamentals

**Visual design fundamentals and critique: hierarchy, grids and spacing, typography (including Arabic), OKLCH colour, motion, icons and imagery, brand kits, platform design languages and Figma-to-code.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Design). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

## What's inside

```
design-fundamentals/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/brand-identity.md` | Brand and identity basics |
| `references/colour.md` | Colour |
| `references/critique.md` | Design critique procedure |
| `references/figma-design-to-code.md` | Figma and design-to-code (state as of late 2026 — Figma ships monthly; check release notes) |
| `references/hierarchy-composition.md` | Hierarchy and composition |
| `references/imagery-icons.md` | Imagery, icons and illustration |
| `references/layout-grids.md` | Layout and grids |
| `references/motion.md` | Motion principles for interfaces |
| `references/platform-languages.md` | Platform design languages — what to learn from each |
| `references/sources.md` | Sources |
| `references/typography.md` | Typography |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/design-fundamentals ~/.claude/skills/design-fundamentals
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/design-fundamentals .claude/skills/design-fundamentals
```

**Claude.ai / Claude desktop app**: download [`dist/design-fundamentals.skill`](dist/design-fundamentals.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Critique this screen — why does it look amateur?

> Build me a type scale and spacing system for a dashboard.

> Make an accessible colour palette in OKLCH with a dark mode.

> Pair an Arabic font with Inter for a bilingual brand.

> Turn this Figma frame into clean HTML/CSS.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
