# Ovally — Ovasys Design System

Brand-invariant foundations for every Ovasys internal project.
One core. Three themes. Extend with a project layer.

---

## Load order

Add to your HTML `<head>`:

```html
<!-- Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Glegoo:wght@400;700&family=Funnel+Sans:ital,wdth,wght@0,75..125,300..800;1,75..125,300..800&family=Geist+Mono:wght@400;500&display=swap" rel="stylesheet">

<!-- 1. Core — always -->
<link rel="stylesheet" href="path/to/ovasys-core.css">

<!-- 2. Theme — pick one -->
<link rel="stylesheet" href="path/to/themes/theme-ovasys.css">
<!-- or theme-redlyne.css / theme-scai.css -->

<!-- 3. Project — your custom layer -->
<link rel="stylesheet" href="your-project.css">
```

For Next.js, use `@import` in `globals.css` instead.

---

## Themes

| File | Background | Accent | Used by |
|---|---|---|---|
| `theme-ovasys.css` | `#191919` dark | `#BAA3FD` purple | Ovasys website, event-kit |
| `theme-redlyne.css` | `#1A1A1A` dark | `#0D99FF` blue | Redlyne attendee app |
| `theme-scai.css` | `#F5F4EE` warm ivory | `#C96442` terracotta | SCAI case study pages |

---

## What's in core

- Font families: `--font-display` (Glegoo), `--font-body` (Funnel Sans), `--font-mono` (Geist Mono)
- Type scale: `--text-2xs` through `--text-8xl`
- Font weights, tracking, spacing scale, layout tokens
- Radius scale, shadows, easing, z-index
- Reset + base `body` styles
- Utility classes: `.type-*`, `.tracking-*`, `.flex-*`, `.grid-*`, `.mt-*` etc.
- Components: `.btn-*`, `.card-*`, `.badge-*`, `.label`, `.eyebrow`, `.blockquote`, `.form-*`
- Animations: `.fi` scroll fade-in, `.hover-lift`, `.grid-accordion`

---

## Style guide

Open `index.html` in a browser to see all tokens and components live.
Use the theme switcher to preview Ovasys / Redlyne / SCAI.

```bash
cd ovally
python3 -m http.server 9100
# → open http://localhost:9100
```

---

## Adding a new theme

Create `themes/theme-yourproject.css`:

```css
[data-theme="yourproject"] {
  --color-bg:          #your-bg;
  --color-surface:     #your-surface;
  --color-surface-2:   #your-surface-2;
  --color-surface-3:   #your-hover;
  --color-border:      your-border;
  --color-border-s:    your-subtle-border;
  --color-border-xs:   your-ghost-border;
  --color-white:       #ffffff;
  --color-text:        your-text;
  --color-text-muted:  your-text-muted;
  --color-text-faint:  your-text-faint;
  --color-text-ghost:  your-text-ghost;
  --color-text-light:  your-text-light;
  --color-accent:      your-accent;
  --color-accent-dim:  your-accent-dim;
  --color-accent-hover: your-accent-hover;
}
```

Then add a button to the theme switcher in `index.html`.
