---
name: micro-interactions
description: Button feedback, toggle animations, loading indicators, success states, and hover effects.
category: motion
related:
  - skills/motion/animation-principles.md
  - skills/ui/component-patterns.md
  - skills/ui/feedback-and-status.md
platforms: both
---

# Micro-Interactions

> Micro-interactions are the small animations that make an interface feel alive and responsive. A button that depresses on click, a toggle that slides smoothly, a checkmark that draws on success — these details communicate that the system is listening.

## Principles

1. **Feedback must be instant.** The user must see a response within 100ms of their action.
2. **Subtle over dramatic.** Micro-interactions should be felt, not watched. If a user notices the animation, it's probably too much.
3. **Consistent style.** All micro-interactions should share the same easing and timing language.

---

## Patterns

### Button Press

```css
.btn {
  transition: transform 100ms var(--ease-out), box-shadow 100ms var(--ease-out);
}
.btn:active {
  transform: scale(0.97);
}

/* Ripple effect (Material-style) */
.btn-ripple {
  position: relative;
  overflow: hidden;
}
.btn-ripple::after {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at var(--ripple-x, 50%) var(--ripple-y, 50%), 
    rgba(255,255,255,0.3) 0%, transparent 60%);
  opacity: 0;
  transform: scale(0);
  transition: transform 400ms ease-out, opacity 300ms ease-out;
}
.btn-ripple:active::after {
  opacity: 1;
  transform: scale(2.5);
  transition-duration: 0ms;
}
```

### Toggle Switch

```css
.toggle-track {
  width: 44px;
  height: 24px;
  background: var(--color-border-strong);
  border-radius: 12px;
  transition: background-color 200ms var(--ease-default);
  position: relative;
}
.toggle-track::after {
  content: '';
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: transform 200ms var(--ease-spring);
  box-shadow: 0 1px 3px rgba(0,0,0,0.2);
}

input:checked + .toggle-track {
  background: var(--color-accent);
}
input:checked + .toggle-track::after {
  transform: translateX(20px);
}
```

### Success Checkmark

```html
<svg class="check-animation" viewBox="0 0 52 52" aria-hidden="true">
  <circle class="check-circle" cx="26" cy="26" r="25" fill="none" />
  <path class="check-mark" fill="none" d="M14.1 27.2l7.1 7.2 16.7-16.8" />
</svg>
```

```css
.check-animation {
  width: 52px;
  height: 52px;
}
.check-circle {
  stroke: var(--color-success);
  stroke-width: 2;
  stroke-dasharray: 166;
  stroke-dashoffset: 166;
  animation: circle-draw 600ms var(--ease-out) forwards;
}
.check-mark {
  stroke: var(--color-success);
  stroke-width: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 48;
  stroke-dashoffset: 48;
  animation: check-draw 300ms 400ms var(--ease-out) forwards;
}
@keyframes circle-draw {
  to { stroke-dashoffset: 0; }
}
@keyframes check-draw {
  to { stroke-dashoffset: 0; }
}
```

### Skeleton Shimmer

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-bg-surface-raised) 0%,
    var(--color-bg-surface) 40%,
    var(--color-bg-surface-raised) 80%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: 0.375rem;
}

@keyframes shimmer {
  0%   { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton {
    animation: none;
    background: var(--color-bg-surface-raised); /* Static, no shimmer */
  }
}
```

### Hover Effects

```css
/* Card lift */
.card {
  transition: transform 200ms var(--ease-out), box-shadow 200ms var(--ease-out);
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
}

/* Underline draw */
.link-underline {
  position: relative;
  text-decoration: none;
}
.link-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: currentColor;
  transition: width 200ms var(--ease-out);
}
.link-underline:hover::after {
  width: 100%;
}

/* Background fill */
.nav-item {
  transition: background-color 150ms var(--ease-default);
}
.nav-item:hover {
  background-color: var(--color-bg-surface-raised);
}
```

### Notification Entrance

```css
.notification {
  animation: slideInRight 300ms var(--ease-smooth) forwards;
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(100%);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Exit */
.notification.exiting {
  animation: fadeOut 200ms var(--ease-in) forwards;
}

@keyframes fadeOut {
  to { opacity: 0; transform: translateX(2rem); }
}
```

### Count/Number Animation

```css
/* Animate number changes with a subtle scale */
.counter {
  display: inline-block;
  transition: transform 150ms var(--ease-spring);
}
.counter.updated {
  animation: countPulse 300ms var(--ease-spring);
}
@keyframes countPulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}
```

---

## Anti-Patterns

- **Hover animations on mobile** — no hover state on touch devices; use `:active` instead
- **Slow toggles** — toggle animations over 200ms feel sluggish
- **Bouncing everything** — spring easing on every element is chaotic; reserve for key interactions
- **Loading spinners for everything** — use skeleton screens for content areas, spinners only for inline actions

---

## Accessibility Notes

- All micro-interactions must respect `prefers-reduced-motion`
- Success/error animations should be accompanied by screen reader announcements
- Don't use animation as the only feedback mechanism — pair with text/color changes

---

## Related Skills

- [Animation Principles](animation-principles.md) — timing, easing, performance
- [Component Patterns](../ui/component-patterns.md) — components these animate
- [Feedback & Status](../ui/feedback-and-status.md) — loading and success patterns

---

## Checklist

- [ ] Button has press feedback (scale or ripple)
- [ ] Toggles animate smoothly (under 200ms)
- [ ] Loading states use appropriate animation (skeleton or spinner)
- [ ] Success state has visual confirmation animation
- [ ] All animations respect reduced motion preference
- [ ] Hover effects degrade gracefully on touch devices
