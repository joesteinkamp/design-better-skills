---
name: color-systems
description: Color theory, palette construction, dark mode architecture, semantic tokens, and theme systems for distinctive, accessible interfaces.
category: core
related:
  - skills/core/visual-hierarchy.md
  - skills/core/typography.md
  - skills/systems/design-tokens.md
  - skills/accessibility/visual-accessibility.md
platforms: both
---

# Color Systems

> Color communicates before text does. A warm amber palette says "premium and inviting" before a single word is read. A cool blue-gray says "professional and trustworthy." Color is the fastest emotional signal in your interface — and also the easiest to get wrong. Build systems, not one-off palettes.

## Principles

1. **Build palettes from HSL, not hex.** HSL (Hue, Saturation, Lightness) lets you create predictable tint/shade scales and reason about color relationships. Hex is for machines; HSL is for designers.

2. **Semantic colors over literal colors.** Use `--color-danger` not `--color-red`. When you rebrand, semantic tokens change in one place. Literal tokens break everywhere.

3. **Bold, committed palettes outperform safe, neutral ones.** Blue-and-gray is the visual equivalent of silence. A distinctive palette is the easiest way to make an interface memorable.

4. **Dark mode is a re-mapping, not an inversion.** Inverting colors produces garish results. Dark mode requires intentional re-mapping of every semantic token — surfaces get lighter as they elevate, text goes to off-white, and saturated colors get desaturated.

5. **Limit your palette, maximize your impact.** One dominant color with sharp accents creates stronger visual identity than five equally-distributed hues. Restraint in color = clarity in communication.

---

## Patterns

### 1. Palette Construction (HSL-Based)

Start with a single brand hue and generate a full tint/shade scale by varying saturation and lightness.

**Technique:** Keep the hue constant, decrease saturation and increase lightness for tints, increase saturation and decrease lightness for shades.

```css
:root {
  /* Brand: Indigo
     Hue: 245, Base saturation: 58%, Base lightness: 51% */
  --indigo-50:  hsl(245, 80%, 97%);
  --indigo-100: hsl(245, 72%, 93%);
  --indigo-200: hsl(245, 65%, 85%);
  --indigo-300: hsl(245, 60%, 74%);
  --indigo-400: hsl(245, 58%, 63%);
  --indigo-500: hsl(245, 58%, 51%);  /* Base */
  --indigo-600: hsl(245, 60%, 43%);
  --indigo-700: hsl(245, 62%, 35%);
  --indigo-800: hsl(245, 58%, 27%);
  --indigo-900: hsl(245, 52%, 20%);
  --indigo-950: hsl(245, 48%, 13%);

  /* Neutral Gray with warm tint (not pure gray — tinted grays feel more natural) */
  --gray-50:  hsl(220, 20%, 98%);
  --gray-100: hsl(220, 16%, 95%);
  --gray-200: hsl(220, 14%, 89%);
  --gray-300: hsl(220, 12%, 78%);
  --gray-400: hsl(220, 10%, 62%);
  --gray-500: hsl(220, 8%, 46%);
  --gray-600: hsl(220, 10%, 36%);
  --gray-700: hsl(220, 12%, 27%);
  --gray-800: hsl(220, 14%, 18%);
  --gray-900: hsl(220, 16%, 12%);
  --gray-950: hsl(220, 18%, 7%);
}
```

**Why tinted grays?** Pure gray (`hsl(0, 0%, X%)`) feels cold and artificial. Adding 10-20% saturation of your brand hue creates warmer, more cohesive neutrals.

### 2. Semantic Color Tokens

Three tiers: global (raw values), semantic (meanings), component (specific usage).

