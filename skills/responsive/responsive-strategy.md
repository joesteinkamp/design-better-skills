---
name: responsive-strategy
description: Breakpoint selection, fluid vs adaptive approaches, container queries, and responsive image patterns.
category: responsive
related:
  - skills/responsive/mobile-first.md
  - skills/responsive/responsive-patterns.md
  - skills/core/spacing-and-layout.md
platforms: web
---

# Responsive Strategy

> Responsive design is the practice of building interfaces that adapt to any viewport. Not just phone/tablet/desktop — the spectrum is continuous from 320px watches to 3840px displays. The strategy you choose (fluid, adaptive, or hybrid) determines how gracefully your layout handles this range.

## Principles

1. **Design for a fluid range, not fixed breakpoints.** Content should look good at every pixel between 320px and 1440px+, not just at 3 predefined widths.
2. **Breakpoints follow content, not devices.** Add a breakpoint when the layout breaks, not at "768px because iPads."
3. **Container queries for components, media queries for layouts.** Components should adapt to their container width, not the viewport.
4. **Mobile-first CSS is a progressive enhancement strategy.** Start with the smallest layout and add complexity for larger screens.

---

## Patterns

### Breakpoint System

```css
:root {
  --bp-sm: 640px;     /* Small phones → large phones */
  --bp-md: 768px;     /* Phones → tablets */
  --bp-lg: 1024px;    /* Tablets → laptops */
  --bp-xl: 1280px;    /* Laptops → desktops */
  --bp-2xl: 1536px;   /* Large desktops */
}

/* Mobile-first: base styles are for smallest screen */
.component { /* mobile styles */ }

@media (min-width: 640px)  { .component { /* sm+ */ } }
@media (min-width: 768px)  { .component { /* md+ */ } }
@media (min-width: 1024px) { .component { /* lg+ */ } }
@media (min-width: 1280px) { .component { /* xl+ */ } }
```

### Fluid Layout (Preferred)

Uses relative units, clamp(), and auto-fill grids to create layouts that scale continuously.

```css
/* Fluid container */
.container {
  width: min(100% - 2rem, 1200px);
  margin: 0 auto;
}

/* Fluid grid — no breakpoints needed */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr));
  gap: clamp(1rem, 2vw, 2rem);
}

/* Fluid spacing */
.section {
  padding: clamp(2rem, 5vw, 6rem) 0;
}

/* Fluid typography (see typography.md for full scale) */
h1 { font-size: clamp(2rem, 1.5rem + 3vw, 4rem); }
```

### Container Queries

Components adapt to their container, not the viewport — critical for reusable components.

```css
/* Define a containment context */
.card-wrapper {
  container-type: inline-size;
}

/* Component adapts to container width */
@container (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 200px 1fr;
  }
}

@container (max-width: 399px) {
  .card {
    display: flex;
    flex-direction: column;
  }
}
```

### Responsive Images

```html
<!-- Art direction: different crops for different viewports -->
<picture>
  <source media="(min-width: 1024px)" srcset="hero-wide.avif" type="image/avif">
  <source media="(min-width: 1024px)" srcset="hero-wide.webp" type="image/webp">
  <source media="(min-width: 640px)" srcset="hero-medium.webp" type="image/webp">
  <img src="hero-small.jpg" alt="Description" loading="lazy" decoding="async">
</picture>

<!-- Resolution switching: same image, different sizes -->
<img
  srcset="photo-400.webp 400w, photo-800.webp 800w, photo-1200.webp 1200w"
  sizes="(min-width: 1024px) 33vw, (min-width: 640px) 50vw, 100vw"
  src="photo-800.webp"
  alt="Description"
  loading="lazy"
>
```

### Dynamic Viewport Height

```css
/* dvh accounts for mobile browser chrome (address bar) */
.hero {
  min-height: 100dvh; /* Dynamic viewport height */
}

/* Fallback for older browsers */
.hero {
  min-height: 100vh;
  min-height: 100dvh;
}
```

---

## Anti-Patterns

- **Device-specific breakpoints** — "iPad width" changes every year; break on content needs
- **Desktop-first CSS** — leads to fighting overrides on mobile; start mobile-first
- **Hiding content on mobile** — if it's important enough to show on desktop, it matters on mobile too; reformat, don't remove
- **Fixed-width layouts** — `width: 960px` with no max-width or responsiveness
- **Using `px` for spacing and font-size** — use `rem`, `em`, and `clamp()` for fluid scaling

---

## Accessibility Notes

- Content must be usable at 320px CSS width without horizontal scroll (WCAG 1.4.10)
- Layout at 200% zoom must not break
- Text must remain readable at all viewport sizes (min 16px body)
- Touch targets must maintain 44px minimum on all screen sizes

---

## Related Skills

- [Mobile First](mobile-first.md) — progressive enhancement from small screens
- [Responsive Patterns](responsive-patterns.md) — specific component adaptations
- [Spacing & Layout](../core/spacing-and-layout.md) — grid and flexbox fundamentals

---

## Checklist

- [ ] Works at 320px, 768px, 1024px, and 1440px+ viewports
- [ ] No horizontal scroll at any viewport
- [ ] CSS is mobile-first (min-width queries)
- [ ] Images use srcset or picture element
- [ ] Container queries used for reusable components
- [ ] `dvh` used for full-viewport sections (with `vh` fallback)
- [ ] Content is not hidden on mobile (reformatted instead)
