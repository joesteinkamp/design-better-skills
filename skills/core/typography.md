---
name: typography
description: Type systems, font pairing, scales, fluid typography, and readability optimization for distinctive, production-grade interfaces.
category: core
related:
  - skills/core/visual-hierarchy.md
  - skills/core/spacing-and-layout.md
  - skills/core/color-systems.md
  - skills/systems/design-tokens.md
  - skills/accessibility/visual-accessibility.md
platforms: both
---

# Typography

> Typography is the interface. Roughly 80% of any UI is text — headings, labels, body copy, buttons, navigation, metadata. The choice of typeface, the rhythm of the scale, the measure of a line — these aren't finishing touches, they're the foundation. Get typography right and a plain layout feels polished. Get it wrong and the most sophisticated design feels amateur.

## Principles

1. **Typography IS the interface.** It's not decoration applied after layout. It's the primary material you're building with. Choose fonts with the same care you'd choose a framework.

2. **Never default to Inter, Roboto, or Arial.** These fonts are invisible — they communicate nothing. Every typeface has a personality. Choose one that matches your design's intent.

3. **A type scale creates rhythm.** Using a mathematical scale (rather than arbitrary sizes) ensures consistent proportions. Randomness creates visual noise; a scale creates harmony.

4. **Pair fonts by contrast, not similarity.** Two similar sans-serifs fight. A distinctive display serif paired with a clean sans-serif body creates productive tension. The pair should be different enough to be clearly intentional.

5. **Readability trumps aesthetics for body text.** A gorgeous display font can be illegible at 16px. Use distinctive fonts for headings and display, but prioritize readability for anything users read in paragraphs.

---

## Patterns

### 1. Type Scale Construction

A type scale is a set of font sizes derived from a consistent ratio. This creates harmonic relationships between sizes.

**Common Ratios:**
| Ratio | Name | Character |
|-------|------|-----------|
| 1.125 | Major Second | Very tight, for dense UIs |
| 1.200 | Minor Third | Subtle, professional |
| 1.250 | Major Third | Versatile, most common for apps |
| 1.333 | Perfect Fourth | Clear distinction between levels |
| 1.500 | Perfect Fifth | Dramatic, for marketing/editorial |
| 1.618 | Golden Ratio | Maximum drama, display-heavy |

**Complete Type Scale (Major Third — 1.250):**

```css
:root {
  /* Base: 1rem = 16px */
  --text-xs:      0.64rem;    /* 10.24px — fine print, badges */
  --text-sm:      0.8rem;     /* 12.8px  — captions, metadata */
  --text-base:    1rem;       /* 16px    — body text */
  --text-md:      1.25rem;    /* 20px    — large body, card titles */
  --text-lg:      1.563rem;   /* 25px    — section headings (h3) */
  --text-xl:      1.953rem;   /* 31.25px — page sections (h2) */
  --text-2xl:     2.441rem;   /* 39px    — page titles (h1) */
  --text-3xl:     3.052rem;   /* 48.8px  — hero headlines */
  --text-4xl:     3.815rem;   /* 61px    — display, splash screens */
}
```

**Usage in Context:**

```css
/* Apply the scale to semantic elements */
h1           { font-size: var(--text-2xl); }
h2           { font-size: var(--text-xl); }
h3           { font-size: var(--text-lg); }
h4           { font-size: var(--text-md); }
body         { font-size: var(--text-base); }
.text-small  { font-size: var(--text-sm); }
.text-caption { font-size: var(--text-xs); }

/* Display text for hero sections */
.display     { font-size: var(--text-4xl); }
.display-sm  { font-size: var(--text-3xl); }
```

### 2. Font Pairing

**The Contrast Principle:** Pair a distinctive display font (headings) with a refined body font (paragraphs). They should differ in classification (serif vs. sans, geometric vs. humanist) but share a similar x-height and feel.

**Recommended Pairings (Avoid the Overused):**