```css
:root {
  /* ── Tier 1: Global tokens (raw palette) ── */
  /* (See palette above for indigo-* and gray-*) */

  /* ── Tier 2: Semantic tokens (light theme) ── */
  
  /* Backgrounds & surfaces */
  --color-bg-page:         var(--gray-50);
  --color-bg-surface:      #ffffff;
  --color-bg-surface-raised: var(--gray-100);
  --color-bg-overlay:      rgba(0, 0, 0, 0.5);

  /* Text */
  --color-text-primary:    var(--gray-900);
  --color-text-secondary:  var(--gray-600);
  --color-text-tertiary:   var(--gray-400);
  --color-text-inverse:    #ffffff;
  --color-text-link:       var(--indigo-600);

  /* Borders */
  --color-border:          var(--gray-200);
  --color-border-strong:   var(--gray-300);
  --color-border-focus:    var(--indigo-500);

  /* Interactive / Accent */
  --color-accent:          var(--indigo-500);
  --color-accent-hover:    var(--indigo-600);
  --color-accent-active:   var(--indigo-700);
  --color-accent-subtle:   var(--indigo-50);

  /* Status */
  --color-success:         hsl(152, 60%, 40%);
  --color-success-subtle:  hsl(152, 60%, 95%);
  --color-warning:         hsl(38, 95%, 50%);
  --color-warning-subtle:  hsl(38, 95%, 95%);
  --color-danger:          hsl(0, 72%, 51%);
  --color-danger-subtle:   hsl(0, 72%, 96%);
  --color-info:            hsl(205, 75%, 48%);
  --color-info-subtle:     hsl(205, 75%, 95%);
}
```

```css
  /* ── Tier 3: Component tokens ── */
:root {
  --btn-primary-bg:        var(--color-accent);
  --btn-primary-bg-hover:  var(--color-accent-hover);
  --btn-primary-text:      var(--color-text-inverse);

  --card-bg:               var(--color-bg-surface);
  --card-border:           var(--color-border);

  --input-border:          var(--color-border);
  --input-border-focus:    var(--color-border-focus);
  --input-bg:              var(--color-bg-surface);

  --nav-bg:                var(--color-bg-surface);
  --nav-text:              var(--color-text-secondary);
  --nav-text-active:       var(--color-text-primary);
}
```

### 3. Surface & Background Layering

Create visual depth through subtle shade differences, not just shadows.

```css
/* Surface elevation system: each level slightly different */
:root {
  --surface-base:      var(--gray-50);      /* Page background */
  --surface-1:         #ffffff;              /* Cards, panels */
  --surface-2:         var(--gray-100);      /* Nested elements, wells */
  --surface-3:         var(--gray-200);      /* Dropdowns, popovers */
  --surface-overlay:   rgba(0, 0, 0, 0.5);  /* Modal backdrop */
}
```

```html
<div class="page" style="background: var(--surface-base);">
  <div class="card" style="background: var(--surface-1);">
    <div class="card-header">Main Content</div>
    <div class="card-well" style="background: var(--surface-2);">
      <p>Nested content sits in a well</p>
      <div class="dropdown" style="background: var(--surface-3);">
        Dropdown floats above
      </div>
    </div>
  </div>
</div>
```

```css
.card {
  background: var(--surface-1);
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
  padding: 1.5rem;
}
.card-well {
  background: var(--surface-2);
  border-radius: 0.5rem;
  padding: 1rem;
  margin-top: 1rem;
}
.dropdown {
  background: var(--surface-3);
  border: 1px solid var(--color-border-strong);
  border-radius: 0.5rem;
  padding: 0.5rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}
```

### 4. Dark Mode Architecture

Dark mode is NOT inverting colors. It requires deliberate re-mapping.

**Key rules:**
- Background: dark gray, not pure black (easier on eyes)
- Surfaces get LIGHTER as they elevate (opposite of light mode)
- Text: off-white, not pure white (reduce glare)
- Saturated colors need desaturation (bright colors on dark bg feel harsh)
- Shadows become near-invisible; rely on surface shade differences instead

```css
/* Light theme (default) */
:root {
  --color-bg-page:        var(--gray-50);
  --color-bg-surface:     #ffffff;
  --color-bg-surface-raised: var(--gray-100);
  --color-text-primary:   var(--gray-900);
  --color-text-secondary: var(--gray-600);
  --color-text-tertiary:  var(--gray-400);
  --color-accent:         hsl(245, 58%, 51%);
  --color-border:         var(--gray-200);
  --shadow-sm:            0 1px 3px rgba(0,0,0,0.08);
  --shadow-md:            0 4px 12px rgba(0,0,0,0.1);
}

/* Dark theme */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg-page:        hsl(220, 18%, 8%);
    --color-bg-surface:     hsl(220, 16%, 12%);   /* Slightly lighter */
    --color-bg-surface-raised: hsl(220, 14%, 16%); /* Even lighter (elevates) */
    --color-text-primary:   hsl(220, 12%, 93%);    /* Off-white, not #fff */
    --color-text-secondary: hsl(220, 10%, 62%);
    --color-text-tertiary:  hsl(220, 8%, 42%);
    --color-accent:         hsl(245, 50%, 65%);    /* Desaturated, lighter */
    --color-border:         hsl(220, 12%, 20%);
    --shadow-sm:            0 1px 3px rgba(0,0,0,0.3);  /* Heavier shadows */
    --shadow-md:            0 4px 12px rgba(0,0,0,0.4);
  }
}
```

