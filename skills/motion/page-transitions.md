---
name: page-transitions
description: Route transitions, View Transitions API, FLIP technique, modal animations, and scroll-triggered reveals.
category: motion
related:
  - skills/motion/animation-principles.md
  - skills/motion/micro-interactions.md
  - skills/ui/navigation-patterns.md
platforms: both
---

# Page Transitions

> Page transitions create spatial continuity — they help users understand where they came from and where they're going. A slide-in from the right says "deeper into hierarchy." A crossfade says "parallel content." No transition says "lost in space."

## Principles

1. **Transitions communicate spatial relationships.** Forward navigation slides from right, back from left. Up in hierarchy zooms out, down zooms in.
2. **Keep transitions under 300ms.** Page transitions should feel swift. Users are waiting.
3. **Use the View Transitions API when available.** It handles cross-document transitions natively with minimal JavaScript.
4. **Shared elements create visual continuity.** A thumbnail that expands into a full image creates a spatial link between list and detail views.

---

## Patterns

### View Transitions API

The modern, native way to animate between page states:

```css
/* Define transition names on elements that persist between views */
.card-image {
  view-transition-name: hero-image;
}
.page-title {
  view-transition-name: page-title;
}

/* Default crossfade for the page */
::view-transition-old(root) {
  animation: fadeOut 200ms ease-in;
}
::view-transition-new(root) {
  animation: fadeIn 200ms ease-out;
}

/* Shared element transition */
::view-transition-old(hero-image),
::view-transition-new(hero-image) {
  animation-duration: 300ms;
  animation-timing-function: var(--ease-smooth);
}

@keyframes fadeOut { to { opacity: 0; } }
@keyframes fadeIn { from { opacity: 0; } }
```

```javascript
// Trigger a view transition
document.startViewTransition(() => {
  // Update the DOM here
  updateContent();
});
```

### FLIP Technique (for List Animations)

First, Last, Invert, Play — animates elements from their old position to their new position.

```javascript
// FLIP: animate list reorder
function flipAnimate(elements) {
  // FIRST: record initial positions
  const positions = elements.map(el => el.getBoundingClientRect());

  // LAST: change the DOM (reorder, add, remove)
  reorderDOM();

  // INVERT: calculate the difference and apply inverse transform
  elements.forEach((el, i) => {
    const newPos = el.getBoundingClientRect();
    const dx = positions[i].left - newPos.left;
    const dy = positions[i].top - newPos.top;
    el.style.transform = `translate(${dx}px, ${dy}px)`;
  });

  // PLAY: animate to final position
  requestAnimationFrame(() => {
    elements.forEach(el => {
      el.style.transition = 'transform 300ms var(--ease-smooth)';
      el.style.transform = '';
    });
  });
}
```

### Modal Enter/Exit

```css
/* Modal with backdrop */
.modal {
  opacity: 0;
  transform: scale(0.95) translateY(1rem);
  transition: opacity 200ms var(--ease-out), transform 200ms var(--ease-out);
}
.modal.open {
  opacity: 1;
  transform: scale(1) translateY(0);
}

/* Backdrop */
.modal-backdrop {
  opacity: 0;
  transition: opacity 200ms var(--ease-default);
}
.modal-backdrop.visible {
  opacity: 1;
}

/* Reduced motion: fade only */
@media (prefers-reduced-motion: reduce) {
  .modal {
    transform: none;
    transition: opacity 150ms;
  }
}
```

### Scroll-Triggered Reveal

```javascript
// Intersection Observer for scroll reveals
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```

```css
.reveal {
  opacity: 0;
  transform: translateY(2rem);
  transition: opacity 400ms var(--ease-out), transform 400ms var(--ease-out);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger children */
.reveal:nth-child(2) { transition-delay: 100ms; }
.reveal:nth-child(3) { transition-delay: 200ms; }

@media (prefers-reduced-motion: reduce) {
  .reveal {
    opacity: 1;
    transform: none;
    transition: none;
  }
}
```

### Slide Transitions (Navigation)

```css
/* Forward: slide in from right */
.page-enter {
  animation: slideInRight 250ms var(--ease-smooth);
}
@keyframes slideInRight {
  from { opacity: 0; transform: translateX(4rem); }
  to { opacity: 1; transform: translateX(0); }
}

/* Back: slide in from left */
.page-enter-back {
  animation: slideInLeft 250ms var(--ease-smooth);
}
@keyframes slideInLeft {
  from { opacity: 0; transform: translateX(-4rem); }
  to { opacity: 1; transform: translateX(0); }
}

/* Crossfade (for parallel navigation) */
.page-crossfade {
  animation: crossfadeIn 200ms var(--ease-default);
}
@keyframes crossfadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

### Accordion / Collapse

```css
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 250ms var(--ease-default);
}
.accordion-content.open {
  grid-template-rows: 1fr;
}
.accordion-content > div {
  overflow: hidden;
}
```

---

## Anti-Patterns

- **Slow page transitions** — over 300ms makes navigation feel sluggish
- **Inconsistent transition directions** — forward should always come from the same direction
- **Animating everything on page load** — one coordinated entrance, not 20 individual animations
- **Transitions that block interaction** — users should be able to click during transitions

---

## Accessibility Notes

- All page transitions must respect `prefers-reduced-motion`
- Focus must be managed after transitions complete (move to new content)
- Transitions should not block content access — content must be readable during animation
- Scroll-triggered animations should still show content without JavaScript

---

## Related Skills

- [Animation Principles](animation-principles.md) — timing and easing fundamentals
- [Micro-Interactions](micro-interactions.md) — component-level animations
- [Navigation Patterns](../ui/navigation-patterns.md) — navigation these animate

---

## Checklist

- [ ] Page transitions communicate navigation direction (forward/back/parallel)
- [ ] Transitions are under 300ms
- [ ] View Transitions API used where supported
- [ ] Shared elements have named transitions
- [ ] Scroll reveals use IntersectionObserver
- [ ] All transitions respect reduced motion
- [ ] Focus managed after transition completes
