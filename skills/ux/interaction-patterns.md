---
name: interaction-patterns
description: Click, hover, drag-and-drop, swipe, keyboard shortcuts, and gesture patterns for web and mobile.
category: ux
related:
  - skills/mobile/mobile-ux-patterns.md
  - skills/accessibility/keyboard-and-focus.md
  - skills/motion/micro-interactions.md
platforms: both
---

# Interaction Patterns

> Interaction design is the choreography of user input and system response. Every click, tap, drag, and keystroke must feel intentional and responsive. The best interactions are invisible — users accomplish their goal without thinking about the mechanism.

## Principles

1. **Direct manipulation over indirect control.** Dragging an item to reorder is more intuitive than clicking "Move up" buttons. But always provide a keyboard-accessible alternative.
2. **Respond within 100ms.** Users perceive delays over 100ms. Visual feedback must be instant, even if the operation takes longer.
3. **Touch targets: 44px minimum.** Smaller targets cause mis-taps and frustration. On mobile, this is non-negotiable.
4. **Hover is desktop-only.** Never hide critical functionality behind hover. Mobile has no hover state.

---

## Patterns

### Click / Tap Targets

```css
/* Minimum tap target with spacing */
.interactive {
  min-width: 44px;
  min-height: 44px;
  padding: var(--space-2) var(--space-3);
}

/* Small visual element with larger tap area */
.icon-button {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;      /* Visual size */
  height: 32px;
  position: relative;
}
.icon-button::before {
  content: '';
  position: absolute;
  inset: -6px;     /* Extends tap area to 44px */
}
```

### Hover States (Desktop Only)

```css
/* Card hover — subtle elevation */
.card {
  transition: box-shadow 200ms ease, transform 200ms ease;
}
.card:hover {
  box-shadow: 0 4px 16px rgba(0,0,0,0.08);
  transform: translateY(-2px);
}

/* Link hover — underline reveal */
.nav-link {
  text-decoration: none;
  position: relative;
}
.nav-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--color-accent);
  transition: width 200ms ease;
}
.nav-link:hover::after {
  width: 100%;
}

/* Row hover — highlight */
.table-row:hover {
  background: var(--color-bg-surface-raised);
}

/* IMPORTANT: Never rely on hover for essential functionality */
@media (hover: none) {
  /* Touch devices — no hover effects */
  .card:hover { box-shadow: none; transform: none; }
}
```

### Drag and Drop

```html
<ul class="reorderable-list" role="listbox" aria-label="Reorderable items">
  <li class="reorderable-item" draggable="true" role="option" aria-grabbed="false">
    <span class="drag-handle" aria-hidden="true">⠿</span>
    <span>Item one</span>
  </li>
  <li class="reorderable-item" draggable="true" role="option" aria-grabbed="false">
    <span class="drag-handle" aria-hidden="true">⠿</span>
    <span>Item two</span>
  </li>
</ul>
```

```css
.reorderable-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  cursor: grab;
  transition: box-shadow 150ms ease;
  user-select: none;
}
.reorderable-item:active { cursor: grabbing; }
.reorderable-item.dragging {
  opacity: 0.5;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}
.drag-handle {
  color: var(--color-text-tertiary);
  cursor: grab;
  font-size: 1.25rem;
  line-height: 1;
}
.reorderable-item + .reorderable-item {
  margin-top: var(--space-2);
}
/* Drop indicator */
.drop-indicator {
  height: 2px;
  background: var(--color-accent);
  border-radius: 1px;
  margin: var(--space-1) 0;
}
```

Keyboard alternative: Select item with Enter/Space, use arrow keys to move position, confirm with Enter.

### Keyboard Shortcuts

```javascript
// Keyboard shortcut system
const shortcuts = {
  'mod+k': () => openCommandPalette(),
  'mod+s': (e) => { e.preventDefault(); saveDocument(); },
  'mod+/': () => toggleHelp(),
  'Escape': () => closeActiveOverlay(),
};

document.addEventListener('keydown', (e) => {
  const mod = e.metaKey || e.ctrlKey;
  const key = [
    mod && 'mod',
    e.shiftKey && 'shift',
    e.key.toLowerCase()
  ].filter(Boolean).join('+');

  if (shortcuts[key]) {
    shortcuts[key](e);
  }
});
```

Discoverability: Show keyboard shortcuts in tooltips, command palette, and a help overlay (Cmd+/).

### Context Menus

```html
<div class="context-menu" role="menu" aria-label="Actions">
  <button class="context-menu-item" role="menuitem">
    <svg aria-hidden="true"><use href="#icon-edit" /></svg>
    Edit
    <kbd>E</kbd>
  </button>
  <button class="context-menu-item" role="menuitem">
    <svg aria-hidden="true"><use href="#icon-copy" /></svg>
    Duplicate
    <kbd>D</kbd>
  </button>
  <div class="context-menu-separator" role="separator"></div>
  <button class="context-menu-item context-menu-item--danger" role="menuitem">
    <svg aria-hidden="true"><use href="#icon-trash" /></svg>
    Delete
    <kbd>Del</kbd>
  </button>
</div>
```

```css
.context-menu {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  padding: var(--space-1);
  box-shadow: 0 8px 24px rgba(0,0,0,0.12);
  min-width: 180px;
  z-index: var(--z-dropdown);
}
.context-menu-item {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  width: 100%;
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  background: none;
  border: none;
  border-radius: 0.375rem;
  cursor: pointer;
  text-align: left;
}
.context-menu-item:hover,
.context-menu-item:focus-visible {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
}
.context-menu-item--danger:hover {
  background: var(--color-danger-subtle);
  color: var(--color-danger);
}
.context-menu-item svg { width: 1rem; height: 1rem; }
.context-menu-item kbd { margin-left: auto; font-size: var(--text-xs); color: var(--color-text-tertiary); }
.context-menu-separator {
  height: 1px;
  background: var(--color-border);
  margin: var(--space-1) 0;
}
```

---

## Anti-Patterns

- **Hover-dependent features** — mobile users can't hover; always provide an alternative
- **Small touch targets** — anything under 44x44px on mobile causes frustration
- **No keyboard alternatives for drag-and-drop** — always provide arrow-key reordering
- **Hidden context menus with no indicator** — users need to know right-click/long-press is available
- **Non-standard shortcuts** — Cmd+S should save, not do something custom; follow conventions

---

## Accessibility Notes

- All drag-and-drop must have keyboard alternatives (arrow keys to reorder)
- Context menus: `role="menu"` with `role="menuitem"`, navigable with arrow keys
- Keyboard shortcuts must not conflict with screen reader shortcuts
- Touch targets: 44x44px minimum (WCAG 2.5.8 Target Size)
- Focus must be visible during keyboard interaction

---

## Related Skills

- [Mobile UX Patterns](../mobile/mobile-ux-patterns.md) — touch gestures, swipe patterns
- [Keyboard & Focus](../accessibility/keyboard-and-focus.md) — focus management and navigation
- [Micro-Interactions](../motion/micro-interactions.md) — animation feedback for interactions

---

## Checklist

- [ ] Touch targets are >= 44x44px
- [ ] Hover effects have non-hover alternatives
- [ ] Drag-and-drop has keyboard alternative
- [ ] Keyboard shortcuts follow platform conventions
- [ ] Context menus are accessible with keyboard (arrow key navigation)
- [ ] All interactions produce feedback within 100ms
- [ ] Shortcuts are documented and discoverable
