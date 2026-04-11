---
name: keyboard-and-focus
description: Tab order, focus indicators, focus traps, skip links, and roving tabindex for keyboard-accessible interfaces.
category: accessibility
related:
  - skills/accessibility/accessibility-foundations.md
  - skills/ui/navigation-patterns.md
  - skills/ui/component-patterns.md
  - skills/ux/interaction-patterns.md
platforms: both
---

# Keyboard & Focus

> Keyboard accessibility means every feature works without a mouse. This isn't just for screen reader users — it's for power users with keyboard shortcuts, users with motor impairments, and anyone whose mouse battery just died. If you can't Tab to it and press Enter, it's broken.

## Principles

1. **Focus indicators must be visible.** Never `outline: none` without a replacement. The focus ring is the cursor for keyboard users.
2. **Tab order must match visual order.** If elements are visually left-to-right-top-to-bottom, Tab must follow the same path.
3. **Modals must trap focus.** When a dialog is open, Tab should cycle within it, not escape to the page behind.
4. **Focus must be managed on route changes.** In SPAs, when the page content changes, move focus to the new content or the page heading.

---

## Patterns

### Focus Indicators

```css
/* Custom focus ring — visible, branded, consistent */
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Remove default outline only when replacing with custom */
:focus:not(:focus-visible) {
  outline: none;  /* Mouse clicks don't show focus ring */
}

/* High-contrast focus for dark backgrounds */
.dark-section :focus-visible {
  outline: 2px solid white;
  outline-offset: 2px;
  box-shadow: 0 0 0 4px rgba(0,0,0,0.3);
}

/* Focus ring for inputs (subtle but visible) */
.form-input:focus-visible {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px var(--color-accent-subtle);
}
```

### Skip Link

```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  <header><!-- Long navigation --></header>
  <main id="main-content" tabindex="-1">
    <!-- tabindex="-1" allows programmatic focus -->
  </main>
</body>
```

```css
.skip-link {
  position: absolute;
  top: -100%;
  left: var(--space-4);
  padding: var(--space-2) var(--space-4);
  background: var(--color-accent);
  color: white;
  border-radius: 0 0 0.5rem 0.5rem;
  font-size: var(--text-sm);
  font-weight: 600;
  z-index: var(--z-max);
  transition: top 150ms ease;
  text-decoration: none;
}
.skip-link:focus {
  top: 0;
}
```

### Focus Trap (for Modals)

```javascript
function trapFocus(element) {
  const focusable = element.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  element.addEventListener('keydown', (e) => {
    if (e.key !== 'Tab') return;

    if (e.shiftKey) {
      if (document.activeElement === first) {
        last.focus();
        e.preventDefault();
      }
    } else {
      if (document.activeElement === last) {
        first.focus();
        e.preventDefault();
      }
    }
  });

  first.focus();
}

// Usage with native <dialog> — focus trapping is automatic
const dialog = document.querySelector('dialog');
dialog.showModal(); // Traps focus automatically
```

### Roving Tabindex (for Composite Widgets)

For toolbars, menus, and tab lists: one item is tabbable (tabindex="0"), the rest are tabindex="-1". Arrow keys move between items.

```html
<div role="toolbar" aria-label="Text formatting">
  <button tabindex="0" aria-pressed="false">Bold</button>
  <button tabindex="-1" aria-pressed="false">Italic</button>
  <button tabindex="-1" aria-pressed="false">Underline</button>
</div>
```

```javascript
const toolbar = document.querySelector('[role="toolbar"]');
const buttons = toolbar.querySelectorAll('button');
let currentIndex = 0;

toolbar.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowRight') {
    buttons[currentIndex].tabIndex = -1;
    currentIndex = (currentIndex + 1) % buttons.length;
    buttons[currentIndex].tabIndex = 0;
    buttons[currentIndex].focus();
  }
  if (e.key === 'ArrowLeft') {
    buttons[currentIndex].tabIndex = -1;
    currentIndex = (currentIndex - 1 + buttons.length) % buttons.length;
    buttons[currentIndex].tabIndex = 0;
    buttons[currentIndex].focus();
  }
});
```

### SPA Route Change Focus Management

```javascript
// After content changes in a SPA, move focus to the main heading
function onRouteChange() {
  const heading = document.querySelector('main h1');
  if (heading) {
    heading.setAttribute('tabindex', '-1');
    heading.focus();
    // Remove tabindex after blur so it's not in the tab order permanently
    heading.addEventListener('blur', () => {
      heading.removeAttribute('tabindex');
    }, { once: true });
  }
}
```

---

## Anti-Patterns

- **`outline: none` globally** — removes focus indicators for keyboard users
- **Positive `tabindex` values** — `tabindex="5"` creates chaotic, unpredictable focus order
- **Focus escaping modals** — Tab reaches background content while a dialog is open
- **No focus management on page change** — SPA navigations that leave focus on the old trigger
- **Keyboard traps** — focus enters a component (like a video player) and can't leave with Tab

---

## Accessibility Notes

- `:focus-visible` shows focus only for keyboard users (not mouse clicks) — modern and correct
- `tabindex="0"` adds to natural tab order; `tabindex="-1"` allows programmatic focus only
- Native `<dialog>` with `showModal()` handles focus trapping automatically
- Always return focus to the trigger element when closing a modal/dropdown
- Arrow keys for within-component navigation; Tab for between-component navigation

---

## Related Skills

- [Accessibility Foundations](accessibility-foundations.md) — semantic HTML, ARIA basics
- [Screen Reader](screen-reader.md) — announcing focus changes
- [Navigation Patterns](../ui/navigation-patterns.md) — keyboard navigation in menus
- [Interaction Patterns](../ux/interaction-patterns.md) — keyboard shortcuts

---

## Checklist

- [ ] Focus indicators are visible on all interactive elements
- [ ] Tab order matches visual reading order
- [ ] Skip link exists and works
- [ ] Modals trap focus and return it on close
- [ ] No `outline: none` without a custom replacement
- [ ] No positive `tabindex` values
- [ ] Roving tabindex used for composite widgets (toolbars, tabs, menus)
- [ ] SPA route changes move focus to new content
- [ ] Escape key closes overlays and returns focus
