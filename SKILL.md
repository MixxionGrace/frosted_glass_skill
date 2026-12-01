---
name: sky-glass-ui
description: >-
  Design and refactor web or iOS WKWebView frontends using a light, airy sky-blue
  optical frosted glass visual system inspired by Apple native apps and Madamada.
  Eliminates generic AI/GPT template styling (rainbow module cards, heavy top-edge
  stripes, dark dashboard boxes on light pages, flat opaque borders). Use when the
  user asks to redesign or polish frontend UI, remove "GPT-ish" visual feel, apply
  sky-blue light glassmorphism, or build translucent frosted glass interfaces.
---

# Sky Glass UI Design System

Craft quiet, luminous, optical frosted-glass frontends in a unified light sky-blue visual system. Prioritize physical light behavior, typographic restraint, and native Apple/iOS tactility over decorative SaaS clichés.

## 1. Core Design Philosophy

### Eliminate "GPT Frontend" Clichés First
Before writing CSS, strip these telltale AI-template patterns:
- **No colored top accent stripes** (`border-top: 4px solid ...` or `::before` strips on cards).
- **No dark telemetry/hero boxes** embedded inside a light page (convert KPI panels, lab boards, and account summaries into light frosted sky-tinted glass).
- **No rainbow color-coding per module** (avoid green/purple/orange cards for different tabs; unify everything under one calm sky-azure palette and separate hierarchy via typography, spacing, and glass density).
- **No thick `border-left` callout bars** (`border-left: 3.5px solid ...`); use soft frosted sky-tinted inset wells with hairline edges instead.
- **No card-wrapping every section** in long-form reading pages; use a single continuous translucent reading sheet with clean hairline dividers.
- **No bloated marketing chrome** on utility homepages (remove redundant category pill tags, circular arrow buttons, and oversized decorative vector banners).

### Four Pillars of Optical Frosted Glass
1. **Refractable Luminous Sky Canvas**: `backdrop-filter: blur()` looks flat over plain `#fff` or `#f7f7f5`. Paint the fixed viewport canvas with soft, overlapping sky-blue radial light blobs (`#bfe0ff`, `#78c2ff`, `rgba(0, 136, 255, .22)`) over a pale daylight sky gradient (`#eef5ff` → `#f6faff`) so every glass surface visibly refracts light as content scrolls beneath it.
2. **145° Diagonal Glass + Three-Layer Specular Edge**: Never pair flat white opacity with a solid 1px gray border. Use a `145deg` diagonal white gradient (`rgba(255,255,255,.64)` → `.38`), high-saturation blur (`blur(22px) saturate(180%)`), and a three-layer optical rim:
   - `1px` white inner perimeter highlight (`inset 0 0 0 1px rgba(255,255,255,.72)`)
   - `1px 1px` top-left specular bevel glint (`inset 1px 1px 0 rgba(255,255,255,.94)`)
   - `0.5px` ultra-fine dark-navy outer hairline (`0 0 0 .5px rgba(10,20,38,.08)`)
   - Wide deep-navy diffused shadow (`0 18px 40px -18px rgba(0, 42, 102, .24)` — never gray or pure black).
3. **Unified Sky-Azure Palette**: Anchor brand actions in `#0088ff`, readable accent ink in `#0066dd`, soft sky wash in `#eaf4ff`, ambient glow in `#bfe0ff`, and cool midnight-navy text ink `#0a1426` / `#4b576b` / `#7d899d`.
4. **Native Tactility & CJK Typography**:
   - Use **26.4% squircle frosted keycaps** for app/module icons (glass at rest, solid `#0088ff` on hover).
   - Use **`999px` full-pill geometry** for navigation tabs, segmented controls, and primary/secondary actions, with snappy spring feedback (`scale(.97)` on active).
   - Respect CJK typography: keep heading tracking gentle (`-0.015em` to `-0.022em`, never `-0.045em`), body line-height `1.7–1.82`, and `font-variant-numeric: tabular-nums` for prices, metrics, and counters.
   - Keep `<select>` native (do not stack custom SVG background chevrons over native dropdown arrows, which causes double arrows in WebView/Chromium).

## 2. Implementation Workflow

Copy and follow this sequence when building or refactoring a frontend:

```
UI Refactor Progress:
- [ ] Step 1: Audit existing pages, selectors, and test contracts
- [ ] Step 2: Establish unified sky-blue optical glass tokens
- [ ] Step 3: Refactor navigation, layout rhythm, and interactive surfaces
- [ ] Step 4: Sync HTML theme-color, icons, and native wrapper (e.g. iOS WKWebView)
- [ ] Step 5: Verify desktop (1200px) and mobile (390px) rendering in browser
```

1. **Audit first**: Preserve all existing DOM IDs, semantic classes, `data-*` attributes, `aria-*` states, and test selectors so behavior and automated tests stay intact.
2. **Apply tokens & surfaces**: Read [references/tokens-and-recipes.md](references/tokens-and-recipes.md) for the exact CSS variables, ambient canvas, glass surfaces, squircle keycaps, pill controls, and light telemetry board patterns.
3. **Eliminate anti-patterns**: Cross-check every component against [references/anti-patterns.md](references/anti-patterns.md) to ensure no legacy borders, harsh dark boxes, or mixed module colors remain.
4. **Sync platform chrome**: Update `<meta name="theme-color" content="#eef5ff">`, add `viewport-fit=cover` with `env(safe-area-inset-*)` padding, replace any off-palette favicons/SVGs with `#0088ff`, and sync native wrappers (e.g., iOS `WKWebView` background `#eef5ff` + `AccentColor` `#0088ff`).
5. **Visual & functional QA**: Inspect desktop (`1200×800`) and mobile (`390×844`) viewports in a live browser:
   - Zero console errors and zero horizontal overflow (`scrollWidth <= clientWidth`).
   - Confirm glass transparency visibly refracts the sky-blue ambient glow without sacrificing text contrast.
   - Confirm `<select>` arrows render cleanly on one line with no duplicate chevrons.
   - Confirm `prefers-reduced-motion` disables hover transforms and smooth scroll.

## 3. Reference Files

- Exact CSS tokens, glass formulas, component snippets, and iOS sync details: [references/tokens-and-recipes.md](references/tokens-and-recipes.md)
- Before/after GPT-cliché removal guide and QA checklist: [references/anti-patterns.md](references/anti-patterns.md)
