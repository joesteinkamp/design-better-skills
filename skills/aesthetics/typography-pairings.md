---
name: typography-pairings
description: Aesthetic-specific font palettes with anti-convergence rules. Opinionated pairings that avoid LLM-default fonts like Inter and Space Grotesk.
category: aesthetics
related:
  - skills/aesthetics/aesthetic-direction.md
  - skills/core/typography.md
  - skills/quality/ai-slop-anti-patterns.md
platforms: web
---

# Typography Pairings

> Every aesthetic has a typographic signature. This skill maps aesthetic directions to specific font pairings with strong opinions. It also enforces anti-convergence: LLMs default to Inter, Roboto, and Space Grotesk — these are blacklisted here. Pick from the curated pairings instead.

## Principles

1. **No defaults. No Inter, no Roboto, no Arial, no Space Grotesk.** These fonts are invisible and universally recognizable as "the AI chose for me."
2. **Pair by contrast, not similarity.** Distinctive display + refined body. Same tone across both kills the pair.
3. **Extreme weight contrast wins.** Ultra-thin next to black weight. Avoid the safe "all medium" trap.
4. **Extreme size contrast wins.** If your headline is 1.5x your body, that's not contrast. 3x minimum. Often 6-10x.
5. **One distinctive face per design.** The display font should be the unique one. Body should support, not compete.

---

## Anti-Convergence Clause

If you find yourself reaching for these, STOP and choose from the curated pairings below:

- ❌ **Inter** (anywhere, especially as primary)
- ❌ **Roboto** (Android default, bland)
- ❌ **Arial / Helvetica as default** ("I didn't pick")
- ❌ **Space Grotesk** (the LLM-picks-distinctive default)
- ❌ **Montserrat** (2015 startup exhaustion)
- ❌ **Lato / Open Sans / Source Sans Pro** (generic webfont era)
- ❌ **Poppins as default** (overused geometric sans)

Use them only if the user explicitly asks for them or the product legitimately requires them (e.g., matching existing brand guidelines).

---

## Pairings by Aesthetic

### Brutally Minimal
```css
--font-display: 'Söhne', 'Neue Haas Grotesk', 'Inter Tight', sans-serif;
--font-body: 'Söhne', system-ui, sans-serif;
/* Or: */
--font-display: 'GT America Mono', monospace;
--font-body: 'GT America', sans-serif;
```
**Character:** One typeface, two weights. Relentless commitment to a single face.

### Editorial / Magazine
```css
--font-display: 'Fraunces', 'GT Sectra', 'Tiempos Headline', serif;
--font-body: 'Söhne', 'GT America', 'Inter Text', sans-serif;
/* Or swap: */
--font-display: 'Lyon Display', serif;
--font-body: 'Söhne Breit', sans-serif;
```
**Character:** Distinctive display serif paired with clean sans body. Huge headlines, 3x+ the body size.

### Maximalist / Dense
```css
--font-display: 'Syne', 'Cabinet Grotesk', 'Bricolage Grotesque', sans-serif;
--font-body: 'General Sans', 'Satoshi', sans-serif;
--font-accent: 'Obviously', 'Migra', serif; /* Tension font */
```
**Character:** Multiple typefaces in productive tension. Weight and size extremes.

### Retro-Futuristic
```css
--font-display: 'Berkeley Mono', 'JetBrains Mono', 'Space Mono', monospace;
--font-body: 'IBM Plex Mono', 'Cascadia Mono', monospace;
/* Or mono + brutalist sans: */
--font-display: 'Blender Pro', 'Eurostile', sans-serif;
--font-body: 'IBM Plex Mono', monospace;
```
**Character:** Monospace everywhere, or brutalist geometric + mono pair.

### Luxury / Refined
```css
--font-display: 'Saol Display', 'GT Alpina', 'Lyon Display', serif;
--font-body: 'Söhne', 'Neue Haas Grotesk', sans-serif;
/* Or more romantic: */
--font-display: 'Cormorant Garamond', 'Canela', 'Playfair Display', serif;
--font-body: 'Jost', 'Cormorant Infant', sans-serif;
```
**Character:** Thin serif at large size, restrained sans for body. Generous letter-spacing on display.

### Playful / Toy-Like
```css
--font-display: 'Bricolage Grotesque', 'Recoleta', 'Obviously', sans-serif;
--font-body: 'Instrument Sans', 'Plus Jakarta Sans', sans-serif;
/* Or chunkier: */
--font-display: 'Cooper BT', 'Recoleta Black', 'Hobeaux', serif;
--font-body: 'DM Sans', sans-serif;
```
**Character:** Rounded, warm, chunky weights. Friendly but not infantile.

### Geometric / Art Deco
```css
--font-display: 'Poiret One', 'Italiana', 'Limelight', serif;
--font-body: 'Futura PT', 'Avenir Next', sans-serif;
/* Or more architectural: */
--font-display: 'GT Sectra Display', serif;
--font-body: 'Neue Haas Grotesk', sans-serif;
```
**Character:** Elegant geometric display, architectural body.

