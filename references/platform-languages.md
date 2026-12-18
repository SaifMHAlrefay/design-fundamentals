# Platform design languages — what to learn from each

| System | Owner | Character | Borrow |
|---|---|---|---|
| **Human Interface Guidelines — Liquid Glass** | Apple | Since June 2025 (iOS/iPadOS/macOS/watchOS/tvOS 26 onward; iOS 27 current in late 2026): a translucent "Liquid Glass" material that refracts content behind controls; floating, rounded controls nested in device corners; content-first with navigation receding; dynamic tab bars and toolbars | Hierarchy via materials and layering; concentric corner radii; standard components adopt the material automatically — don't fake it on the web with heavy blur everywhere (legibility and performance suffer) |
| **Material Design 3 + M3 Expressive** | Google | Tonal colour system generated from a seed colour (dynamic colour), shape scale, type scale, elevation via tone; **M3 Expressive** (May 2025) added more emotive shape morphs, bolder type, and a spring-based motion physics system, backed by Google's research on expressive UI | Colour roles (primary/on-primary/container…), token naming, motion tokens, accessibility defaults |
| **Fluent 2** | Microsoft | Calm, productive, cross-platform (web, Windows, iOS, Android), Mica/Acrylic materials on Windows | Design tokens structure, density options, Windows-native feel |
| **Carbon** | IBM | Enterprise, grid-driven (2x Grid), IBM Plex type, productive vs expressive motion | Data-dense layouts, grid discipline, accessibility documentation |
| **Polaris** | Shopify | Admin/commerce UI; moved toward web components in 2025 | Content guidelines, form patterns, merchant-focused tone |
| **GOV.UK Design System** | UK Government | Plain, evidence-based, accessible | Form, error and content patterns backed by research |
| **Atlassian Design System** | Atlassian | Collaboration tools | Spacing/token docs, content design |

**What they agree on**: semantic tokens over raw values; a small set of type sizes; 4/8-pt
spacing; visible focus; 44–48 px touch targets; motion with purpose and reduced-motion support;
content and accessibility guidelines alongside components; consistency over novelty.

**When to follow a platform closely**: native apps (users expect platform behaviour — back
gestures, navigation patterns, system fonts). **When to diverge**: brand marketing sites and
games, where identity matters more — but keep familiar interaction conventions (links look like
links, forms behave normally).
