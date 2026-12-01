# Sky Glass UI — Tokens & Component Recipes

## 1. Core `:root` Tokens

```css
:root {
  color-scheme: light;
  /* Sky-Azure Brand & Ink */
  --blue: #0088ff;
  --blue-ink: #0066dd;
  --blue-deep: #0057c2;
  --blue-wash: #eaf4ff;
  --blue-glow: #bfe0ff;
  --ink: #0a1426;
  --ink-2: #4b576b;
  --ink-3: #7d899d;
  --line: rgba(10, 20, 38, .09);
  --line-2: rgba(10, 20, 38, .055);
  --shadow: 0, 42, 102;

  /* Optical Frosted Glass */
  --glass-bg: linear-gradient(145deg, rgba(255, 255, 255, .64), rgba(255, 255, 255, .38));
  --glass-bg-hover: linear-gradient(145deg, rgba(255, 255, 255, .78), rgba(255, 255, 255, .52));
  --glass-bg-soft: linear-gradient(145deg, rgba(255, 255, 255, .52), rgba(244, 249, 255, .32));
  --glass-bar: rgba(246, 250, 255, .62);
  --glass-blur: blur(22px) saturate(180%);
  --glass-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, .72),
    inset 1px 1px 0 rgba(255, 255, 255, .94),
    0 0 0 .5px rgba(10, 20, 38, .08),
    0 18px 40px -18px rgba(var(--shadow), .24);
  --glass-shadow-hover:
    inset 0 0 0 1px rgba(255, 255, 255, .86),
    inset 1px 1px 0 rgba(255, 255, 255, 1),
    0 0 0 .5px rgba(0, 136, 255, .22),
    0 22px 44px -16px rgba(var(--shadow), .3);

  --snappy: cubic-bezier(.22, 1, .36, 1);
  --sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Noto Sans CJK SC", "Microsoft YaHei", sans-serif;
  --display: -apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Hiragino Sans GB", "Noto Sans CJK SC", sans-serif;
}
```

## 2. Luminous Sky Ambient Canvas

Gives frosted glass real color and light gradients to refract as users scroll:

```css
body {
  margin: 0;
  min-height: 100vh;
  color: var(--ink);
  font: 15px/1.7 var(--sans);
  -webkit-font-smoothing: antialiased;
  font-variant-numeric: tabular-nums;
  background-color: #eef5ff;
  background-image:
    radial-gradient(54% 48% at 14% 8%, rgba(120, 194, 255, .42), rgba(120, 194, 255, 0) 70%),
    radial-gradient(46% 52% at 86% 18%, rgba(0, 136, 255, .22), rgba(0, 136, 255, 0) 72%),
    radial-gradient(42% 44% at 62% 76%, rgba(191, 224, 255, .52), rgba(191, 224, 255, 0) 72%),
    radial-gradient(38% 36% at 12% 84%, rgba(159, 208, 255, .32), rgba(159, 208, 255, 0) 70%),
    linear-gradient(168deg, #edf5ff 0%, #f6faff 48%, #e8f3ff 100%);
  background-attachment: fixed;
}
```

## 3. Sticky Frosted Masthead

```css
.masthead {
  position: sticky;
  top: 0;
  z-index: 30;
  padding-top: env(safe-area-inset-top);
  background: var(--glass-bar);
  backdrop-filter: saturate(180%) blur(22px);
  -webkit-backdrop-filter: saturate(180%) blur(22px);
  box-shadow: inset 0 -1px 0 rgba(255, 255, 255, .65), 0 1px 0 var(--line-2);
}

.masthead nav a[aria-current] {
  color: var(--blue-ink);
  font-weight: 620;
  border-radius: 999px;
  background: linear-gradient(145deg, rgba(255, 255, 255, .88), rgba(255, 255, 255, .66));
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, .88),
    0 0 0 .5px rgba(10, 20, 38, .07),
    0 4px 12px -4px rgba(var(--shadow), .2);
}
```

## 4. Optical Glass Card with Top-Left Caustic Tint

