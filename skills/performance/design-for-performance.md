---
name: design-for-performance
description: Font loading, image optimization, layout shift prevention, critical CSS, and performance-conscious design decisions.
category: performance
related:
  - skills/performance/perceived-performance.md
  - skills/core/typography.md
  - skills/responsive/responsive-strategy.md
platforms: web
---

# Design for Performance

> Performance is a design constraint, not a development afterthought. Every font, image, animation, and layout choice has a performance cost. A beautiful interface that takes 5 seconds to load is a failed interface.

## Principles

1. **Performance budgets are design constraints.** Set a budget (e.g., < 200KB JS, < 500KB total, < 3 fonts) and design within it.
2. **Layout shift is the worst performance sin.** Content jumping as images load or fonts swap is visually jarring and damages trust. Prevent it.
3. **The fastest code is no code.** Every library, font, and image you add has a cost. Remove what doesn't earn its bytes.
4. **Measure, don't guess.** Use Lighthouse, Web Vitals, and real user monitoring. Opinions about performance are worthless without data.

---

## Patterns

### Font Loading Strategy

```html
<!-- Preload critical fonts -->
<link rel="preload" href="/fonts/body.woff2" as="font" type="font/woff2" crossorigin>
```

```css
/* font-display: swap — text visible immediately with fallback */
@font-face {
  font-family: 'Body Font';
  src: url('/fonts/body.woff2') format('woff2');
  font-display: swap;
}

/* font-display: optional — only uses web font if already cached */
/* Best for non-critical display fonts */
@font-face {
  font-family: 'Display Font';
  src: url('/fonts/display.woff2') format('woff2');
  font-display: optional;
}

/* Fallback stack that minimizes layout shift */
body {
  font-family: 'Body Font', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

Optimization:
- Subset fonts to needed character sets (Latin only = ~30-50KB saved)
- Use variable fonts (one file, all weights)
- Maximum 2-3 font files
- Prefer WOFF2 format (best compression)

### Image Optimization

```html
<!-- Modern format with fallback -->
<picture>
  <source srcset="photo.avif" type="image/avif">
  <source srcset="photo.webp" type="image/webp">
  <img src="photo.jpg" alt="Description"
       width="800" height="450"
       loading="lazy" decoding="async">
</picture>

<!-- Responsive with srcset -->
<img
  srcset="photo-400.webp 400w, photo-800.webp 800w, photo-1200.webp 1200w"
  sizes="(min-width: 1024px) 50vw, 100vw"
  src="photo-800.webp"
  alt="Description"
  width="800" height="450"
  loading="lazy" decoding="async">
```

Rules:
- Always include `width` and `height` attributes (prevents layout shift)
- Use `loading="lazy"` for below-fold images
- Use `decoding="async"` to avoid blocking the main thread
- AVIF > WebP > JPEG for photos (AVIF is 50% smaller than JPEG)
- SVG for icons and simple illustrations (infinitely scalable, cacheable)
- Use `<picture>` for art direction (different crops at different sizes)

### Layout Shift Prevention (CLS)

```css
/* Reserve space for images with aspect-ratio */
img {
  max-width: 100%;
  height: auto;
  aspect-ratio: attr(width) / attr(height); /* Uses HTML width/height */
}

/* Or set explicitly */
.hero-image {
  aspect-ratio: 16 / 9;
  width: 100%;
  object-fit: cover;
}

/* Reserve space for ads or dynamic content */
.ad-slot {
  min-height: 250px;
  background: var(--color-bg-surface-raised);
}

/* Prevent font-swap layout shift with size-adjust */
@font-face {
  font-family: 'Body Font';
  src: url('/fonts/body.woff2') format('woff2');
  font-display: swap;
  size-adjust: 105%; /* Match metrics of fallback font */
}
```

### Critical CSS

Load only the CSS needed for above-the-fold content immediately. Defer the rest.

```html
<head>
  <!-- Critical CSS inlined -->
  <style>
    /* Only styles needed for initial viewport */
    body { margin: 0; font-family: system-ui, sans-serif; }
    .header { /* ... */ }
    .hero { /* ... */ }
  </style>
  
  <!-- Non-critical CSS loaded async -->
  <link rel="preload" href="/styles/full.css" as="style"
        onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="/styles/full.css"></noscript>
</head>
```

### CSS Containment

```css
/* Isolate components from layout recalculation */
.card {
  contain: layout style; /* This component's internals don't affect siblings */
}

/* For virtualized lists */
.virtual-list-item {
  contain: strict; /* Maximum containment: layout + size + style + paint */
  content-visibility: auto; /* Skip rendering for offscreen elements */
}
```

### SVG vs Icon Font vs Inline

| Method | Best for | Size | Scalability |
|--------|---------|------|-------------|
| Inline SVG | Few icons, needs color control | ~200B each | Perfect |
| SVG sprite | Many icons, cacheable | ~5-10KB total | Perfect |
| Icon font | Legacy, many icons | ~20-50KB | Good |
| PNG/JPG | Never for icons | Large | Poor |

```html
<!-- SVG sprite (recommended) -->
<svg class="icon" aria-hidden="true">
  <use href="/icons.svg#icon-search" />
</svg>
```

---

## Anti-Patterns

- **Unoptimized images** — a 5MB hero image when 200KB WebP would suffice
- **Loading 10 font weights** — use variable fonts or limit to 2-3 weights
- **No width/height on images** — causes layout shift as images load
- **Render-blocking CSS** — all CSS blocks rendering; inline critical CSS, async the rest
- **JavaScript-driven layout** — use CSS for layout; JS layout calculations are slow
- **Huge icon libraries** — importing an entire icon library for 12 icons

---

## Accessibility Notes

- Performance IS accessibility — slow-loading pages are inaccessible on low-bandwidth connections
- `loading="lazy"` should not be used on above-fold images (delays LCP)
- Font loading should not cause invisible text (use `font-display: swap`)
- Layout shift disorients users with cognitive disabilities and screen magnifier users

---

## Related Skills

- [Perceived Performance](perceived-performance.md) — making interfaces feel fast
- [Typography](../core/typography.md) — font selection and loading
- [Responsive Strategy](../responsive/responsive-strategy.md) — responsive images

---

## Checklist

- [ ] Fonts: max 2-3 files, WOFF2, font-display: swap, preloaded
- [ ] Images: AVIF/WebP with JPEG fallback, width/height attributes set
- [ ] Below-fold images use loading="lazy"
- [ ] No layout shift from images or dynamic content
- [ ] Critical CSS inlined, non-critical deferred
- [ ] SVG sprites for icons (not icon fonts or individual files)
- [ ] CSS containment on repeated components
- [ ] Performance measured with Lighthouse / Web Vitals
