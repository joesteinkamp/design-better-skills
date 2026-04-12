---
name: hero-and-first-viewport
description: Composition rules for hero sections and first viewport — treat it as a designed composition, not a UI dashboard. Based on OpenAI's GPT-5.4 frontend design playbook.
category: aesthetics
related:
  - skills/aesthetics/aesthetic-direction.md
  - skills/aesthetics/differentiation.md
  - skills/quality/ai-slop-anti-patterns.md
  - skills/core/visual-hierarchy.md
  - skills/core/spacing-and-layout.md
platforms: web
---

# Hero & First Viewport

> The first viewport is not a UI dashboard. It's a composition — the magazine cover, the gallery wall, the opening frame. Designers compose; AI tends to "arrange UI." The job of this skill is to shift the mental model from "place components on a page" to "compose a first impression."

## Principles

1. **First viewport = composition, not dashboard.** Don't arrange UI blocks. Compose a visual statement. The hero is to a website what the cover is to a magazine.
2. **Brand must be hero-grade on brand pages.** On a homepage or landing page, the brand itself is the primary content. Relegating it to nav/eyebrow text while a stock headline dominates is inversion.
3. **Edge-to-edge visual plane.** The hero should feel like it reaches the edges of the viewport. Inset hero images with equal margins on all sides are timid.
4. **One purpose per section.** Each section below the hero gets one purpose, one headline, one supporting sentence. Not a bullet list, stat strip, CTA, illustration, AND testimonial — one thing.

---

## The Composition Shift

### Dashboard Thinking (Wrong)
```
┌─────────────────────────────────────────┐
│ [logo]   nav nav nav nav     [sign in] │
├─────────────────────────────────────────┤
│                                         │
│  [eyebrow text]                         │
│  [headline goes here, 48px, medium]     │
│  [supporting subhead with more detail]  │
│                                         │
│  [primary CTA]  [secondary link]        │
│                                         │
│  [trusted by: logo logo logo logo]      │
│                                         │
├─────────────────────────────────────────┤
```
This treats the hero like a form with fields to fill. The brand is whispered. The headline could belong to any product. The CTA pair is predictable.

### Composition Thinking (Right)
The first viewport communicates brand identity, aesthetic commitment, and emotional tone before the user reads a single word. The copy supports the composition, not vice versa.

Examples of composition-first heroes:
- **Massive brand wordmark** taking 60%+ of the viewport, with a single supporting line
- **Full-bleed image or video** with typography overlaid at dramatic scale
- **Editorial-magazine grid** with image-left / large type-right spanning full viewport
- **Hero with dominant illustration** that IS the message (no separate headline needed)
- **Typographic composition** where the headline itself is the visual design

---

## Hero-Grade Brand Signaling

On branded marketing pages, the brand must feel like the hero — not a small logo in nav while a generic headline shouts.

**Wrong:**
```html
<nav><img src="logo.svg" style="height: 24px" /></nav>
<section class="hero">
  <h1>Supercharge your workflow with AI</h1>
</section>
```

**Right:**
```html
<section class="hero">
  <!-- Brand IS the hero -->
  <h1 class="brand-wordmark">Kaleido</h1>
  <p class="hero-supporting">A new way to see color.</p>
</section>
```

```css
.brand-wordmark {
  font-family: var(--font-display);
  font-size: clamp(5rem, 18vw, 22rem); /* Massive */
  font-weight: 900;
  line-height: 0.85;
  letter-spacing: -0.05em;
  margin-bottom: 2rem;
}
.hero-supporting {
  font-size: var(--text-lg);
  max-width: 40ch;
  color: var(--color-text-secondary);
}
```

**When to apply:** Homepage, landing pages, brand sites, portfolios. NOT app dashboards or internal tools.

---

## Edge-to-Edge Visual Plane

Heroes should feel like a composed image, not a centered rectangle on a page.

**Inset hero (timid, AI-default):**
```css
.hero {
  max-width: 1200px;
  margin: 4rem auto;
  padding: 4rem;
  border-radius: 16px;
  background: linear-gradient(...); /* Contained gradient */
}
```

**Edge-to-edge hero (composed):**
```css
.hero {
  width: 100%;
  min-height: 100svh;
  padding: 0; /* No default padding */
  display: grid;
  grid-template-rows: auto 1fr auto;
}
.hero__nav { padding: 2rem 3rem; }
.hero__content { padding: 0 3rem; align-self: center; }
.hero__footer { padding: 2rem 3rem; }
/* Background reaches every edge. No padding moat. */
```

Even when the hero has internal padding, the *visual treatment* (color, image, gradient, pattern) should reach the viewport edges.

---

