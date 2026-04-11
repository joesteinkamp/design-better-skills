---
name: mobile-first
description: Progressive enhancement, content priority, touch optimization, and mobile-first CSS architecture.
category: responsive
related:
  - skills/responsive/responsive-strategy.md
  - skills/mobile/mobile-ux-patterns.md
  - skills/performance/perceived-performance.md
platforms: web
---

# Mobile First

> Mobile-first means designing for the smallest screen first and progressively adding complexity for larger screens. This forces content prioritization — if it doesn't fit on 320px, maybe it shouldn't exist at all.

## Principles

1. **Content priority: what matters most goes first.** On mobile, vertical space is precious. Lead with the primary action and essential information.
2. **Progressive enhancement over graceful degradation.** Build the base experience for mobile, then enhance for desktop — not the reverse.
3. **Touch-native by default.** 44px tap targets, generous spacing, thumb-zone awareness. These benefit all users, not just mobile.
4. **Performance is a feature.** Mobile users on 3G need fast load times. Design with performance budgets from the start.

---

## Patterns

### Mobile-First CSS Architecture

```css
/* Base styles = mobile layout */
.nav { display: flex; flex-direction: column; }
.sidebar { display: none; }
.grid { display: flex; flex-direction: column; gap: var(--space-4); }

/* Tablet: add sidebar, switch to 2-column */
@media (min-width: 768px) {
  .sidebar { display: block; }
  .grid { 
    display: grid;
    grid-template-columns: 1fr 1fr;
  }
}

/* Desktop: wider sidebar, 3-column grid */
@media (min-width: 1024px) {
  .layout {
    display: grid;
    grid-template-columns: 260px 1fr;
  }
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Content Priority

On mobile, stack content by importance:

```
Mobile (320px):           Desktop (1200px):
┌─────────────┐           ┌─────────┬───────────────┐
│   Headline   │          │         │               │
├─────────────┤           │ Sidebar │  Main Content  │
│   Primary    │          │         │               │
│   Content    │          │  Nav    │  Hero + Body   │
├─────────────┤           │  Links  │               │
│  Secondary   │          │         ├───────────────┤
│  Content     │          │  Quick  │  Secondary    │
├─────────────┤           │  Stats  │  Content      │
│   Sidebar    │          │         │               │
│   (collapsed)│          └─────────┴───────────────┘
└─────────────┘
```

### Thumb Zone Awareness

The bottom of the screen is easiest to reach with one hand. Place primary actions there.

```css
/* Fixed bottom action bar for mobile */
.mobile-action-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: var(--space-3) var(--space-4);
  padding-bottom: calc(var(--space-3) + env(safe-area-inset-bottom));
  background: var(--color-bg-surface);
  border-top: 1px solid var(--color-border);
  z-index: var(--z-sticky);
}

/* Only show on mobile */
@media (min-width: 768px) {
  .mobile-action-bar { display: none; }
}
```

### Navigation Transformation

```css
/* Mobile: bottom tab bar */
.nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  padding: var(--space-2) 0;
  padding-bottom: calc(var(--space-2) + env(safe-area-inset-bottom));
  background: var(--color-bg-surface);
  border-top: 1px solid var(--color-border);
}

/* Tablet+: sidebar */
@media (min-width: 768px) {
  .nav {
    position: sticky;
    top: 0;
    bottom: auto;
    left: auto;
    right: auto;
    flex-direction: column;
    width: 240px;
    height: 100vh;
    border-top: none;
    border-right: 1px solid var(--color-border);
    padding: var(--space-4);
    justify-content: flex-start;
    gap: var(--space-1);
  }
}
```

---

## Anti-Patterns

- **Hiding content on mobile** — reformating is better than removing; hidden content breaks user expectations
- **Tiny tap targets** — anything below 44px causes frustration on touch devices
- **Desktop patterns shrunk to mobile** — a 3-column grid scaled down to 320px isn't mobile-first; it's desktop-squeezed
- **Ignoring safe areas** — content hidden behind the notch, home indicator, or status bar

---

## Accessibility Notes

- Touch targets: 44x44px minimum with 8px spacing between targets
- Content must reflow to a single column at 320px without horizontal scroll
- Font size minimum 16px to prevent iOS zoom on input focus
- Test with real mobile devices, not just browser DevTools resize

---

## Related Skills

- [Responsive Strategy](responsive-strategy.md) — breakpoints and fluid layout
- [Responsive Patterns](responsive-patterns.md) — component-specific adaptations
- [Mobile UX Patterns](../mobile/mobile-ux-patterns.md) — gestures and bottom sheets

---

## Checklist

- [ ] CSS is mobile-first (base styles → min-width queries)
- [ ] Content is prioritized for vertical flow on small screens
- [ ] Primary actions are in the thumb zone on mobile
- [ ] Tap targets are 44px+ with spacing
- [ ] Safe areas are respected (env(safe-area-inset-*))
- [ ] Font sizes are 16px+ to avoid iOS auto-zoom
- [ ] Tested on actual mobile devices
