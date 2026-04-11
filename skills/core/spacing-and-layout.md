---
name: spacing-and-layout
description: Spacing scales, grid systems, CSS Grid and Flexbox patterns, whitespace strategy, and spatial composition for web and mobile interfaces.
category: core
related:
  - skills/core/visual-hierarchy.md
  - skills/core/typography.md
  - skills/systems/design-tokens.md
  - skills/responsive/responsive-strategy.md
  - skills/responsive/responsive-patterns.md
platforms: both
---

# Spacing & Layout

> Space is not the absence of design — it's the most powerful element in it. Generous whitespace signals premium quality. Tight spacing signals density and efficiency. A consistent spacing scale creates rhythm and harmony. Random margins and paddings create visual noise that users feel but can't name.

## Principles

1. **Use a spacing scale, never ad-hoc values.** Every margin, padding, and gap should come from a defined scale. Random values (`margin-top: 13px`) create subtle inconsistencies that erode visual quality.

2. **Whitespace is not empty — it's the most powerful layout tool.** Space around an element gives it importance. Space between elements defines their relationship. Master whitespace and your layouts will always feel intentional.

3. **CSS Grid for 2D layouts, Flexbox for 1D alignment.** Grid when you need rows AND columns. Flexbox when you need a single axis (a row of buttons, a column of cards). Misusing Flexbox for grids creates fragile layouts.

4. **Constrain content width for readability.** Text wider than 75 characters per line is hard to read. Always set `max-width` on prose containers. `65ch` is the ideal measure.

5. **Asymmetry creates interest; symmetry creates stability.** Centered, equal-column layouts feel safe. Asymmetric, grid-breaking layouts feel dynamic. Choose based on the content's personality.

---

## Patterns

### 1. Spacing Scale

**8px base scale** (the industry standard — aligns to most grid systems and device pixels):

```css
:root {
  --space-0:   0;
  --space-1:   0.25rem;   /* 4px  — hairline gaps, icon padding */
  --space-2:   0.5rem;    /* 8px  — tight element spacing */
  --space-3:   0.75rem;   /* 12px — compact component padding */
  --space-4:   1rem;      /* 16px — default element spacing */
  --space-5:   1.25rem;   /* 20px — comfortable padding */
  --space-6:   1.5rem;    /* 24px — card/section padding */
  --space-8:   2rem;      /* 32px — section spacing */
  --space-10:  2.5rem;    /* 40px — large section gaps */
  --space-12:  3rem;      /* 48px — major section breaks */
  --space-16:  4rem;      /* 64px — page section gaps */
  --space-20:  5rem;      /* 80px — hero/splash spacing */
  --space-24:  6rem;      /* 96px — dramatic spacing */
  --space-32:  8rem;      /* 128px — max dramatic spacing */
}
```

**Semantic aliases for common use cases:**
```css
:root {
  /* Element-level spacing */
  --gap-inline: var(--space-2);      /* Between inline items (icon + text) */
  --gap-element: var(--space-4);     /* Between sibling elements */
  --gap-group: var(--space-6);       /* Between groups of elements */
  
  /* Component-level spacing */
  --padding-component: var(--space-6);  /* Inside cards, panels */
  --gap-component: var(--space-4);      /* Between components */
  
  /* Section-level spacing */
  --padding-section: var(--space-16);   /* Inside page sections */
  --gap-section: var(--space-12);       /* Between page sections */
  
  /* Page-level spacing */
  --padding-page: var(--space-8);       /* Page content padding */
  --padding-page-mobile: var(--space-4); /* Mobile page padding */
}
```

### 2. CSS Grid Patterns