## Section-as-Unit Rule

Each section after the hero gets ONE purpose.

**Wrong — kitchen-sink section:**
```
Section: "Why choose us"
  - Headline
  - Subheadline
  - 3 feature cards with icons
  - Stat strip
  - Customer quote
  - CTA button
  - Comparison table
```

**Right — focused section:**
```
Section: "A complete rethinking of tasks"
  - One headline (large, editorial)
  - One supporting sentence (max 20 words)
  - One visual element (image, animation, or diagram)
```

Then the next section gets ONE different thing. Then the next. Sections should read like chapters, not info-dumps.

### The One-Purpose Test
Ask of every section: *What single thing do I want the reader to take away?*
- If the answer has "and" in it, split into two sections.
- If there's no clear answer, delete the section.

---

## First Viewport Composition Patterns

### 1. Typographic Dominance
The headline or wordmark IS the composition. Type at massive scale (clamp(5rem, 18vw, 20rem)).
```css
.hero h1 {
  font-size: clamp(5rem, 18vw, 22rem);
  font-weight: 900;
  line-height: 0.85;
  letter-spacing: -0.05em;
}
```

### 2. Asymmetric Image + Type
```css
.hero {
  display: grid;
  grid-template-columns: 40% 60%; /* Or other asymmetric ratio */
  gap: 0;
  min-height: 100svh;
}
.hero__image {
  background-size: cover;
  background-position: center;
}
.hero__content {
  padding: 4rem 3rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
```

### 3. Full-Bleed Media with Overlay Type
```css
.hero {
  position: relative;
  min-height: 100svh;
  background: url('cover.jpg') center/cover;
}
.hero__content {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: flex-end;
  padding: 4rem;
  background: linear-gradient(0deg, rgba(0,0,0,0.6) 20%, transparent 60%);
  color: white;
}
```

### 4. Editorial Grid (Magazine Cover)
```css
.hero {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  grid-template-rows: repeat(6, minmax(80px, auto));
  gap: 1rem;
  min-height: 100svh;
  padding: 2rem;
}
.hero__title { grid-column: 1 / 8; grid-row: 2 / 5; font-size: clamp(4rem, 10vw, 10rem); }
.hero__image { grid-column: 7 / 13; grid-row: 1 / 6; }
.hero__meta { grid-column: 1 / 4; grid-row: 6; }
```

### 5. Orchestrated Reveal
One well-timed page-load animation (staggered entry of composition elements) beats scattered micro-interactions throughout. See [animation-principles.md](../motion/animation-principles.md) for the orchestration pattern.

---

## Anti-Patterns

- **"Headline + subhead + CTA button + trusted-by-logos"** pattern — instantly reads as AI-generated.
- **Inset hero image** with equal margins — timid, not composed.
- **Pill cluster floating in the hero** — "AI-powered" · "Fast" · "Secure" tags cluttering the composition.
- **Centered hero content with stock layout** — nothing wrong with centered, but if every hero on every AI site is centered, commit to asymmetry.
- **Multiple CTAs in the hero** — one primary action. If there are two, the hierarchy is wrong.
- **Brand relegated to 24px logo in nav** on a brand-first marketing page.
- **Hero that doesn't extend to viewport edges** — breaks composition feel.
- **Sections that do six things at once** — one purpose per section.

---

## Accessibility Notes

- Massive typography still needs to meet contrast requirements
- `svh` instead of `vh` for heights (accounts for mobile browser chrome)
- Hero motion must respect `prefers-reduced-motion`
- Full-bleed images need appropriate alt text
- Text over images needs `text-shadow` or gradient overlay for legibility (WCAG 1.4.3)

---

## Related Skills

- [Aesthetic Direction](aesthetic-direction.md) — commitment shapes the hero composition
- [Differentiation](differentiation.md) — the hero is where the "one unforgettable thing" often lives
- [Visual Hierarchy](../core/visual-hierarchy.md) — hero hierarchy principles
- [Animation Principles](../motion/animation-principles.md) — orchestrated page-load reveal
- [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) — specific hero clichés to avoid

---

## Checklist

- [ ] The hero reads as a composition, not a form of UI blocks
- [ ] Brand has hero-grade treatment on brand pages (not relegated to nav)
- [ ] Hero extends edge-to-edge (no inset margin moat)
- [ ] Each below-hero section has one purpose, one headline, one sentence
- [ ] No "headline + subhead + CTA + trusted-by" default pattern
- [ ] One primary action (not two competing CTAs)
- [ ] Typography scales to the composition (not capped at a safe 48px)
- [ ] Page-load motion is orchestrated, not scattered
- [ ] One-purpose test passes for every section