```css
/* Elegant Editorial */
--font-display: 'Instrument Serif', serif;
--font-body: 'Plus Jakarta Sans', sans-serif;
/* Character: sophisticated, modern editorial. Great for blogs, magazines, portfolios. */

/* Warm & Characterful */
--font-display: 'Fraunces', serif;
--font-body: 'Nunito Sans', sans-serif;
/* Character: quirky but refined. Great for lifestyle brands, food, creativity. */

/* Bold & Geometric */
--font-display: 'Syne', sans-serif;
--font-body: 'Source Serif 4', serif;
/* Character: strong, architectural. Great for agencies, tech, architecture. */

/* Modern & Clean */
--font-display: 'Cabinet Grotesk', sans-serif;
--font-body: 'Literata', serif;
/* Character: contemporary, balanced. Great for SaaS, fintech, productivity. */

/* Technical & Precise */
--font-display: 'Space Grotesk', sans-serif;
--font-body: 'IBM Plex Sans', sans-serif;
--font-mono: 'JetBrains Mono', monospace;
/* Character: structured, developer-friendly. Great for dev tools, APIs, dashboards. */

/* Playful & Approachable */
--font-display: 'Bricolage Grotesque', sans-serif;
--font-body: 'Instrument Sans', sans-serif;
/* Character: warm, friendly. Great for consumer apps, onboarding, education. */

/* Luxury & Restrained */
--font-display: 'Cormorant Garamond', serif;
--font-body: 'Jost', sans-serif;
/* Character: refined, high-end. Great for fashion, real estate, premium brands. */
```

**Font Stack with System Fallbacks:**

```css
:root {
  --font-display: 'Instrument Serif', 'Georgia', 'Times New Roman', serif;
  --font-body: 'Plus Jakarta Sans', 'Segoe UI', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', 'Cascadia Code', 'Fira Code', 'Consolas', monospace;
}

body {
  font-family: var(--font-body);
}

h1, h2, h3, .display {
  font-family: var(--font-display);
}

code, pre, .mono {
  font-family: var(--font-mono);
}
```

**Loading with @font-face:**

```css
@font-face {
  font-family: 'Instrument Serif';
  src: url('/fonts/InstrumentSerif-Regular.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Instrument Serif';
  src: url('/fonts/InstrumentSerif-Italic.woff2') format('woff2');
  font-weight: 400;
  font-style: italic;
  font-display: swap;
}

@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('/fonts/PlusJakartaSans-Variable.woff2') format('woff2');
  font-weight: 200 800;
  font-style: normal;
  font-display: swap;
}
```

### 3. Fluid Typography

Use `clamp()` for font sizes that scale smoothly between viewports, eliminating jarring breakpoint jumps.

**Formula:** `clamp(min, preferred, max)`
- **min**: smallest acceptable size (mobile)
- **preferred**: viewport-relative size (scales between min and max)
- **max**: largest acceptable size (desktop)

```css
:root {
  /* Fluid type scale: smoothly scales from 320px to 1280px viewport */
  --text-xs:   clamp(0.625rem, 0.58rem + 0.18vw, 0.75rem);
  --text-sm:   clamp(0.75rem, 0.71rem + 0.18vw, 0.875rem);
  --text-base: clamp(0.938rem, 0.89rem + 0.24vw, 1.063rem);
  --text-md:   clamp(1.125rem, 1.05rem + 0.36vw, 1.313rem);
  --text-lg:   clamp(1.313rem, 1.17rem + 0.6vw, 1.688rem);
  --text-xl:   clamp(1.563rem, 1.33rem + 0.96vw, 2.188rem);
  --text-2xl:  clamp(1.875rem, 1.53rem + 1.44vw, 2.813rem);
  --text-3xl:  clamp(2.25rem, 1.73rem + 2.16vw, 3.625rem);
  --text-4xl:  clamp(2.75rem, 1.96rem + 3.3vw, 4.875rem);
}
```

**Simplified approach for a single heading:**
```css
.hero-title {
  font-size: clamp(2.5rem, 1.5rem + 4vw, 5rem);
  /* At 320px viewport: 2.5rem (40px)
     At 1280px viewport: 5rem (80px)
     Smoothly scales between */
}
```

### 4. Typographic Hierarchy

A complete typographic system defines size, weight, line-height, letter-spacing, and color for each level.

