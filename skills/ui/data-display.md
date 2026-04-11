---
name: data-display
description: Patterns for detail views, timelines, empty states, status indicators, and content presentation.
category: ui
related:
  - skills/ui/component-patterns.md
  - skills/core/visual-hierarchy.md
  - skills/ux/content-strategy.md
  - skills/data-viz/data-heavy-ui.md
platforms: both
---

# Data Display

> Displaying data is about making information scannable, understandable, and actionable. A wall of text is not a data display. A well-structured detail view with clear hierarchy, meaningful grouping, and appropriate density lets users find what they need without hunting.

## Principles

1. **Structure data for scanning, not reading.** Use key-value pairs, tables, and lists. People scan labels to find the value they need.
2. **Empty states are design opportunities.** A blank screen is a failure. An empty state with guidance and a CTA is an onboarding moment.
3. **Show the most important data first.** Don't make users scroll to find the primary metric or status.
4. **Use progressive disclosure.** Show summary, let users drill into detail. Don't dump everything at once.

---

## Patterns

### Key-Value Display (Detail View)

```html
<div class="detail-view">
  <header class="detail-header">
    <div class="detail-header-info">
      <h1 class="detail-title">Order #12847</h1>
      <span class="badge badge-success">Completed</span>
    </div>
    <div class="detail-actions">
      <button class="btn btn-secondary btn-sm">Download Invoice</button>
      <button class="btn btn-ghost btn-sm">More Actions</button>
    </div>
  </header>
  <section class="detail-section">
    <h2 class="detail-section-title">Order Details</h2>
    <dl class="kv-list">
      <div class="kv-item">
        <dt>Date</dt>
        <dd>March 15, 2025</dd>
      </div>
      <div class="kv-item">
        <dt>Customer</dt>
        <dd>Alex Chen</dd>
      </div>
      <div class="kv-item">
        <dt>Total</dt>
        <dd><strong>$1,249.00</strong></dd>
      </div>
      <div class="kv-item">
        <dt>Payment method</dt>
        <dd>Visa ending in 4242</dd>
      </div>
    </dl>
  </section>
</div>
```

```css
.detail-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--space-4);
  margin-bottom: var(--space-8);
}
.detail-header-info {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}
.detail-title {
  font-size: var(--text-xl);
  font-weight: 700;
}
.detail-actions {
  display: flex;
  gap: var(--space-2);
}
.detail-section + .detail-section {
  margin-top: var(--space-8);
  padding-top: var(--space-8);
  border-top: 1px solid var(--color-border);
}
.detail-section-title {
  font-size: var(--text-sm);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text-tertiary);
  margin-bottom: var(--space-4);
}
.kv-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: var(--space-4) var(--space-8);
}
.kv-item dt {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
  margin-bottom: var(--space-1);
}
.kv-item dd {
  font-size: var(--text-sm);
  color: var(--color-text-primary);
}
```

### Timeline / Activity Feed

```html
<ol class="timeline" aria-label="Activity history">
  <li class="timeline-item">
    <div class="timeline-marker timeline-marker--success" aria-hidden="true"></div>
    <div class="timeline-content">
      <p class="timeline-title"><strong>Order delivered</strong></p>
      <p class="timeline-description">Package received by Alex Chen</p>
      <time class="timeline-time" datetime="2025-03-15T14:30">Mar 15, 2:30 PM</time>
    </div>
  </li>
  <li class="timeline-item">
    <div class="timeline-marker" aria-hidden="true"></div>
    <div class="timeline-content">
      <p class="timeline-title">Out for delivery</p>
      <time class="timeline-time" datetime="2025-03-15T08:00">Mar 15, 8:00 AM</time>
    </div>
  </li>
  <li class="timeline-item">
    <div class="timeline-marker" aria-hidden="true"></div>
    <div class="timeline-content">
      <p class="timeline-title">Shipped from warehouse</p>
      <p class="timeline-description">Tracking: 1Z999AA10123456784</p>
      <time class="timeline-time" datetime="2025-03-13T11:00">Mar 13, 11:00 AM</time>
    </div>
  </li>
</ol>
```

```css
.timeline {
  list-style: none;
  padding: 0;
  position: relative;
}
.timeline-item {
  display: flex;
  gap: var(--space-4);
  padding-bottom: var(--space-6);
  position: relative;
}
/* Vertical line connecting items */
.timeline-item:not(:last-child)::before {
  content: '';
  position: absolute;
  left: 7px;
  top: 20px;
  bottom: 0;
  width: 2px;
  background: var(--color-border);
}
.timeline-marker {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  border: 2px solid var(--color-border-strong);
  background: var(--color-bg-surface);
  flex-shrink: 0;
  margin-top: 2px;
}
.timeline-marker--success {
  border-color: var(--color-success);
  background: var(--color-success);
}
.timeline-title {
  font-size: var(--text-sm);
  color: var(--color-text-primary);
}
.timeline-description {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  margin-top: var(--space-1);
}
.timeline-time {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
  margin-top: var(--space-1);
  display: block;
}
```

