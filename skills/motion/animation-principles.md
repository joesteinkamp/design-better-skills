---
name: animation-principles
description: Timing, easing, purpose-driven animation, performance, and reduced motion support.
category: motion
related:
  - skills/motion/micro-interactions.md
  - skills/motion/page-transitions.md
  - skills/accessibility/visual-accessibility.md
  - skills/performance/perceived-performance.md
platforms: both
---

# Animation Principles

> Animation should have purpose — it guides attention, provides feedback, communicates relationships, and creates delight. Purposeless animation is distracting. The best animations are felt but not noticed.

## Principles

1. **Every animation needs a reason.** "It looks cool" is not a reason. Feedback, orientation, focus direction, and relationship communication are reasons.
2. **Fast in, slow out.** Elements entering should animate quickly with ease-out (decelerate). Elements leaving should be faster with ease-in (accelerate). Users wait for entries, not exits.
3. **GPU-accelerated properties only.** Animate `transform` and `opacity`. Animating `width`, `height`, `margin`, or `top` triggers layout recalculation and janks.
4. **Reduced motion is a first-class experience.** ~30% of iOS users have reduced motion enabled. Design the no-animation experience first.

5. **One orchestrated page-load beats scattered micro-interactions.** A single well-timed entrance animation (staggered reveal of composition elements) creates more delight than six unrelated hover effects. Pick one moment for motion to shine; keep the rest of the interface quiet.

---

## Patterns

### Timing Guidelines

| Duration | Use for |
|----------|---------|
| 100-150ms | Micro-interactions: button press, toggle, hover |
| 200-300ms | Transitions: fade, slide, expand (most UI animation) |
| 300-500ms | Complex transitions: page transitions, modals, large reveals |
| > 500ms | Almost never in UI. Loading animations only. |

### Easing Functions

```css
:root {
  /* Standard easings */
  --ease-default: cubic-bezier(0.4, 0, 0.2, 1);    /* Material standard */
  --ease-in: cubic-bezier(0.4, 0, 1, 1);             /* Element exiting */
  --ease-out: cubic-bezier(0, 0, 0.2, 1);            /* Element entering */
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);       /* Element morphing */

  /* Spring-like (overshoot) for playful UI */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  
  /* Smooth deceleration for slide-ins */
  --ease-smooth: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**When to use which:**
- **ease-out:** Elements appearing (fade in, slide in, scale up)
- **ease-in:** Elements disappearing (fade out, slide out)
- **ease-in-out:** Elements changing state (morph, resize)
- **spring:** Playful interactions (toggle, bounce, notification pop)
- **linear:** Only for continuous animations (spinner rotation, progress)

### GPU-Accelerated Animation

```css
/* ✅ Fast: only transform and opacity */
.animate-enter {
  opacity: 0;
  transform: translateY(1rem);
  transition: opacity 200ms var(--ease-out), transform 200ms var(--ease-out);
}
.animate-enter.visible {
  opacity: 1;
  transform: translateY(0);
}

/* ❌ Slow: triggers layout recalculation */
.animate-bad {
  height: 0;
  transition: height 200ms; /* Layout thrash on every frame */
}
```

**Promote to GPU layer for complex animations:**
```css
.animated-element {
  will-change: transform, opacity;  /* Hint: this will animate */
  /* Remove will-change when animation completes to free memory */
}
```

### Stagger Animation

```css
.stagger-list > * {
  opacity: 0;
  transform: translateY(1rem);
  animation: fadeInUp 300ms var(--ease-out) forwards;
}
.stagger-list > *:nth-child(1) { animation-delay: 0ms; }
.stagger-list > *:nth-child(2) { animation-delay: 50ms; }
.stagger-list > *:nth-child(3) { animation-delay: 100ms; }
.stagger-list > *:nth-child(4) { animation-delay: 150ms; }
.stagger-list > *:nth-child(5) { animation-delay: 200ms; }

@keyframes fadeInUp {
  to { opacity: 1; transform: translateY(0); }
}
```

### Reduced Motion Support

```css
/* Approach 1: Remove all motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* Approach 2 (better): Design reduced motion specifically */
.modal {
  transition: opacity 200ms, transform 200ms;
  transform: translateY(1rem);
}

@media (prefers-reduced-motion: reduce) {
  .modal {
    transition: opacity 150ms;
    transform: none;  /* Fade only, no slide */
  }
}
```

---

## Anti-Patterns

- **Animation for decoration** — spinning logos, bouncing icons, pulsing backgrounds without purpose
- **Slow animations** — anything over 500ms feels sluggish in UI
- **Animating layout properties** — `width`, `height`, `margin`, `padding`, `left`, `top` cause jank
- **No reduced motion support** — ignoring `prefers-reduced-motion` excludes vestibular disorder sufferers
- **Too much animation** — if everything moves, nothing stands out

---

## Accessibility Notes

- Always respect `prefers-reduced-motion: reduce`
- Looping animations should be pausable (WCAG 2.2.2)
- Flashing content: nothing should flash more than 3 times per second (WCAG 2.3.1)
- Autoplay animation should have a visible pause/stop control
- Motion-triggered interactions need non-motion alternatives (WCAG 2.5.4)

---

## Related Skills

- [Micro-Interactions](micro-interactions.md) — specific interaction animations
- [Page Transitions](page-transitions.md) — route-level transitions
- [Visual Accessibility](../accessibility/visual-accessibility.md) — reduced motion support
- [Perceived Performance](../performance/perceived-performance.md) — loading animations

---

## Checklist

- [ ] Every animation has a clear purpose
- [ ] Durations are 100-500ms for UI animations
- [ ] Only `transform` and `opacity` are animated
- [ ] `prefers-reduced-motion` is respected
- [ ] Easing functions match the interaction type
- [ ] Stagger delays are 50-100ms between items
- [ ] No flashing content (3 flashes/sec max)
- [ ] Looping animations can be paused