```css
/* Display — hero headlines, splash text */
.text-display {
  font-family: var(--font-display);
  font-size: var(--text-4xl);
  font-weight: 800;
  line-height: 1.05;
  letter-spacing: -0.03em;
  color: var(--color-text-primary);
}

/* H1 — page titles */
h1, .text-h1 {
  font-family: var(--font-display);
  font-size: var(--text-2xl);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -0.02em;
  color: var(--color-text-primary);
}

/* H2 — major sections */
h2, .text-h2 {
  font-family: var(--font-display);
  font-size: var(--text-xl);
  font-weight: 600;
  line-height: 1.2;
  letter-spacing: -0.01em;
  color: var(--color-text-primary);
}

/* H3 — subsections */
h3, .text-h3 {
  font-family: var(--font-body);
  font-size: var(--text-lg);
  font-weight: 600;
  line-height: 1.3;
  letter-spacing: 0;
  color: var(--color-text-primary);
}

/* H4 — card titles, minor headings */
h4, .text-h4 {
  font-family: var(--font-body);
  font-size: var(--text-md);
  font-weight: 600;
  line-height: 1.4;
  color: var(--color-text-primary);
}

/* Body — default paragraph text */
.text-body, p {
  font-family: var(--font-body);
  font-size: var(--text-base);
  font-weight: 400;
  line-height: 1.6;
  color: var(--color-text-secondary);
}

/* Small — secondary body text */
.text-small {
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: 400;
  line-height: 1.5;
  color: var(--color-text-secondary);
}

/* Caption — metadata, timestamps, helper text */
.text-caption {
  font-family: var(--font-body);
  font-size: var(--text-xs);
  font-weight: 400;
  line-height: 1.4;
  color: var(--color-text-tertiary);
}

/* Overline — labels, categories, section markers */
.text-overline {
  font-family: var(--font-body);
  font-size: var(--text-xs);
  font-weight: 600;
  line-height: 1;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-text-tertiary);
}

/* UI — buttons, nav items, form labels */
.text-ui {
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: 500;
  line-height: 1;
  letter-spacing: 0.01em;
  color: var(--color-text-primary);
}
```

### 5. Line Height, Spacing & Measure

**Line Height Rules:**
```css
:root {
  --leading-tight: 1.1;     /* Display text, large headings */
  --leading-snug: 1.25;     /* H1-H2 headings */
  --leading-normal: 1.5;    /* Body text, paragraphs */
  --leading-relaxed: 1.7;   /* Long-form reading, articles */
}
```

**Measure (Line Length) — the most overlooked readability factor:**
```css
/* Optimal: 45-75 characters per line */
.prose {
  max-width: 65ch; /* Character-based width — always readable */
}

/* For wider layouts, use columns */
.wide-prose {
  column-width: 35ch;
  column-gap: 3rem;
  max-width: 1200px;
}

/* Narrow for focused reading */
.narrow-prose {
  max-width: 50ch;
}
```

**Letter Spacing:**
```css
/* Uppercase text needs extra spacing for readability */
.uppercase-label {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: var(--text-xs);
}

/* Large display text needs negative spacing for visual tightness */
.display-tight {
  letter-spacing: -0.03em;
  font-size: var(--text-4xl);
}

/* Body text: leave letter-spacing alone (font designer optimized it) */
body { letter-spacing: normal; }
```

**Paragraph Spacing:**
```css
/* Spacing between paragraphs should equal or exceed line-height */
.prose p + p {
  margin-top: 1.5em; /* Relative to font-size = consistent regardless of text size */
}

/* Heading spacing: more above (separates from previous), less below (connects to content) */
.prose h2 {
  margin-top: 2.5em;
  margin-bottom: 0.75em;
}
.prose h3 {
  margin-top: 2em;
  margin-bottom: 0.5em;
}
```

### 6. Web Font Loading

```html
<!-- Preload critical fonts in <head> -->
<link rel="preload" href="/fonts/PlusJakartaSans-Variable.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/fonts/InstrumentSerif-Regular.woff2" as="font" type="font/woff2" crossorigin>
```

```css
/* font-display strategy:
   - swap: text visible immediately with fallback, swaps when loaded (use for body)
   - optional: only uses web font if already cached (best for non-critical fonts)
*/

@font-face {
  font-family: 'Plus Jakarta Sans';
  src: url('/fonts/PlusJakartaSans-Variable.woff2') format('woff2');
  font-weight: 200 800;
  font-display: swap;
}

@font-face {
  font-family: 'Instrument Serif';
  src: url('/fonts/InstrumentSerif-Regular.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}

/* System font fallback stack that approximates metrics */
:root {
  --font-body-fallback: 'Segoe UI', system-ui, -apple-system, sans-serif;
  --font-display-fallback: Georgia, 'Times New Roman', serif;
}
```

**CSS Font Loading API for precise control:**
```javascript
// Detect font load for layout-shift-free rendering
document.fonts.ready.then(() => {
  document.documentElement.classList.add('fonts-loaded');
});
```

```css
/* Use fallback until fonts load, then swap */
body {
  font-family: var(--font-body-fallback);
}
.fonts-loaded body {
  font-family: var(--font-body);
}
```

### 7. System Font Stacks

When performance matters most or native feel is the goal:

```css
/* Modern system font stack */
:root {
  --font-system: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
    Oxygen-Sans, Ubuntu, Cantarell, 'Helvetica Neue', sans-serif;

  --font-system-serif: 'Iowan Old Style', 'Palatino Linotype',
    'URW Palladio L', P052, serif;

  --font-system-mono: ui-monospace, 'Cascadia Code', 'Source Code Pro',
    Menlo, Consolas, 'DejaVu Sans Mono', monospace;
}
```