**The Holy Grail (Header + Sidebar + Main + Footer):**
```css
.app-layout {
  display: grid;
  grid-template-columns: 260px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  min-height: 100vh;
}
.app-header  { grid-area: header; }
.app-sidebar { grid-area: sidebar; }
.app-main    { grid-area: main; }
.app-footer  { grid-area: footer; }

@media (max-width: 768px) {
  .app-layout {
    grid-template-columns: 1fr;
    grid-template-areas:
      "header"
      "main"
      "footer";
  }
  .app-sidebar { display: none; /* Move to mobile drawer */ }
}
```

**Responsive Card Grid (auto-fill):**
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-6);
}
/* Cards automatically wrap to fill available space.
   At 320px viewport: 1 column
   At 640px: 2 columns
   At 960px: 3 columns
   No media queries needed. */
```

**12-Column Grid:**
```css
.grid-12 {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-6);
}
/* Usage */
.col-full  { grid-column: span 12; }
.col-half  { grid-column: span 6; }
.col-third { grid-column: span 4; }
.col-quarter { grid-column: span 3; }
.col-two-thirds { grid-column: span 8; }

@media (max-width: 768px) {
  .col-half,
  .col-third,
  .col-quarter,
  .col-two-thirds {
    grid-column: span 12; /* Stack on mobile */
  }
}
```

**Breakout Grid (Full-Width Elements Within Constrained Content):**
```css
.breakout-grid {
  display: grid;
  grid-template-columns:
    [full-start] 1fr
    [content-start] min(65ch, 100% - var(--space-8))
    [content-end] 1fr
    [full-end];
}
.breakout-grid > * {
  grid-column: content; /* Default: constrained */
}
.breakout-grid > .full-bleed {
  grid-column: full; /* Breaks out to full width */
}
```

```html
<article class="breakout-grid">
  <h1>Article Title</h1>           <!-- Constrained width -->
  <p>Body text stays readable...</p> <!-- Constrained width -->
  <img class="full-bleed" src="hero.jpg" alt="Full-width image">
  <p>More body text...</p>          <!-- Constrained width -->
</article>
```

**Bento Grid:**
```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 200px;
  gap: var(--space-4);
}
.bento-grid .featured {
  grid-column: span 2;
  grid-row: span 2;
}
.bento-grid .tall {
  grid-row: span 2;
}
.bento-grid .wide {
  grid-column: span 2;
}

@media (max-width: 768px) {
  .bento-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: 160px;
  }
}
```

### 3. Flexbox Patterns

**Horizontal Navigation:**
```css
.nav {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}
.nav__logo {
  margin-right: auto; /* Pushes nav items to the right */
}
.nav__item {
  padding: var(--space-2) var(--space-3);
}
```

**Perfect Centering:**
```css
/* Centering: the definitive, no-nonsense approach */
.center {
  display: grid;          /* or display: flex */
  place-items: center;    /* Centers both axes */
  min-height: 100vh;      /* Or whatever container height */
}
```

**Space-Between Card Row with Wrapping:**
```css
.card-row {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-6);
}
.card-row > .card {
  flex: 1 1 280px;  /* Grow, shrink, min 280px */
  max-width: 400px; /* Prevent single card from stretching full width */
}
```

**Sticky Footer (content pushes footer to bottom):**
```css
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
.page__content {
  flex: 1; /* Takes all available space, pushing footer down */
}
.page__footer {
  margin-top: auto; /* Alternative: just auto-margin */
}
```

### 4. Container & Content Width

```css
:root {
  --width-narrow:  640px;    /* Prose, forms, settings */
  --width-medium:  960px;    /* Mixed content, blogs */
  --width-wide:    1200px;   /* Dashboards, multi-column */
  --width-full:    1440px;   /* Admin panels, data-heavy */
}

.container-narrow { max-width: var(--width-narrow); margin: 0 auto; padding: 0 var(--space-4); }
.container-medium { max-width: var(--width-medium); margin: 0 auto; padding: 0 var(--space-4); }
.container-wide   { max-width: var(--width-wide);   margin: 0 auto; padding: 0 var(--space-4); }
.container-full   { max-width: var(--width-full);    margin: 0 auto; padding: 0 var(--space-4); }