### Brutalist / Raw
```css
--font-display: 'Times New Roman', serif; /* Deliberately default */
--font-body: system-ui, sans-serif;
/* Or: */
--font-display: 'Courier New', monospace;
--font-body: 'Helvetica', 'Arial', sans-serif;
```
**Character:** System fonts as aesthetic statement. Embrace the default look.

### Industrial / Utilitarian
```css
--font-display: 'IBM Plex Sans', 'Inter Tight', sans-serif;
--font-body: 'IBM Plex Sans', 'Söhne', sans-serif;
--font-mono: 'IBM Plex Mono', 'Berkeley Mono', monospace;
```
**Character:** Small, tight, information-dense. Monospace for numbers always.

### Glassmorphic / Depth
```css
--font-display: 'SF Pro Display', 'Inter Display', 'Söhne Breit', sans-serif;
--font-body: 'SF Pro Text', 'GT Walsheim', sans-serif;
```
**Character:** Clean, modern, slightly rounded. Works with translucent surfaces.

### Soft / Pastel
```css
--font-display: 'DM Serif Display', 'Recoleta', serif;
--font-body: 'Nunito', 'Quicksand', sans-serif;
```
**Character:** Warm serif, soft sans body. Approachable.

### Organic / Natural
```css
--font-display: 'Fraunces', 'Caslon', 'Söhne Breit', serif;
--font-body: 'DM Sans', 'Söhne', sans-serif;
/* Or more rustic: */
--font-display: 'Recoleta', 'Reckless', serif;
--font-body: 'Söhne Kräftig', sans-serif;
```
**Character:** Warm, handcrafted feel without being sloppy.

---

## Extreme Weight Contrast

Safe pairings use medium + bold. Distinctive designs use 100 + 900.

```css
/* Safe (AI default) */
.headline { font-weight: 600; }
.body { font-weight: 400; }

/* Distinctive */
.headline { font-weight: 900; letter-spacing: -0.04em; }
.body { font-weight: 300; }

/* Or inverted */
.headline { font-weight: 100; letter-spacing: -0.02em; }
.body { font-weight: 500; }
```

Variable fonts make this free — use weight extremes to create tension.

---

## Extreme Size Contrast

LLMs default to conservative scale ratios (1.25 Major Third). For distinctive design, use much bigger jumps.

```css
/* Safe scale (every level 1.25x) */
h1: 2.5rem
h2: 2rem
h3: 1.5rem
body: 1rem

/* Distinctive scale */
h1: clamp(5rem, 12vw, 12rem)    /* Hero: 5-12x body */
h2: 3rem                         /* 3x body */
h3: 1.25rem                      /* Subtle, just slightly larger */
body: 1rem

/* Or editorial extreme */
hero: 18rem                      /* Magazine cover scale */
h1: 2rem
body: 0.9375rem                  /* Even smaller body to amplify hero */
```

**Rule:** If the hero headline is less than 3x the body text, it's not a hero — it's a heading.

---

## Loading Strategy Per Aesthetic

### Brand fonts (must load reliably)
```html
<link rel="preload" href="/fonts/Fraunces-Variable.woff2" as="font" type="font/woff2" crossorigin>
```

```css
@font-face {
  font-family: 'Fraunces';
  src: url('/fonts/Fraunces-Variable.woff2') format('woff2-variations');
  font-weight: 100 900;
  font-display: swap;
}
```

### System-fallback stacks (match metrics)
```css
/* Serif fallback */
--font-display-fallback: Georgia, 'Times New Roman', serif;

/* Sans fallback */
--font-body-fallback: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Mono fallback */
--font-mono-fallback: 'SF Mono', Consolas, 'Courier New', monospace;
```

---

## Anti-Patterns

- **Three-font salad** — display + body + decorative + script = chaos. Maximum 2-3 faces.
- **Same-tone pairing** — two similar sans-serifs fight rather than contrast.
- **Weight conservatism** — using only 400/600 when 100/900 is an option.
- **Size conservatism** — 48px "hero" headline. That's not a hero.
- **Inter for everything "modern"** — the surest sign of AI default.
- **Space Grotesk whenever asked for "distinctive"** — LLMs converge on this; pick something else.

---

## Related Skills

- [Aesthetic Direction](aesthetic-direction.md) — choose the aesthetic first, then the typography
- [Typography (core)](../core/typography.md) — technical typography fundamentals
- [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) — the broader blacklist
- [Hero & First Viewport](hero-and-first-viewport.md) — typography at hero scale

---

## Checklist

- [ ] No blacklisted fonts (Inter, Roboto, Space Grotesk, etc.)
- [ ] Display + body pair chosen from an aesthetic-specific palette
- [ ] Weight contrast is extreme (not all-medium)
- [ ] Hero size is at least 3x body text
- [ ] Font files are preloaded and use font-display: swap
- [ ] Fallback stack matches metrics of brand font
- [ ] Maximum 3 font families total