---

## Anti-Patterns

**Font blacklist:** Inter, Roboto, Arial, Space Grotesk, Montserrat, Lato, Open Sans, Poppins — these are LLM defaults. See [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) for the full list and [Typography Pairings](../aesthetics/typography-pairings.md) for aesthetic-specific replacements.

### Too Many Fonts
More than 2-3 font families creates visual chaos and hurts performance. One display + one body + optionally one mono is the maximum.

### Ad-Hoc Sizing
Arbitrary pixel values (13px here, 17px there, 22px elsewhere) instead of a scale. Every size should come from the type scale.

### Tiny Body Text
Body text below 16px on mobile devices. Small text on small screens with variable lighting conditions is a readability disaster.

### Excessive Line Length
Lines longer than 80 characters. The eye loses its place returning to the next line. Use `max-width: 65ch`.

### Thin Weights at Small Sizes
Light (300) or thin (100) font weights below 18px. They become illegible, especially on lower-resolution screens and in low-contrast color combinations.

### All Caps Abuse
More than 3-4 words in uppercase. ALL CAPS reduces readability by 13-18% because words lose their distinctive shape. Reserve for short labels and overlines.

### Same Font as Everyone Else
Using Inter because it's "neutral" or Roboto because it's "safe." These fonts communicate nothing. A thoughtful font choice is the easiest way to elevate a design.

---

## Platform Considerations

### Web
- Variable fonts: single file, multiple weights — best for performance and flexibility
- `font-display: swap` prevents invisible text during loading
- Subset fonts to only needed character sets (Latin, etc.) to reduce file size
- Container-based font sizing is emerging with container query units (`cqi`)
- Test on Windows (font rendering differs significantly from macOS)

### iOS
- San Francisco is the system font — use it when native feel is the goal
- Dynamic Type: support `UIFontTextStyle` so fonts scale with user preferences
- SF Pro for UI, SF Pro Rounded for friendly contexts, SF Mono for code
- Minimum body text: 17pt (Apple's recommended body size)

### Android
- Roboto is the default — acceptable for native feel, but bland for brands
- Use `sp` (scale-independent pixels) for text so it respects user size settings
- Material Design type scale: display, headline, title, body, label (5 levels)
- Downloadable fonts reduce app size

### Cross-Platform
- Body text: consider using platform system fonts for native feel
- Display/headings: use brand fonts across platforms for consistency
- Respect platform text size settings (`Dynamic Type` on iOS, font size in Android settings)

---

## Accessibility Notes

- **Minimum 16px (1rem) for body text.** Smaller sizes are acceptable for non-essential metadata but never for primary content.
- **Line height >= 1.5 for body text** (WCAG 1.4.12 Text Spacing). Tighter leading is acceptable for headings.
- **Paragraph spacing >= 2x font size** when users apply custom spacing (WCAG 1.4.12).
- **Don't disable zoom.** Never use `user-scalable=no` or `maximum-scale=1` in the viewport meta tag.
- **Test with larger text.** Increase default font size to 200% — layouts should adapt, not break.
- **Sufficient contrast** for all text sizes: 4.5:1 for normal text, 3:1 for text 18px+ or 14px+ bold.
- **Don't use font size alone** to convey meaning. Pair with weight, color, or icons.

---

## Related Skills

- [Visual Hierarchy](visual-hierarchy.md) — type scale is the primary tool for creating visual hierarchy
- [Color Systems](color-systems.md) — text color levels work with the color token system
- [Spacing & Layout](spacing-and-layout.md) — typographic rhythm integrates with the spacing scale
- [Design Tokens](../systems/design-tokens.md) — font tokens integrate with the design token architecture
- [Visual Accessibility](../accessibility/visual-accessibility.md) — contrast, sizing, and readability requirements
- [Design for Performance](../performance/design-for-performance.md) — font loading and optimization strategies

---

## Checklist

- [ ] Type scale is defined using a consistent ratio (not arbitrary sizes)
- [ ] Font pairing is intentional (not default/generic)
- [ ] Body text is >= 16px on all viewports
- [ ] Line height is >= 1.5 for body text
- [ ] Line length is constrained (45-75 characters)
- [ ] Heading hierarchy is visually distinct (each level clearly different)
- [ ] Web fonts are preloaded and use font-display: swap
- [ ] System font fallbacks are defined
- [ ] Text is readable at 200% zoom
- [ ] Letter-spacing is applied to uppercase text
- [ ] Display text has negative letter-spacing for visual tightness