/* Prose always constrained for readability */
.prose {
  max-width: 65ch;
}
```

**Container Queries (component-level responsiveness):**
```css
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

@container card (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: var(--space-4);
  }
}

@container card (max-width: 399px) {
  .card {
    display: flex;
    flex-direction: column;
  }
  .card img {
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
}
```

### 5. Asymmetric & Grid-Breaking Layouts

**Editorial Asymmetric Layout:**
```css
.editorial-layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 0;
  min-height: 100vh;
}
.editorial-layout__sidebar {
  padding: var(--space-12) var(--space-8);
  display: flex;
  flex-direction: column;
  justify-content: center;
  background: var(--color-bg-surface);
}
.editorial-layout__main {
  padding: var(--space-16) var(--space-12);
  /* Asymmetric padding: more on left for visual indent from sidebar */
}
```

**Overlapping Elements with Grid:**
```css
.overlap-hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr;
}
.overlap-hero__image {
  grid-column: 1 / 3;
  grid-row: 1;
  /* Image spans full width */
}
.overlap-hero__content {
  grid-column: 1 / 2;
  grid-row: 1;
  /* Content overlaps on top of image */
  z-index: 1;
  align-self: end;
  padding: var(--space-8);
  background: linear-gradient(transparent, rgba(0,0,0,0.8));
  color: white;
}
```

### 6. Whitespace as Design Tool

**Three levels of spacing create clear structure:**
```css
/* Level 1: Element spacing (within a component) */
.card__title { margin-bottom: var(--space-1); }      /* Tight: title to subtitle */
.card__subtitle { margin-bottom: var(--space-4); }   /* Medium: subtitle to body */

/* Level 2: Component spacing (between components) */
.card + .card { margin-top: var(--space-6); }         /* Cards separated clearly */

/* Level 3: Section spacing (between page sections) */
.section + .section { margin-top: var(--space-16); }  /* Major conceptual break */
```

**Density Comparison:**
```css
/* Spacious (marketing, landing pages) */
.spacious {
  --padding-component: var(--space-8);
  --gap-element: var(--space-6);
  --gap-section: var(--space-24);
}

/* Default (applications, SaaS) */
.default {
  --padding-component: var(--space-6);
  --gap-element: var(--space-4);
  --gap-section: var(--space-12);
}