**Manual toggle with `data-theme`:**
```css
[data-theme="dark"] {
  --color-bg-page: hsl(220, 18%, 8%);
  --color-bg-surface: hsl(220, 16%, 12%);
  /* ... same dark token overrides as above ... */
}
```

```html
<html data-theme="light">
<!-- Toggle with JS: document.documentElement.dataset.theme = 'dark'; -->
```

```javascript
// Theme toggle with system preference detection
function getThemePreference() {
  const stored = localStorage.getItem('theme');
  if (stored) return stored;
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
}

function setTheme(theme) {
  document.documentElement.dataset.theme = theme;
  localStorage.setItem('theme', theme);
}

// Initialize
setTheme(getThemePreference());

// Listen for system preference changes
window.matchMedia('(prefers-color-scheme: dark)')
  .addEventListener('change', (e) => {
    if (!localStorage.getItem('theme')) {
      setTheme(e.matches ? 'dark' : 'light');
    }
  });
```

### 5. Accent & Status Colors

```css
:root {
  /* Primary accent — the brand color, used sparingly for maximum impact */
  --color-accent:         hsl(245, 58%, 51%);
  --color-accent-hover:   hsl(245, 60%, 43%);
  --color-accent-active:  hsl(245, 62%, 35%);
  --color-accent-subtle:  hsl(245, 80%, 97%);   /* Tinted background */
  --color-accent-text:    hsl(245, 60%, 43%);    /* Text on light bg */

  /* Status colors — universally understood */
  --color-success:         hsl(152, 60%, 36%);
  --color-success-bg:      hsl(152, 60%, 95%);
  --color-success-border:  hsl(152, 50%, 80%);
  --color-success-text:    hsl(152, 60%, 28%);

  --color-warning:         hsl(38, 92%, 50%);
  --color-warning-bg:      hsl(38, 92%, 95%);
  --color-warning-border:  hsl(38, 80%, 78%);
  --color-warning-text:    hsl(28, 80%, 30%);

  --color-danger:          hsl(0, 72%, 51%);
  --color-danger-bg:       hsl(0, 72%, 96%);
  --color-danger-border:   hsl(0, 60%, 82%);
  --color-danger-text:     hsl(0, 72%, 38%);

  --color-info:            hsl(205, 75%, 48%);
  --color-info-bg:         hsl(205, 75%, 95%);
  --color-info-border:     hsl(205, 60%, 80%);
  --color-info-text:       hsl(205, 75%, 32%);
}
```

**Status alert usage:**
```html
<div class="alert alert--success">
  <svg class="alert__icon"><!-- checkmark icon --></svg>
  <p>Changes saved successfully.</p>
</div>
```

```css
.alert {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 1rem 1.25rem;
  border-radius: 0.5rem;
  border: 1px solid;
  font-size: 0.875rem;
}
.alert--success {
  background: var(--color-success-bg);
  border-color: var(--color-success-border);
  color: var(--color-success-text);
}
.alert--warning {
  background: var(--color-warning-bg);
  border-color: var(--color-warning-border);
  color: var(--color-warning-text);
}
.alert--danger {
  background: var(--color-danger-bg);
  border-color: var(--color-danger-border);
  color: var(--color-danger-text);
}
```

### 6. Color Contrast

WCAG AA minimums:
- **4.5:1** for normal text (under 18px, or under 14px bold)
- **3:1** for large text (18px+, or 14px+ bold) and UI elements (borders, icons)