### Empty States

Empty states are crucial UX moments. Never show a blank page.

```html
<div class="empty-state">
  <div class="empty-state-illustration" aria-hidden="true">
    <svg viewBox="0 0 200 200"><!-- Illustration --></svg>
  </div>
  <h3 class="empty-state-title">No projects yet</h3>
  <p class="empty-state-description">
    Create your first project to start organizing your work and collaborating with your team.
  </p>
  <button class="btn btn-primary">Create a Project</button>
</div>
```

```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: var(--space-16) var(--space-8);
  max-width: 400px;
  margin: 0 auto;
}
.empty-state-illustration {
  width: 160px;
  height: 160px;
  margin-bottom: var(--space-6);
  color: var(--color-text-tertiary);
  opacity: 0.6;
}
.empty-state-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-2);
}
.empty-state-description {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  line-height: 1.6;
  margin-bottom: var(--space-6);
}
```

**Types of empty states:**
- **First use:** Guide users to take their first action ("Create your first project")
- **No results:** Explain why and suggest next steps ("No results for 'xyz'. Try a different search term.")
- **Error state:** Explain what went wrong and offer recovery ("Failed to load. Retry?")
- **Completed:** All items are done ("All caught up! No pending tasks.")

### Status Indicators

```html
<!-- Dot indicator -->
<span class="status-dot status-dot--online"></span>
<span>Online</span>

<!-- Badge indicator -->
<span class="badge badge-success">Active</span>

<!-- Inline status -->
<div class="status-inline">
  <span class="status-icon status-icon--warning" aria-hidden="true">!</span>
  <span>Payment pending</span>
</div>
```

```css
.status-dot {
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  vertical-align: middle;
}
.status-dot--online   { background: var(--color-success); }
.status-dot--offline  { background: var(--color-text-tertiary); }
.status-dot--busy     { background: var(--color-danger); }
.status-dot--away     { background: var(--color-warning); }

/* Pulsing animation for live status */
.status-dot--online {
  animation: pulse 2s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.status-inline {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-sm);
}
.status-icon {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  font-weight: 700;
  flex-shrink: 0;
}
.status-icon--warning {
  background: var(--color-warning-bg);
  color: var(--color-warning-text);
}
```

### Truncation & Show More

```html
<div class="truncate-container">
  <p class="truncate-text" data-truncated="true">
    This is a long description that gets truncated after a certain number of lines
    to keep the interface clean and consistent...
  </p>
  <button class="truncate-toggle">Show more</button>
</div>
```

```css
.truncate-text[data-truncated="true"] {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.truncate-toggle {
  background: none;
  border: none;
  color: var(--color-accent);
  font-size: var(--text-sm);
  cursor: pointer;
  padding: 0;
  margin-top: var(--space-1);
}
.truncate-toggle:hover {
  text-decoration: underline;
}
```

---

## Anti-Patterns

- **Blank empty states** — a white screen with no guidance
- **Walls of unstructured text** — use key-value pairs, lists, and sections
- **Burying important data** — primary status and key metrics should be immediately visible
- **Status communicated only by color** — always pair with text or icons
- **Identical list items** — add visual variation (featured items, icons, metadata)

---

## Accessibility Notes

- Use semantic `<dl>`, `<dt>`, `<dd>` for key-value displays
- Timelines should use `<ol>` for ordered events
- Status indicators need text alternatives (not just colored dots)
- `<time>` elements with `datetime` attributes for dates
- Truncated content must be expandable — don't hide content from screen readers

---

## Related Skills

- [Component Patterns](component-patterns.md) — badges, cards, tables
- [Visual Hierarchy](../core/visual-hierarchy.md) — structuring data for scanning
- [Content Strategy](../ux/content-strategy.md) — writing empty states and status text
- [Data-Heavy UI](../data-viz/data-heavy-ui.md) — large tables and complex data views

---

## Checklist

- [ ] Empty states have guidance and a CTA
- [ ] Key data is visible without scrolling
- [ ] Status uses text + color (not color alone)
- [ ] Key-value pairs use `<dl>` for semantics
- [ ] Truncated content can be expanded
- [ ] Timelines use ordered lists
- [ ] Detail views have clear section grouping
