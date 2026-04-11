---
name: visual-hierarchy
description: Principles and patterns for guiding user attention through size, color, contrast, position, and spatial relationships.
category: core
related:
  - skills/core/typography.md
  - skills/core/color-systems.md
  - skills/core/spacing-and-layout.md
  - skills/core/design-thinking.md
platforms: both
---

# Visual Hierarchy

> Visual hierarchy is the invisible hand that guides a user's eye through an interface. Without it, users face a wall of equally-weighted elements and have to work to find what matters. With it, the interface communicates priority, relationships, and flow before a single word is read.

## Principles

1. **Every screen needs exactly one focal point.** If everything is important, nothing is. Identify the single most critical element and make it visually dominant. Everything else supports it.

2. **Hierarchy is created through contrast, not just size.** A small, bright element on a muted background can dominate a large, gray heading. Size, color, weight, spacing, and position all contribute to hierarchy.

3. **Whitespace is an active design element.** Empty space around an element gives it importance. Crowded elements feel secondary. Generous padding signals "this matters."

4. **Users scan, they don't read.** Design for F-patterns (text content) and Z-patterns (marketing pages). Place critical elements where eyes naturally land.

5. **Group related elements, separate unrelated ones.** Gestalt principles aren't optional — proximity, similarity, and enclosure are how users parse structure without thinking.

6. **Visual hierarchy must match DOM hierarchy.** Screen readers follow source order. If your visual hierarchy doesn't match the document structure, accessible users get a different (broken) experience.

---

## Patterns

### 1. Scanning Patterns

**F-Pattern (Text-Heavy Pages)**

Users scan in an F-shape: across the top, down the left edge, across again lower. Place key content along these lines.

```html
<article class="f-pattern">
  <header class="f-pattern__top">
    <h1>The headline gets full attention</h1>
    <p class="lede">This subheading gets the second horizontal scan</p>
  </header>
  <div class="f-pattern__body">
    <aside class="f-pattern__left">
      <!-- Key info along the left edge: labels, nav, timestamps -->
      <nav class="section-nav">
        <a href="#intro" class="active">Introduction</a>
        <a href="#method">Methodology</a>
        <a href="#results">Results</a>
      </nav>
    </aside>
    <main class="f-pattern__content">
      <!-- Content flows naturally; bolded keywords catch the scan -->
      <p><strong>Key finding:</strong> Users read the first two words of every line...</p>
    </main>
  </div>
</article>
```

```css
.f-pattern {
  max-width: 960px;
  margin: 0 auto;
}
.f-pattern__top {
  padding: 3rem 0;
  border-bottom: 1px solid var(--color-border);
  margin-bottom: 2rem;
}
.f-pattern__top h1 {
  font-size: 2.5rem;
  font-weight: 700;
  line-height: 1.15;
  margin-bottom: 0.75rem;
}
.f-pattern__top .lede {
  font-size: 1.25rem;
  color: var(--color-text-secondary);
  max-width: 640px;
}
.f-pattern__body {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 3rem;
}
.f-pattern__left {
  position: sticky;
  top: 2rem;
  align-self: start;
}
.section-nav a {
  display: block;
  padding: 0.5rem 0;
  color: var(--color-text-tertiary);
  font-size: 0.875rem;
  text-decoration: none;
  border-left: 2px solid transparent;
  padding-left: 1rem;
}
.section-nav a.active {
  color: var(--color-text-primary);
  font-weight: 600;
  border-left-color: var(--color-accent);
}
```

**Z-Pattern (Marketing / Landing Pages)**

Users scan in a Z: top-left to top-right, diagonal to bottom-left, across to bottom-right. Place logo top-left, CTA top-right, value prop bottom-center.

```html
<section class="z-pattern-hero">
  <nav class="z-top">
    <div class="z-top-left">
      <span class="logo">Brand</span>
    </div>
    <div class="z-top-right">
      <a href="/login" class="btn btn--secondary">Log In</a>
      <a href="/signup" class="btn btn--primary">Get Started</a>
    </div>
  </nav>
  <div class="z-center">
    <h1>Headline that captures the diagonal scan</h1>
    <p>Supporting text that bridges top to bottom</p>
  </div>
  <div class="z-bottom">
    <a href="/signup" class="btn btn--primary btn--large">Primary Action</a>
    <span class="social-proof">Trusted by 10,000+ teams</span>
  </div>
</section>
```

```css
.z-pattern-hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding: 2rem 4rem;
}
.z-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.z-center {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  max-width: 720px;
}
.z-center h1 {
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.02em;
  margin-bottom: 1.5rem;
}
.z-bottom {
  display: flex;
  align-items: center;
  gap: 2rem;
  padding-bottom: 2rem;
}
```