```css
/* High-contrast pairings — all pass WCAG AA */

/* Light theme */
--text-on-white:        hsl(220, 16%, 12%);  /* ~15:1 on white */
--secondary-on-white:   hsl(220, 10%, 36%);  /* ~7.5:1 on white */
--accent-on-white:      hsl(245, 60%, 43%);  /* ~5.8:1 on white — passes AA */

/* Dark theme */
--text-on-dark:         hsl(220, 12%, 93%);  /* ~14:1 on hsl(220,18%,8%) */
--secondary-on-dark:    hsl(220, 10%, 62%);  /* ~5.2:1 on dark bg */
--accent-on-dark:       hsl(245, 50%, 72%);  /* ~5.0:1 on dark bg */

/* On accent backgrounds */
--text-on-accent:       #ffffff;             /* Check: white on your accent must be ≥4.5:1 */
```

**Quick contrast check approach:**
```javascript
// Relative luminance calculation for contrast ratio
function getLuminance(r, g, b) {
  const [rs, gs, bs] = [r, g, b].map(c => {
    c = c / 255;
    return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
  });
  return 0.2126 * rs + 0.7152 * gs + 0.0722 * bs;
}

function getContrastRatio(l1, l2) {
  const lighter = Math.max(l1, l2);
  const darker = Math.min(l1, l2);
  return (lighter + 0.05) / (darker + 0.05);
}
```

### 7. Distinctive Palettes

Stop using blue-and-gray. Here are opinionated, memorable palettes:

```css
/* Warm Earth — for wellness, food, sustainability */
:root[data-palette="earth"] {
  --color-accent:     hsl(28, 80%, 52%);    /* Burnt orange */
  --color-bg-page:    hsl(35, 30%, 96%);    /* Warm cream */
  --color-bg-surface: hsl(35, 20%, 99%);
  --color-text-primary: hsl(20, 20%, 18%);  /* Warm dark brown */
  --color-text-secondary: hsl(20, 12%, 42%);
  --color-border:     hsl(30, 18%, 88%);
}

/* Jewel Tones — for luxury, premium, fashion */
:root[data-palette="jewel"] {
  --color-accent:     hsl(340, 65%, 47%);   /* Ruby */
  --color-bg-page:    hsl(280, 8%, 8%);     /* Deep plum-black */
  --color-bg-surface: hsl(280, 6%, 14%);
  --color-text-primary: hsl(40, 30%, 90%);  /* Warm off-white */
  --color-text-secondary: hsl(280, 8%, 58%);
  --color-border:     hsl(280, 8%, 22%);
}

/* Ocean Monochrome — for tech, SaaS, dashboards */
:root[data-palette="ocean"] {
  --color-accent:     hsl(190, 85%, 42%);   /* Teal-cyan */
  --color-bg-page:    hsl(200, 25%, 97%);   /* Cool light */
  --color-bg-surface: #ffffff;
  --color-text-primary: hsl(200, 30%, 12%); /* Deep navy */
  --color-text-secondary: hsl(200, 15%, 42%);
  --color-border:     hsl(200, 18%, 88%);
}

/* Forest — for outdoors, sustainability, organic */
:root[data-palette="forest"] {
  --color-accent:     hsl(152, 55%, 38%);   /* Deep emerald */
  --color-bg-page:    hsl(90, 15%, 96%);    /* Slight green tint */
  --color-bg-surface: hsl(90, 8%, 99%);
  --color-text-primary: hsl(150, 20%, 14%); /* Dark forest */
  --color-text-secondary: hsl(150, 10%, 40%);
  --color-border:     hsl(120, 10%, 88%);
}

/* Sunset Vibrant — for creative, social, entertainment */
:root[data-palette="sunset"] {
  --color-accent:     hsl(350, 80%, 55%);   /* Coral-red */
  --color-bg-page:    hsl(35, 40%, 97%);    /* Warm peach */
  --color-bg-surface: #ffffff;
  --color-text-primary: hsl(350, 25%, 15%);
  --color-text-secondary: hsl(350, 10%, 42%);
  --color-border:     hsl(20, 20%, 88%);
}

/* Ink & Paper — for editorial, minimal, focused reading */
:root[data-palette="ink"] {
  --color-accent:     hsl(0, 0%, 15%);      /* Near-black accent */
  --color-bg-page:    hsl(45, 20%, 95%);    /* Parchment */
  --color-bg-surface: hsl(45, 15%, 98%);
  --color-text-primary: hsl(0, 0%, 10%);    /* Deep ink */
  --color-text-secondary: hsl(0, 0%, 38%);
  --color-border:     hsl(45, 10%, 85%);
}
```

