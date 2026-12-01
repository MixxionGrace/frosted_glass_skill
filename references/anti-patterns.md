# Anti-Patterns & Verification Checklist

## Replacing Generic AI/GPT Frontend Patterns

| GPT Template Anti-Pattern | Why It Feels Synthetic | Sky Glass Replacement |
| --- | --- | --- |
| Multi-color module themes (green finance, purple study, orange diet) | Looks like a generic SaaS feature grid | Single sky-azure accent (`#0088ff` / `#0066dd`) across all modules |
| `4px` colored top bar (`::before`) on every card | Overused dashboard template trope | Subtle top-left radial caustic tint (`rgba(0,136,255,.11)`) inside `145deg` glass |
| Dark gradient KPI / lab box inside a light page | Breaks light visual harmony, looks like an AI analytics mockup | Light frosted sky board (`rgba(234,244,255,.64)` → `rgba(255,255,255,.36)`) with deep navy ink |
| Flat `rgba(255,255,255,.6)` + `1px solid #d1d5db` border | Reads as muddy gray plastic rather than optical glass | `145deg` diagonal white gradient + `inset 0 0 0 1px` white rim + `inset 1px 1px 0` glint + `0 0 0 .5px` navy hairline |
| Neutral gray/black `box-shadow` | Looks dirty on blue/light backgrounds | Deep-navy tinted shadow (`rgba(0, 42, 102, .24)`) with negative spread (`-18px`) |
| Thick `border-left: 3.5px solid` callouts | Generic blog/Tailwind alert box feel | Soft frosted sky inset (`border-radius: 14px`) with `0.5px` rim |
| Every chapter wrapped in its own shadowed card | Heavy visual clutter during long reading | One continuous translucent glass reading sheet with `var(--line-2)` dividers |
| Oversized home illustrations + category pill tag + circle arrow | Marketing landing-page noise inside a personal tool | Quiet `44px` squircle (`26.4%`) frosted keycap icon + subtle corner `↗` |
| Negative `-0.045em` tracking on CJK headings | Crushes Chinese/Japanese glyphs together | Gentle `-0.015em` to `-0.022em` display tracking, `0` on body |
| Custom SVG chevron layered on `<select>` | Frequently renders double arrows in WebView/Chromium | Native `<select>` inside a `display: grid` label container |

## Pre-Delivery QA Checklist

- [ ] **Zero off-palette remnants**: Grep stylesheets, inline SVGs, favicons, build scripts, and iOS `AccentColor` to ensure no old accent hex codes remain.
- [ ] **Real translucency check**: Confirm ambient sky-blue light blobs are visible *through* cards and sticky headers at both desktop (`1200×800`) and mobile (`390×844`) widths.
- [ ] **Contrast check**: Verify body text (`#0a1426` / `#4b576b`) and links (`#0066dd`) stay crisp and legible over every glass surface.
- [ ] **Overflow check**: Confirm `document.documentElement.scrollWidth <= window.innerWidth` on every page at `1200px` and `390px`.
- [ ] **Form controls check**: Confirm `<select>` dropdowns show a single aligned arrow and `<input>` focus rings use soft sky blue (`0 0 0 1.5px #0088ff, 0 0 0 4px rgba(0,136,255,.16)`).
- [ ] **Motion & safe-area check**: Verify `@media (prefers-reduced-motion: reduce)` is honored and `env(safe-area-inset-top/bottom)` is applied for iOS WebView.
