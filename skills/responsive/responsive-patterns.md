---
name: responsive-patterns
description: Responsive tables, navigation, grids, modals, and component adaptations across viewports.
category: responsive
related:
  - skills/responsive/responsive-strategy.md
  - skills/responsive/mobile-first.md
  - skills/ui/component-patterns.md
  - skills/ui/navigation-patterns.md
platforms: web
---

# Responsive Patterns

> Specific patterns for adapting components across viewport sizes. These are the building blocks that make responsive layouts work in practice — not just the theory, but the actual CSS that transforms a table into cards, a nav into a drawer, and a modal into a bottom sheet.

## Principles

1. **Components should adapt, not just shrink.** A 3-column table doesn't become a tiny 3-column table on mobile — it transforms into a card layout.
2. **Use container queries for component-level responsiveness.** Components should adapt to their container, not the viewport, for maximum reusability.
3. **Content reflow over horizontal scroll.** Users expect to scroll vertically, not horizontally. If content overflows, reformat it.

---

## Patterns

### Responsive Table → Cards

```css
/* Desktop: standard table */
.responsive-table { width: 100%; border-collapse: collapse; }
.responsive-table th,
.responsive-table td { padding: var(--space-3) var(--space-4); text-align: left; }

/* Mobile: each row becomes a card */
@media (max-width: 768px) {
  .responsive-table thead { display: none; }
  .responsive-table tr {
    display: block;
    padding: var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: 0.5rem;
    margin-bottom: var(--space-3);
  }
  .responsive-table td {
    display: flex;
    justify-content: space-between;
    padding: var(--space-1) 0;
    border: none;
  }
  .responsive-table td::before {
    content: attr(data-label);
    font-weight: 600;
    color: var(--color-text-tertiary);
    font-size: var(--text-xs);
    text-transform: uppercase;
  }
}
```

```html
<table class="responsive-table">
  <thead>
    <tr><th>Name</th><th>Role</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td data-label="Name">Alex Chen</td>
      <td data-label="Role">Engineering Lead</td>
      <td data-label="Status">Active</td>
    </tr>
  </tbody>
</table>
```

### Responsive Navigation

```css
/* Mobile: horizontal scroll or bottom nav */
.nav-links {
  display: flex;
  overflow-x: auto;
  gap: var(--space-1);
  padding: var(--space-2);
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.nav-links::-webkit-scrollbar { display: none; }

/* Desktop: standard horizontal nav */
@media (min-width: 768px) {
  .nav-links {
    overflow-x: visible;
    gap: var(--space-2);
  }
}
```

### Responsive Modal → Bottom Sheet

```css
/* Desktop: centered dialog */
.dialog {
  max-width: 480px;
  width: calc(100% - var(--space-8));
  border-radius: 0.75rem;
  margin: auto;
}

/* Mobile: bottom sheet */
@media (max-width: 640px) {
  .dialog {
    max-width: 100%;
    width: 100%;
    margin: auto 0 0;
    border-radius: 0.75rem 0.75rem 0 0;
    max-height: 90vh;
    overflow-y: auto;
    padding-bottom: env(safe-area-inset-bottom);
  }
}
```

### Responsive Grid Density

```css
/* Auto-adapting grid: 1→2→3→4 columns */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr));
  gap: var(--space-4);
}

/* For tighter grids (tags, small cards): */
.auto-grid-tight {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(160px, 100%), 1fr));
  gap: var(--space-2);
}
```

### Responsive Sidebar

```css
.app {
  display: flex;
  flex-direction: column;
}
.app-sidebar {
  display: none;
}

@media (min-width: 1024px) {
  .app {
    flex-direction: row;
  }
  .app-sidebar {
    display: flex;
    width: 260px;
    flex-shrink: 0;
  }
}
```

On mobile, the sidebar becomes a slide-out drawer triggered by a hamburger menu.

### Responsive Form Layout

```css
/* Mobile: single column, full width */
.form-row {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

/* Desktop: side-by-side for short related fields */
@media (min-width: 640px) {
  .form-row--inline {
    flex-direction: row;
  }
  .form-row--inline > .form-field {
    flex: 1;
  }
}
```

---

## Anti-Patterns

- **Horizontal scroll on mobile** — reflow content into a vertical layout instead
- **Hiding table columns on mobile** — transform the layout (cards, accordion) instead of removing data
- **Same modal on all screen sizes** — modals should become bottom sheets on mobile
- **Breakpoint-only testing** — test at 320, 375, 414, 768, 1024, 1280, and arbitrary in-between widths

---

## Accessibility Notes

- Responsive tables must maintain header associations (use `data-label` for card view)
- Bottom sheets need proper focus trapping and escape-to-close
- Horizontally scrolling navigation needs keyboard arrow-key support
- Content hidden by responsive rules must still be accessible or genuinely removed

---

## Related Skills

- [Responsive Strategy](responsive-strategy.md) — overall approach and breakpoints
- [Mobile First](mobile-first.md) — progressive enhancement
- [Component Patterns](../ui/component-patterns.md) — base component styles
- [Navigation Patterns](../ui/navigation-patterns.md) — nav component adaptations

---

## Checklist

- [ ] Tables transform to cards on mobile (not horizontal scroll)
- [ ] Modals become bottom sheets on mobile
- [ ] Navigation adapts (bottom tabs or drawer on mobile)
- [ ] No horizontal scroll at any viewport width
- [ ] Auto-fill grids handle arbitrary viewport widths
- [ ] Tested at continuous viewport widths, not just breakpoints