/* Dense (dashboards, admin panels) */
.dense {
  --padding-component: var(--space-3);
  --gap-element: var(--space-2);
  --gap-section: var(--space-6);
  font-size: 0.875rem;
}
```

### 7. Z-Index Management

Never use arbitrary z-index values. Define a scale:

```css
:root {
  --z-base:      0;
  --z-raised:    1;      /* Cards, slightly elevated elements */
  --z-dropdown:  100;    /* Dropdowns, select menus */
  --z-sticky:    200;    /* Sticky headers, floating buttons */
  --z-overlay:   300;    /* Sidebars, drawers */
  --z-modal:     400;    /* Modal dialogs */
  --z-popover:   500;    /* Popovers, tooltips */
  --z-toast:     600;    /* Toast notifications (always on top) */
  --z-max:       9999;   /* Reserved for critical overlays (loading screens) */
}
```

```css
.dropdown    { z-index: var(--z-dropdown); }
.sticky-nav  { z-index: var(--z-sticky); position: sticky; top: 0; }
.modal       { z-index: var(--z-modal); }
.modal-backdrop { z-index: calc(var(--z-modal) - 1); }
.toast       { z-index: var(--z-toast); }
```

---

## Anti-Patterns

### Random Pixel Values
`margin-top: 13px` here, `padding: 17px` there. If a value doesn't come from your spacing scale, it breaks the rhythm.

### Margin for Layout Spacing
Using `margin` on children instead of `gap` on the parent. `gap` is cleaner, doesn't collapse, and doesn't need `:last-child` overrides.

### Nested Flexbox When Grid is Cleaner
Flexbox within Flexbox within Flexbox to create a grid. If you need 2D layout, use CSS Grid directly.

### Fixed Heights
`height: 500px` on a container whose content is dynamic. Use `min-height` if you need a minimum, but let content determine actual height.

### Magic Numbers
`margin-left: 237px` to align something. If you need precise positioning, use CSS Grid placement or relative units, not magic pixels.

### Unconstrained Content Width
Prose text running 120+ characters per line across a wide screen. Always add `max-width: 65ch` to text containers.

### Z-Index Wars
`z-index: 99999` because something else is `z-index: 9999`. Use a defined scale and refactor stacking contexts instead of escalating.

---

## Platform Considerations

### Web
- CSS Grid and Flexbox are fully supported in all modern browsers
- Container queries (`@container`) supported in all modern browsers since 2023
- `dvh` (dynamic viewport height) solves the mobile browser address bar problem vs `vh`
- `margin-block` and `padding-inline` support logical (RTL-aware) spacing
- Subgrid enables aligned nested layouts (supported in all modern browsers)

### iOS
- Auto Layout and UIStackView handle constraint-based layout
- SwiftUI: `VStack`, `HStack`, `LazyVGrid`, `LazyHGrid` for declarative layouts
- Safe area insets: `.safeAreaInset(edge:)` in SwiftUI, `safeAreaLayoutGuide` in UIKit
- Respect the home indicator (bottom safe area) on notched devices

### Android
- ConstraintLayout is the primary layout engine
- Jetpack Compose: `Row`, `Column`, `LazyVerticalGrid`, `Box` for declarative layouts
- Use `dp` (density-independent pixels) for all spacing — Android handles scaling
- Edge-to-edge display: handle system bar insets with `WindowInsets`
- Foldable device support: `WindowSizeClass` for adaptive layouts

### Cross-Platform
- Define spacing tokens in platform-agnostic format (JSON), translate to platform units
- 8px grid works everywhere: 8dp on Android, 8pt on iOS, 0.5rem on web
- Consistent padding ratios across platforms, even if absolute values differ

---

## Accessibility Notes

- **200% zoom must not break layouts.** Content should reflow, not overflow or overlap (WCAG 1.4.10 Reflow).
- **Touch targets: minimum 44x44px** with adequate spacing between targets to prevent mis-taps.
- **Content must work at 320px width** without horizontal scrolling (WCAG 1.4.10).
- **Use logical properties** (`margin-inline`, `padding-block`) for proper RTL language support.
- **Don't use `overflow: hidden`** on containers that might need to expand with larger text.
- **Spacing between interactive elements** should be at least 8px to prevent accidental activation.

---

## Related Skills

- [Visual Hierarchy](visual-hierarchy.md) — spatial grouping and whitespace drive hierarchy
- [Typography](typography.md) — typographic rhythm integrates with the spacing scale
- [Design Tokens](../systems/design-tokens.md) — spacing tokens are part of the token system
- [Responsive Strategy](../responsive/responsive-strategy.md) — breakpoints and fluid layout approaches
- [Responsive Patterns](../responsive/responsive-patterns.md) — responsive grid and component patterns

---

## Checklist

- [ ] Spacing scale is defined (all values come from the scale)
- [ ] `gap` is used instead of margins for layout spacing
- [ ] Content width is constrained for readability (max-width on prose)
- [ ] Grid is used for 2D layouts, Flexbox for 1D
- [ ] Z-index scale is defined (no magic numbers)
- [ ] Layouts survive 200% zoom and 320px viewport
- [ ] Touch targets are >= 44x44px with adequate spacing
- [ ] Logical properties used for RTL support
- [ ] Three spacing levels clear: element, component, section
- [ ] Container queries used for component-level responsiveness where appropriate