### 2. Size Hierarchy

Size is the most obvious hierarchy signal. Use a deliberate scale, not arbitrary values.

```css
/* Size hierarchy for text */
:root {
  --text-display: clamp(3rem, 6vw, 5rem);     /* Hero headlines */
  --text-h1: clamp(2rem, 4vw, 3rem);           /* Page titles */
  --text-h2: clamp(1.5rem, 3vw, 2rem);         /* Section titles */
  --text-h3: 1.25rem;                           /* Subsection titles */
  --text-body: 1rem;                            /* Default body */
  --text-small: 0.875rem;                       /* Secondary text */
  --text-caption: 0.75rem;                      /* Tertiary text */
}

/* Size hierarchy for interactive elements */
.btn--large   { padding: 1rem 2rem; font-size: 1.125rem; }  /* Primary CTA */
.btn--default { padding: 0.625rem 1.25rem; font-size: 1rem; }  /* Standard actions */
.btn--small   { padding: 0.375rem 0.75rem; font-size: 0.875rem; }  /* Inline actions */

/* Size hierarchy for components */
.card--featured {
  grid-column: span 2;
  grid-row: span 2;
  /* Larger card = more important content */
}
.card--standard {
  grid-column: span 1;
}
```

**Component Size Hierarchy in Practice:**

```html
<div class="action-bar">
  <!-- Primary: large, filled, high contrast -->
  <button class="btn btn--primary btn--large">Save Changes</button>
  
  <!-- Secondary: default size, outlined -->
  <button class="btn btn--secondary">Preview</button>
  
  <!-- Tertiary: small, text-only -->
  <button class="btn btn--ghost btn--small">Discard</button>
</div>
```

```css
.action-bar {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  justify-content: flex-end;
}
.btn--primary {
  background: var(--color-accent);
  color: white;
  font-weight: 600;
  border: none;
  border-radius: 0.5rem;
}
.btn--secondary {
  background: transparent;
  color: var(--color-accent);
  border: 1.5px solid var(--color-accent);
  border-radius: 0.5rem;
}
.btn--ghost {
  background: transparent;
  color: var(--color-text-secondary);
  border: none;
  text-decoration: underline;
  text-underline-offset: 2px;
}
```

### 3. Color & Contrast Hierarchy

Use contrast levels to separate primary, secondary, and tertiary content.

```css
:root {
  /* Text hierarchy through color */
  --color-text-primary: #0f172a;     /* Highest contrast: headings, key info */
  --color-text-secondary: #475569;   /* Medium contrast: body, descriptions */
  --color-text-tertiary: #94a3b8;    /* Low contrast: timestamps, hints, metadata */
  --color-text-disabled: #cbd5e1;    /* Barely visible: disabled states */

  /* Surface hierarchy through shade */
  --color-bg-page: #ffffff;          /* Base */
  --color-bg-surface: #f8fafc;       /* Raised: cards, sections */
  --color-bg-elevated: #f1f5f9;      /* Higher: dropdowns, popovers */
  --color-bg-overlay: rgba(0,0,0,0.5); /* Highest: modal backdrops */
  
  /* Accent for directing attention */
  --color-accent: #2563eb;           /* Interactive, primary actions */
  --color-accent-subtle: #eff6ff;    /* Background highlight */
}
```

**Layered Content Example:**

```html
<section class="content-layers">
  <div class="layer-primary">
    <h2>Primary Content</h2>
    <p>This has highest contrast and visual weight.</p>
    <button class="btn btn--primary">Take Action</button>
  </div>
  <div class="layer-secondary">
    <h3>Supporting Context</h3>
    <p>This is visible but doesn't compete with primary.</p>
  </div>
  <div class="layer-tertiary">
    <span>Metadata</span>
    <span>Last updated: 2 hours ago</span>
  </div>
</section>
```

```css
.layer-primary {
  color: var(--color-text-primary);
}
.layer-primary h2 {
  font-size: var(--text-h2);
  font-weight: 700;
  margin-bottom: 0.5rem;
}
.layer-secondary {
  color: var(--color-text-secondary);
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--color-bg-elevated);
}
.layer-secondary h3 {
  font-size: var(--text-h3);
  font-weight: 600;
  color: var(--color-text-primary); /* Headings always primary */
  margin-bottom: 0.25rem;
}
.layer-tertiary {
  color: var(--color-text-tertiary);
  font-size: var(--text-small);
  margin-top: 1rem;
  display: flex;
  gap: 1rem;
}
```

### 4. Spatial Hierarchy (Gestalt Principles)

**Proximity: Related items close together, unrelated items far apart.**

