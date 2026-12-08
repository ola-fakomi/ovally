# Ovally — Ovasys Design System

Master design system for all Ovasys projects.
One core. Four brand files. Each project pulls from here — no token duplication.

---

## Architecture

```
ovasys-core.css          ← structural tokens: type scale, spacing, radius, shadows
brands/brand-*.css       ← brand colors + font overrides + project aliases
your-project.css         ← project-specific components only (no tokens)
```

**Brand files do three things:**
1. Define Ovally semantic tokens (`--color-bg`, `--color-accent`, etc.)
2. Override fonts or radius per-brand where needed
3. Alias each project's existing token names to Ovally tokens — so projects can adopt Ovally without renaming a single component

---

## Brands

| File | Background | Accent | Project aliases for |
|---|---|---|---|
| `brand-ovasys.css` | `#191919` dark | `#BAA3FD` purple | Ovasys website (`--color-*`) |
| `brand-scai.css` | `#F5F4EE` warm ivory | `#C96442` terracotta | SCAI model (`--background`, `--foreground`, `--font-glegoo`, …) |
| `brand-redlyne.css` | `#1A1A1A` dark | `#0D99FF` blue | Redlyne extension (`--panel-bg`, `--panel-accent`, …) |
| `brand-olafakomi.css` | `#191919` dark | `#7B72FF` lavender | OlaFakomiFolio (`--bg`, `--text`, `--fs-*`, `--track-*`, …) |

---

## Consuming Ovally — plain HTML

```html
<head>
  <!-- 1. Fonts (core set — add brand-specific fonts separately) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Glegoo:wght@400;700&family=Funnel+Sans:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400&family=Geist+Mono:wght@400;500&display=swap" rel="stylesheet">

  <!-- 2. Core — always first -->
  <link rel="stylesheet" href="path/to/ovally/ovasys-core.css">

  <!-- 3. Brand — pick one, sets data-brand on <html> -->
  <link rel="stylesheet" href="path/to/ovally/brands/brand-ovasys.css">

  <!-- 4. Project layer — only project-specific overrides -->
  <link rel="stylesheet" href="your-project.css">
</head>
<html data-brand="ovasys">
```

---

## Consuming Ovally — Next.js / React

In your project's `globals.css`:

```css
@import 'path/to/ovally/ovasys-core.css';
@import 'path/to/ovally/brands/brand-scai.css';
```

In your `layout.tsx`, set the brand on `<html>`:

```tsx
<html lang="en" data-brand="scai">
```

The brand file supplies all Ovally tokens **and** aliases for the project's existing
shadcn/Tailwind token names (`--background`, `--foreground`, `--font-glegoo`, etc.),
so no component files need to change on first adoption.

---

## What's in core

- **Fonts**: `--font-display` (Glegoo) · `--font-body` (Funnel Sans) · `--font-mono` (Geist Mono)
- **Type scale**: `--text-2xs` (10px) → `--text-7xl` (60px) · `--text-heading` (36px)
- **Tracking**: `--tracking-tight` (−0.06em) → `--tracking-widest` (0.10em) with mid steps
- **Spacing**: `--space-1` (4px) → `--space-20` (80px)
- **Radius**: `--r-xs` (6px) · `--r-sm` (8px) · `--r-md` (14px) · `--r` (16px) · `--r-lg` (24px) · `--r-pill`
- **Shadows, easing, z-index**
- **Reset + base `body` styles**
- **Utility classes**: `.type-*` · `.tracking-*` · `.flex-*` · `.grid-*` · `.mt-*` etc.
- **Components**: `.btn-*` · `.card-*` · `.badge-*` · `.label` · `.eyebrow` · `.blockquote` · `.form-*`
- **Animations**: `.fi` scroll fade-in · `.hover-lift` · `.grid-accordion`

---

## Style guide

```bash
cd ovally
python3 -m http.server 9100
# → http://localhost:9100
```

Switch brands in the sidebar to preview Ovasys / SCAI / Redlyne / Ola Fakomi.

---

## Adding a new brand

Create `brands/brand-yourproject.css`:

```css
[data-brand="yourproject"] {

  /* 1. Ovally semantic tokens */
  --color-bg:          #your-bg;
  --color-surface:     #your-surface;
  --color-surface-2:   #your-surface-2;
  --color-surface-3:   #your-hover;
  --color-border:      your-border;
  --color-text:        your-text;
  --color-text-muted:  your-text-muted;
  --color-text-faint:  your-text-faint;
  --color-accent:      your-accent;
  --color-accent-dim:  your-accent-dim;
  --color-accent-hover: your-accent-hover;

  /* 2. Font overrides (if the brand differs from Ovally core) */
  /* --font-body: 'YourFont', sans-serif; */

  /* 3. Project aliases (map your project's existing token names to Ovally) */
  /* --your-project-token: var(--color-bg); */
}
```
