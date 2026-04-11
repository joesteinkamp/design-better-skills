---
name: data-heavy-ui
description: Large tables, virtual scrolling, bulk actions, search/filter, and patterns for displaying large datasets.
category: data-viz
related:
  - skills/data-viz/dashboard-design.md
  - skills/ui/data-display.md
  - skills/ux/interaction-patterns.md
  - skills/performance/perceived-performance.md
platforms: both
---

# Data-Heavy UI

> Enterprise apps, admin panels, and analytics tools regularly display thousands of rows. Data-heavy UIs succeed when users can find, filter, sort, and act on data quickly without being overwhelmed. The design challenge is density without chaos.

## Principles

1. **Search and filter are primary interactions.** In a 10,000-row table, the most important feature is finding the 3 rows you need.
2. **Sticky headers always.** When scrolling through data, column headers must remain visible.
3. **Bulk actions reduce repetition.** Select multiple items, then apply one action — don't make users repeat the same action 50 times.
4. **Progressive loading over full loads.** Don't load 10,000 rows at once. Paginate, virtualize, or lazy-load.

---

## Patterns

### Large Table with Sticky Header

```css
.data-table-wrapper {
  overflow: auto;
  max-height: 70vh;
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
}
.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-sm);
}
.data-table thead th {
  position: sticky;
  top: 0;
  z-index: 2;
  background: var(--color-bg-surface);
  border-bottom: 2px solid var(--color-border);
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text-tertiary);
  text-align: left;
  white-space: nowrap;
}
.data-table td {
  padding: var(--space-2) var(--space-4);
  border-bottom: 1px solid var(--color-border);
  color: var(--color-text-secondary);
}
.data-table tbody tr:hover {
  background: var(--color-bg-surface-raised);
}
```

### Search + Filter Bar

```html
<div class="data-toolbar">
  <div class="data-search">
    <svg class="search-icon" aria-hidden="true"><use href="#icon-search" /></svg>
    <input type="search" placeholder="Search by name, email, or ID..." class="data-search-input">
  </div>
  <div class="data-filters">
    <button class="filter-chip active">All <span class="filter-count">2,847</span></button>
    <button class="filter-chip">Active <span class="filter-count">2,104</span></button>
    <button class="filter-chip">Pending <span class="filter-count">523</span></button>
    <button class="filter-chip">Inactive <span class="filter-count">220</span></button>
  </div>
  <div class="data-actions">
    <select class="filter-select">
      <option>Sort: Newest first</option>
      <option>Sort: Oldest first</option>
      <option>Sort: Name A-Z</option>
    </select>
  </div>
</div>
```

```css
.data-toolbar {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: var(--space-4);
  flex-wrap: wrap;
}
.data-search {
  position: relative;
  flex: 1;
  min-width: 240px;
}
.data-search-input {
  width: 100%;
  padding: var(--space-2) var(--space-3) var(--space-2) 2.5rem;
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  font-size: var(--text-sm);
}
.data-filters {
  display: flex;
  gap: var(--space-1);
}
.filter-chip {
  padding: var(--space-1) var(--space-3);
  font-size: var(--text-sm);
  border: 1px solid var(--color-border);
  border-radius: 9999px;
  background: var(--color-bg-surface);
  cursor: pointer;
  color: var(--color-text-secondary);
}
.filter-chip.active {
  background: var(--color-accent-subtle);
  border-color: var(--color-accent);
  color: var(--color-accent);
}
.filter-count {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
  margin-left: var(--space-1);
}
```

### Bulk Selection + Actions

```html
<div class="bulk-toolbar" hidden>
  <span class="bulk-count">12 selected</span>
  <div class="bulk-actions">
    <button class="btn btn-sm btn-secondary">Export</button>
    <button class="btn btn-sm btn-secondary">Archive</button>
    <button class="btn btn-sm btn-danger">Delete</button>
  </div>
  <button class="btn btn-sm btn-ghost">Clear selection</button>
</div>
```

```css
.bulk-toolbar {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  padding: var(--space-3) var(--space-4);
  background: var(--color-accent-subtle);
  border: 1px solid var(--color-accent);
  border-radius: 0.5rem;
  margin-bottom: var(--space-4);
}
.bulk-count {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-accent);
}
.bulk-actions {
  display: flex;
  gap: var(--space-2);
}
```

### Pagination

```html
<div class="data-pagination">
  <span class="pagination-info">Showing 1-50 of 2,847</span>
  <div class="pagination-controls">
    <select class="pagination-size">
      <option>25 per page</option>
      <option selected>50 per page</option>
      <option>100 per page</option>
    </select>
    <nav class="pagination-nav" aria-label="Table pagination">
      <button aria-label="Previous page" disabled>&laquo;</button>
      <button aria-current="page">1</button>
      <button>2</button>
      <button>3</button>
      <span>&hellip;</span>
      <button>57</button>
      <button aria-label="Next page">&raquo;</button>
    </nav>
  </div>
</div>
```

```css
.data-pagination {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--space-4);
  border-top: 1px solid var(--color-border);
}
.pagination-info {
  font-size: var(--text-sm);
  color: var(--color-text-tertiary);
}
.pagination-controls {
  display: flex;
  align-items: center;
  gap: var(--space-4);
}
```

### Inline Editing

```css
.editable-cell {
  cursor: pointer;
  padding: var(--space-2);
  border-radius: 0.25rem;
  transition: background 150ms;
}
.editable-cell:hover {
  background: var(--color-bg-surface-raised);
}
.editable-cell.editing {
  background: var(--color-bg-surface);
  padding: 0;
}
.editable-cell.editing input {
  width: 100%;
  padding: var(--space-2);
  border: 2px solid var(--color-accent);
  border-radius: 0.25rem;
  font-size: inherit;
}
```

---

## Anti-Patterns

- **Loading all data at once** — paginate or virtualize for datasets > 100 rows
- **No search** — any table with > 20 rows needs search
- **Sort clicking without visual feedback** — sort indicator (arrow) must show column and direction
- **Inline editing without save confirmation** — auto-save + toast, or explicit save button
- **Horizontal scroll with no sticky columns** — pin key columns (name, ID) when scrolling

---

## Accessibility Notes

- Tables need `scope="col"` headers and `aria-sort` for sortable columns
- Bulk selection needs "Select all" checkbox with `aria-label`
- Search results should announce count: `aria-live="polite"` with "Showing X results"
- Pagination needs `aria-current="page"` on active page
- Inline edit mode must trap focus and support Escape to cancel

---

## Related Skills

- [Dashboard Design](dashboard-design.md) — tables within dashboard context
- [Data Display](../ui/data-display.md) — detail views and status patterns
- [Interaction Patterns](../ux/interaction-patterns.md) — drag, sort, keyboard shortcuts
- [Perceived Performance](../performance/perceived-performance.md) — virtualization and loading

---

## Checklist

- [ ] Search available for tables > 20 rows
- [ ] Sticky headers on scrollable tables
- [ ] Sort indicators visible on sortable columns
- [ ] Bulk selection with action toolbar
- [ ] Pagination with page size selector
- [ ] Filter chips show result counts
- [ ] Table is responsive (cards on mobile or horizontal scroll with sticky first column)
- [ ] Result count announced to screen readers