```html
<div class="settings-group">
  <div class="setting-section">
    <h3 class="setting-section__title">Notifications</h3>
    <!-- Tight spacing = these belong together -->
    <div class="setting-row">
      <label>Email notifications</label>
      <input type="checkbox" checked>
    </div>
    <div class="setting-row">
      <label>Push notifications</label>
      <input type="checkbox">
    </div>
    <div class="setting-row">
      <label>Weekly digest</label>
      <input type="checkbox" checked>
    </div>
  </div>
  <!-- Large gap = new concept group -->
  <div class="setting-section">
    <h3 class="setting-section__title">Privacy</h3>
    <div class="setting-row">
      <label>Profile visibility</label>
      <select>
        <option>Public</option>
        <option>Private</option>
      </select>
    </div>
    <div class="setting-row">
      <label>Search indexing</label>
      <input type="checkbox">
    </div>
  </div>
</div>
```

```css
.settings-group {
  display: flex;
  flex-direction: column;
  gap: 3rem; /* Large gap between concept groups */
}
.setting-section__title {
  font-size: var(--text-h3);
  font-weight: 600;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--color-bg-elevated);
}
.setting-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0; /* Tight spacing within group */
}
.setting-row + .setting-row {
  border-top: 1px solid var(--color-bg-surface);
}
```

**Enclosure: Borders and backgrounds define groups.**

```css
/* Card enclosure groups related content */
.card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-bg-elevated);
  border-radius: 0.75rem;
  padding: 1.5rem;
}

/* Subtle background enclosure (no border needed) */
.info-block {
  background: var(--color-accent-subtle);
  border-radius: 0.5rem;
  padding: 1rem 1.25rem;
  border-left: 3px solid var(--color-accent);
}
```

### 5. Visual Weight

Visual weight determines where the eye goes. Heavier elements attract first.

**Weight factors (from heaviest to lightest):**
- Dark colors > light colors
- Large elements > small elements
- Saturated colors > muted colors
- Complex shapes > simple shapes
- Dense content > sparse content
- Warm colors > cool colors (red advances, blue recedes)
- Filled shapes > outlined shapes

```html
<section class="hero">
  <div class="hero__content">
    <!-- Heavy: large, dark, bold = focal point -->
    <h1 class="hero__title">Design better.</h1>
    <!-- Medium: smaller, secondary color = supporting -->
    <p class="hero__subtitle">A complete knowledge base for AI-assisted interface design.</p>
    <!-- Heavy accent: filled, saturated = action target -->
    <div class="hero__actions">
      <a href="#start" class="btn btn--primary btn--large">Get Started</a>
      <!-- Light: outlined, unsaturated = secondary option -->
      <a href="#learn" class="btn btn--ghost">Learn More</a>
    </div>
  </div>
  <!-- Light: muted, decorative = doesn't compete -->
  <div class="hero__visual" aria-hidden="true">
    <div class="hero__decoration"></div>
  </div>
</section>
```

```css
.hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  min-height: 80vh;
  padding: 4rem;
}
.hero__title {
  font-size: var(--text-display);
  font-weight: 900;
  letter-spacing: -0.03em;
  line-height: 1;
  color: var(--color-text-primary);
  margin-bottom: 1.5rem;
}
.hero__subtitle {
  font-size: 1.25rem;
  color: var(--color-text-secondary);
  line-height: 1.6;
  max-width: 480px;
  margin-bottom: 2.5rem;
}
.hero__actions {
  display: flex;
  gap: 1rem;
  align-items: center;
}
.hero__decoration {
  width: 100%;
  aspect-ratio: 1;
  background: var(--color-bg-surface);
  border-radius: 2rem;
  opacity: 0.7;
  /* Intentionally muted: doesn't compete with content */
}
```

### 6. Content Density Spectrum

**Sparse (Marketing/Landing):**
```css
.sparse-layout {
  max-width: 720px;
  margin: 0 auto;
  padding: 6rem 2rem;
}
.sparse-layout h1 { margin-bottom: 2rem; }
.sparse-layout p { margin-bottom: 1.5rem; line-height: 1.8; }
.sparse-layout section + section { margin-top: 6rem; }
```

**Balanced (Application/SaaS):**
```css
.balanced-layout {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}
.balanced-layout h1 { margin-bottom: 1rem; }
.balanced-layout p { margin-bottom: 1rem; line-height: 1.6; }
.balanced-layout section + section { margin-top: 3rem; }
```

**Dense (Dashboard/Admin):**
```css
.dense-layout {
  max-width: 1440px;
  margin: 0 auto;
  padding: 1rem;
}
.dense-layout h1 { margin-bottom: 0.5rem; font-size: 1.25rem; }
.dense-layout p { margin-bottom: 0.5rem; line-height: 1.4; font-size: 0.875rem; }
.dense-layout section + section { margin-top: 1.5rem; }
```

