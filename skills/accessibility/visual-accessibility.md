---
name: visual-accessibility
description: Color contrast, color blindness, reduced motion, zoom support, and high contrast mode patterns.
category: accessibility
related:
  - skills/core/color-systems.md
  - skills/core/typography.md
  - skills/motion/animation-principles.md
  - skills/accessibility/accessibility-foundations.md
platforms: both
---

# Visual Accessibility

> One in twelve men has color blindness. Millions of users need larger text. Many people experience vestibular disorders triggered by motion. Visual accessibility ensures your interface works for everyone, not just people with perfect 20/20 vision and high-end displays.

## Principles

1. **Never rely on color alone.** Always pair color with text, icons, or patterns. A red border is invisible to someone with protanopia.
2. **Meet WCAG AA contrast minimums.** 4.5:1 for normal text, 3:1 for large text and UI elements. No exceptions.
3. **Respect user preferences.** `prefers-reduced-motion`, `prefers-contrast`, `prefers-color-scheme` are the user telling you what they need.
4. **Design for 200% zoom.** If your layout breaks when zoomed, you've excluded users with low vision.

---

## Patterns

### Color Contrast

**WCAG AA requirements:**
| Element | Minimum ratio |
|---------|:---:|
| Normal text (< 18px, or < 14px bold) | 4.5:1 |
| Large text (≥ 18px, or ≥ 14px bold) | 3:1 |
| UI elements (borders, icons, focus rings) | 3:1 |
| Non-text contrast (charts, graphs) | 3:1 |

```css
/* Good contrast pairings */
.text-on-white  { color: hsl(220, 16%, 22%); }  /* ~11:1 */
.subtle-on-white { color: hsl(220, 10%, 40%); } /* ~5.7:1 — passes AA */
.accent-on-white { color: hsl(245, 55%, 42%); } /* ~5.5:1 — passes AA */

/* Dangerous pairings (often fail) */
.light-gray-on-white { color: hsl(0, 0%, 62%); } /* ~3.4:1 — FAILS for normal text */
.placeholder { color: hsl(0, 0%, 70%); }           /* ~2.6:1 — FAILS */
```

### Color Blindness

~8% of men, ~0.5% of women have some form of color vision deficiency.

**Rules:**
- Red/green together: use red/blue instead, or add icons/patterns
- Status indicators: always use icon + color, never color alone
- Charts: use patterns, labels, or distinct shapes alongside color

```html
<!-- Bad: color is the only differentiator -->
<span style="color: green">Passing</span>
<span style="color: red">Failing</span>

<!-- Good: icon + text + color -->
<span class="status-success">
  <svg aria-hidden="true"><use href="#icon-check" /></svg>
  Passing
</span>
<span class="status-danger">
  <svg aria-hidden="true"><use href="#icon-x" /></svg>
  Failing
</span>
```

### Reduced Motion

```css
/* Respect user's motion preferences */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Better: design reduced-motion as a first-class experience */
.card {
  transition: box-shadow 200ms ease;
}
@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none; /* No motion, instant state change */
  }
}

/* For essential animations (progress bars), reduce rather than remove */
@media (prefers-reduced-motion: reduce) {
  .progress-bar {
    transition-duration: 0ms; /* Instant, no animation */
  }
  /* Keep the progress bar functional, just don't animate it */
}
```

### High Contrast Mode

```css
/* prefers-contrast: more — user wants higher contrast */
@media (prefers-contrast: more) {
  :root {
    --color-text-secondary: hsl(220, 12%, 25%);   /* Darker than default */
    --color-text-tertiary: hsl(220, 10%, 35%);     /* Darker than default */
    --color-border: hsl(220, 14%, 50%);            /* More visible borders */
  }
  
  .btn-secondary {
    border-width: 2px; /* Thicker borders for visibility */
  }
}

/* Windows High Contrast Mode / Forced Colors */
@media (forced-colors: active) {
  .btn {
    border: 2px solid ButtonText;
  }
  .focus-ring {
    outline: 2px solid Highlight;
  }
  /* System keywords: Canvas, CanvasText, LinkText, Highlight, ButtonText */
}
```

### Text Zoom and Scaling

```css
/* Use relative units, not px, for text and spacing */
html { font-size: 100%; }  /* Respects browser default (usually 16px) */
body { font-size: 1rem; }  /* 1rem = user's preferred base size */

/* Test: increase browser default font size to 32px (200%) */

/* Content must reflow at 320px viewport width */
/* No horizontal scrolling at 200% zoom */
.content {
  max-width: 65ch;   /* Character-based, scales with text */
  padding: 0 1rem;   /* Relative units */
}

/* Don't fix heights — let content grow */
.card {
  min-height: 200px;  /* ✅ min-height allows growth */
  /* height: 200px;   ❌ Fixed height will clip at larger text */
}

/* Never disable zoom */
/* ❌ <meta name="viewport" content="maximum-scale=1, user-scalable=no"> */
/* ✅ <meta name="viewport" content="width=device-width, initial-scale=1"> */
```

### Touch Target Sizing

WCAG 2.5.8 (AAA) recommends 44x44px minimum. WCAG 2.5.5 (AA) requires 24x24px with adequate spacing.

```css
/* Ensure minimum touch target size */
.touch-target {
  min-width: 44px;
  min-height: 44px;
  /* If visual element is smaller, expand the tap area: */
  position: relative;
}
.touch-target::after {
  content: '';
  position: absolute;
  inset: -8px; /* Expands clickable area beyond visual bounds */
}

/* Spacing between adjacent targets */
.btn + .btn {
  margin-left: var(--space-2); /* At least 8px gap between targets */
}
```

---

## Anti-Patterns

- **Light gray text on white** — fails contrast for body text (needs 4.5:1)
- **Placeholder text as the only label** — usually fails contrast AND disappears on input
- **Red/green status indicators without icons** — invisible to color-blind users
- **`user-scalable=no` in viewport meta** — prevents users from zooming
- **Fixed-pixel font sizes** — don't scale with user preferences
- **Removing all animation for reduced motion** — reduce intensity, don't necessarily remove (progress bars should still show progress)

---

## Accessibility Notes

- Test with browser DevTools: Chrome's "Rendering" tab can simulate color blindness and contrast
- Use `rem`/`em` for all text sizes so they scale with user preferences
- `prefers-reduced-motion: reduce` applies to ~30% of iOS users (it's enabled by default on some accessibility settings)
- Windows High Contrast Mode uses forced system colors — test that your UI is usable
- Font size: 16px (1rem) is the absolute minimum for body text

---

## Related Skills

- [Color Systems](../core/color-systems.md) — building contrast-safe palettes
- [Typography](../core/typography.md) — minimum text sizes and scaling
- [Animation Principles](../motion/animation-principles.md) — motion that respects preferences
- [Accessibility Foundations](accessibility-foundations.md) — overall accessibility framework

---

## Checklist

- [ ] All text meets WCAG AA contrast (4.5:1 normal, 3:1 large)
- [ ] UI elements meet 3:1 contrast ratio
- [ ] Color is never the sole indicator of meaning
- [ ] `prefers-reduced-motion` is respected
- [ ] `prefers-contrast` is supported
- [ ] Layout works at 200% zoom without horizontal scroll
- [ ] Viewport meta does not disable user scaling
- [ ] Font sizes use rem/em (not px)
- [ ] Touch targets are at least 44x44px
- [ ] Tested with color blindness simulation