```css
.glass-card {
  position: relative;
  overflow: hidden;
  border-radius: 24px;
  background: var(--glass-bg);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  box-shadow: var(--glass-shadow);
  transition: transform .22s var(--snappy), background .2s ease, box-shadow .22s ease;
}

.glass-card::before {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(72% 88% at 0 0, rgba(0, 136, 255, .11), rgba(0, 136, 255, .02) 52%, transparent 78%);
}

.glass-card > * { position: relative; z-index: 1; }

.glass-card:hover {
  transform: translateY(-3px);
  background: var(--glass-bg-hover);
  box-shadow: var(--glass-shadow-hover);
}
```

## 5. Squircle Frosted Keycap Icon (`26.4%`)

```css
.keycap-icon {
  display: inline-grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 26.4%;
  background: linear-gradient(145deg, rgba(255, 255, 255, .84), rgba(234, 244, 255, .56));
  color: var(--blue-ink);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, .82),
    inset 1px 1px 0 rgba(255, 255, 255, .98),
    0 0 0 .5px rgba(0, 136, 255, .14),
    0 10px 22px -10px rgba(var(--shadow), .32);
  transition: background .18s ease, color .18s ease, box-shadow .18s ease;
}

.glass-card:hover .keycap-icon {
  background: linear-gradient(145deg, #249aff, var(--blue));
  color: #ffffff;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, .45),
    0 12px 24px -8px rgba(0, 102, 221, .45);
}
```

## 6. Frosted Pill Segmented Control & Buttons

```css
.segmented {
  display: inline-flex;
  gap: 3px;
  padding: 3.5px;
  border-radius: 999px;
  background: rgba(255, 255, 255, .38);
  backdrop-filter: blur(16px) saturate(160%);
  -webkit-backdrop-filter: blur(16px) saturate(160%);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, .68),
    0 0 0 .5px rgba(10, 20, 38, .08);
}

.segmented button[aria-pressed="true"],
.segmented a[aria-current="page"] {
  border-radius: 999px;
  background: rgba(255, 255, 255, .92);
  color: var(--blue-ink);
  box-shadow:
    0 0 0 .5px rgba(10, 20, 38, .07),
    0 4px 12px -4px rgba(var(--shadow), .22);
}

.btn-primary {
  border: 0;
  border-radius: 999px;
  padding: 8px 18px;
  background: var(--blue);
  color: #ffffff;
  font-weight: 600;
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, .32),
    0 10px 22px -10px rgba(0, 102, 221, .52);
}
.btn-primary:hover { background: var(--blue-ink); }
.btn-primary:active { transform: scale(.97); }
```

## 7. Light Sky Telemetry / Interactive Board (No Dark Box)

```css
.light-board {
  padding: 24px 26px;
  color: var(--ink);
  background:
    radial-gradient(66% 90% at 0 0, rgba(0, 136, 255, .14), rgba(0, 136, 255, .03) 54%, transparent 80%),
    linear-gradient(145deg, rgba(234, 244, 255, .64), rgba(255, 255, 255, .36));
  border-bottom: 1px solid var(--line-2);
}
```

## 8. Continuous Translucent Reading Sheet

For documentation, handbooks, or multi-chapter content, wrap the entire `<main>` in one frosted glass sheet (`border-radius: 24px; padding: 34px 38px;`) and separate chapters with `border-bottom: 1px solid var(--line-2)` instead of putting each chapter in its own shadow card.

## 9. iOS `WKWebView` & App Chrome Sync

- HTML `<head>`:
  - `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">`
  - `<meta name="theme-color" content="#eef5ff">`
- `WKWebView` setup (eliminates white flash during pull/overscroll):
  ```swift
  let canvas = UIColor(red: 238/255, green: 245/255, blue: 255/255, alpha: 1)
  view.isOpaque = false
  view.backgroundColor = canvas
  view.scrollView.backgroundColor = canvas
  ```
- `Assets.xcassets/AccentColor.colorset/Contents.json`:
  - `srgb` components: `"red": "0.000", "green": "0.533", "blue": "1.000", "alpha": "1.000"` (`#0088ff`).