### 7. Emphasis Techniques

```css
/* Background emphasis — draw eye with color block */
.emphasis-bg {
  background: var(--color-accent-subtle);
  padding: 1.5rem;
  border-radius: 0.75rem;
}

/* Border emphasis — left accent border for callouts */
.emphasis-border {
  border-left: 3px solid var(--color-accent);
  padding-left: 1.25rem;
}

/* Elevation emphasis — shadow lifts element forward */
.emphasis-shadow {
  box-shadow:
    0 1px 3px rgba(0,0,0,0.06),
    0 4px 12px rgba(0,0,0,0.08);
}

/* Ring emphasis — focus or selected state */
.emphasis-ring {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Scale emphasis — enlarged to stand out */
.emphasis-scale {
  transform: scale(1.05);
  z-index: 1;
  position: relative;
}

/* Badge emphasis — small indicator draws attention */
.emphasis-badge::after {
  content: '';
  width: 8px;
  height: 8px;
  background: var(--color-danger);
  border-radius: 50%;
  position: absolute;
  top: -2px;
  right: -2px;
}
```

---

## Anti-Patterns

### Everything Equal Weight
When all text is the same size, all buttons the same style, and all sections the same spacing — users can't scan. They have to read everything to find what matters.

### Competing Focal Points
Two primary CTAs. Two large headlines. Two bright accent elements. The eye bounces between them without settling. One screen = one focal point.

### Bold Everything
When every heading is bold, every link is bright, every section has a background color — nothing stands out because everything is trying to stand out.

### Color-Only Hierarchy
Using only color to differentiate importance levels. Fails for users with color blindness and in grayscale contexts (printing, accessibility).

### Decorating Secondary Content
Adding borders, shadows, backgrounds, and icons to metadata and helper text. Secondary content should recede, not compete.

### No Breathing Room
Filling every pixel with content. Dense doesn't mean cluttered — even data-heavy interfaces need structured whitespace between groups.

---

## Platform Considerations

### Web
- Above-the-fold hierarchy matters for landing pages (first viewport is the hook)
- Scrolling changes the game: important elements can be below the fold if the hierarchy invites scrolling
- Wide screens need careful hierarchy — don't just stretch; consider max-width constraints and multi-column layouts
- Hover states provide a secondary hierarchy layer (only on desktop)

### Mobile
- Smaller viewport = fewer hierarchy levels needed (3 is usually max)
- Thumb zone affects where primary actions go (bottom of screen)
- Larger touch targets shift size proportions vs desktop
- System bars (status bar, home indicator) compete for attention — respect safe areas

### Tablet
- Hybrid considerations: sometimes portrait (phone-like), sometimes landscape (desktop-like)
- Sidebar + main content pattern works well for hierarchy
- Can support more hierarchy levels than phone, fewer than desktop

---

## Accessibility Notes

- **Don't rely on color alone.** Pair color with size, weight, or icons to indicate importance.
- **DOM order must match visual order.** Screen readers follow source order, not visual position. Use CSS Grid `order` sparingly and only when DOM order is also logical.
- **Heading levels must be sequential.** Don't skip from h1 to h4 for visual styling — use CSS to size headings, keep semantic levels correct.
- **Ensure hierarchy works at 200% zoom.** If zooming collapses your hierarchy (everything becomes same size), it wasn't robust.
- **Focus indicators create an accessibility hierarchy.** Make sure focused elements are clearly visible — this is the hierarchy for keyboard users.

---

## Related Skills

- [Typography](typography.md) — type scale and font weight are primary hierarchy tools
- [Color Systems](color-systems.md) — color contrast levels create visual layering
- [Spacing & Layout](spacing-and-layout.md) — spatial grouping and whitespace drive hierarchy
- [Design Thinking](design-thinking.md) — identifying what should be primary/secondary/tertiary
- [Accessibility Foundations](../accessibility/accessibility-foundations.md) — ensuring hierarchy works for all users

---

## Checklist

- [ ] One clear focal point per screen
- [ ] Primary, secondary, and tertiary levels are visually distinct
- [ ] Gestalt grouping: related items are proximate, unrelated items are separated
- [ ] Heading hierarchy is semantic (h1 > h2 > h3, no skipping)
- [ ] DOM order matches visual reading order
- [ ] Hierarchy works without color (tested in grayscale)
- [ ] Hierarchy survives 200% zoom
- [ ] Interactive elements have clear visual weight relative to their importance
- [ ] Whitespace is used intentionally (not just "leftover space")