---

## Anti-Patterns

**Color blacklist:** purple-to-blue gradients on white, generic "SaaS blue" accent without reason, rainbow conic gradients, iridescent/holographic backgrounds, pastel purple-pink-blue wellness-app combos. See [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) for the full list.

**Prefer:** dominant color with sharp, restrained accents over evenly-distributed palettes. A single committed accent applied sparingly outperforms a safe 5-color palette.

### The Purple Gradient
Purple-to-blue gradient backgrounds are the most identifiable AI-generated aesthetic cliche. If you see one, redesign immediately.

### Pure Black Text on White
`#000000` on `#ffffff` is maximum contrast (21:1) but feels harsh. Use a dark gray — `hsl(220, 16%, 12%)` reads better and feels more refined.

### Too Many Colors
Five accent colors competing for attention. Limit to one primary accent, one or two status colors, and neutrals.

### Color as the Only Signal
Using red for errors but no icon, no text change, no border change. Users with color blindness miss the signal entirely. Always pair color with shape, text, or icons.

### Inconsistent Opacity
Using `opacity: 0.7` in some places, `opacity: 0.5` in others, and specific lighter hex values elsewhere. Pick one approach (semantic color tokens are the answer).

### Hard-Coded Colors
CSS with `color: #3b82f6` scattered throughout instead of `color: var(--color-accent)`. Makes theming, dark mode, and rebranding impossible.

---

## Platform Considerations

### Web
- CSS custom properties are the foundation — define all colors as variables
- `prefers-color-scheme` media query detects system dark mode
- `color-scheme: light dark` meta tag tells the browser to style scrollbars and form controls
- `oklch()` and `oklab()` are modern color spaces with better perceptual uniformity than HSL

```html
<meta name="color-scheme" content="light dark">
```

### iOS
- System colors (`UIColor.systemRed`, `.label`, `.systemBackground`) automatically adapt to light/dark/high-contrast modes
- Tint color propagates through view hierarchy — set once, apply everywhere
- Dynamic colors can be created for custom light/dark pairs
- Always test in Increased Contrast accessibility mode

### Android
- Material You / Dynamic Color extracts palette from user's wallpaper
- `MaterialTheme.colorScheme` provides semantic color roles
- Theme overlays allow per-screen color customization
- `isSystemInDarkTheme()` detects dark mode in Compose

### Cross-Platform
- Define a shared palette with platform-specific mapping
- System status colors (success, warning, error) should use platform conventions for the base hue but can match your brand's saturation/lightness
- Test on both platforms in both light and dark modes

---

## Accessibility Notes

- **Never rely on color alone** to convey information. Pair with icons, text, patterns, or borders.
- **Test with color blindness simulators:** protanopia (red-blind), deuteranopia (green-blind), tritanopia (blue-blind).
- **All text must meet WCAG AA contrast:** 4.5:1 for normal text, 3:1 for large text.
- **UI elements** (icons, borders, focus rings) need 3:1 contrast against adjacent colors.
- **Don't use red/green as the only differentiator** — this affects ~8% of men. Use red/blue, or pair with icons.
- **Test in high contrast mode** (Windows) and Increased Contrast (iOS/macOS) settings.

---

## Related Skills

- [Visual Hierarchy](visual-hierarchy.md) — color contrast levels create visual layering
- [Typography](typography.md) — text color tokens work with the typographic hierarchy
- [Design Tokens](../systems/design-tokens.md) — color tokens are part of the broader token architecture
- [Visual Accessibility](../accessibility/visual-accessibility.md) — contrast requirements and color blindness considerations
- [Design Thinking](design-thinking.md) — palette choice flows from aesthetic direction

---

## Checklist

- [ ] Palette built from HSL (not random hex values)
- [ ] Semantic token layer exists between raw palette and components
- [ ] Dark mode is intentionally mapped (not inverted)
- [ ] Neutral grays are tinted with brand hue
- [ ] All text passes WCAG AA contrast (4.5:1 normal, 3:1 large)
- [ ] Status colors (success/warning/danger/info) are defined with bg/border/text variants
- [ ] Color is never the sole indicator of meaning
- [ ] Accent color is used sparingly for maximum impact
- [ ] Theme toggle works with both manual selection and system preference
- [ ] Palette tested with color blindness simulators
