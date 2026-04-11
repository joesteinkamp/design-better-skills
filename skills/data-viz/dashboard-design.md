---
name: dashboard-design
description: KPI cards, filter placement, drill-down patterns, real-time data display, and dashboard layout.
category: data-viz
related:
  - skills/data-viz/chart-design.md
  - skills/data-viz/data-heavy-ui.md
  - skills/core/spacing-and-layout.md
  - skills/ux/information-architecture.md
platforms: both
---

# Dashboard Design

> A dashboard is an at-a-glance view of key information. Its job is to answer "how are we doing?" in seconds — not minutes. The best dashboards surface the most important metrics immediately, provide context for interpretation, and offer paths to drill deeper.

## Principles

1. **Overview first, zoom and filter, then details on demand.** (Shneiderman's mantra.) KPIs at the top, charts in the middle, tables at the bottom.
2. **One dashboard, one audience.** An executive dashboard and an operations dashboard show different data. Don't combine them.
3. **Context makes data meaningful.** A number alone means nothing. "$52K revenue" is data. "$52K revenue (+23% vs last month)" is insight.
4. **Limit to 5-7 key metrics.** More than that and users can't scan. Use drill-down for the rest.

---

## Patterns

### KPI Cards

```html
<div class="kpi-grid">
  <div class="kpi-card">
    <span class="kpi-label">Revenue</span>
    <span class="kpi-value">$52,400</span>
    <span class="kpi-trend kpi-trend--up">
      <svg aria-hidden="true"><use href="#icon-arrow-up" /></svg>
      +23% vs last month
    </span>
  </div>
  <div class="kpi-card">
    <span class="kpi-label">Active Users</span>
    <span class="kpi-value">12,847</span>
    <span class="kpi-trend kpi-trend--down">
      <svg aria-hidden="true"><use href="#icon-arrow-down" /></svg>
      -5% vs last month
    </span>
  </div>
</div>
```

```css
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: var(--space-4);
}
.kpi-card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
  padding: var(--space-5);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}
.kpi-label {
  font-size: var(--text-xs);
  font-weight: 500;
  color: var(--color-text-tertiary);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.kpi-value {
  font-size: var(--text-2xl);
  font-weight: 700;
  color: var(--color-text-primary);
  letter-spacing: -0.02em;
}
.kpi-trend {
  font-size: var(--text-xs);
  display: flex;
  align-items: center;
  gap: var(--space-1);
}
.kpi-trend--up { color: var(--color-success-text); }
.kpi-trend--down { color: var(--color-danger-text); }
.kpi-trend svg { width: 14px; height: 14px; }
```

### Dashboard Layout

```css
/* Standard dashboard grid */
.dashboard {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-6);
  max-width: 1400px;
  margin: 0 auto;
  padding: var(--space-6);
}

/* KPI row spans full width */
.dashboard-kpis {
  grid-column: 1 / -1;
}

/* Charts: flexible sizing */
.dashboard-chart-wide {
  grid-column: span 2;  /* Full width chart */
}
.dashboard-chart {
  grid-column: span 1;  /* Half width chart */
}

/* Table spans full width */
.dashboard-table {
  grid-column: 1 / -1;
}

/* Mobile: single column */
@media (max-width: 768px) {
  .dashboard {
    grid-template-columns: 1fr;
    padding: var(--space-4);
  }
  .dashboard-chart-wide,
  .dashboard-chart {
    grid-column: span 1;
  }
}
```

### Filter Bar

```html
<div class="filter-bar">
  <div class="filter-group">
    <select class="filter-select">
      <option>Last 7 days</option>
      <option>Last 30 days</option>
      <option>Last 90 days</option>
      <option>Custom range</option>
    </select>
    <select class="filter-select">
      <option>All regions</option>
      <option>North America</option>
      <option>Europe</option>
    </select>
  </div>
  <button class="btn btn-ghost btn-sm">
    <svg aria-hidden="true"><use href="#icon-download" /></svg>
    Export
  </button>
</div>
```

```css
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-4);
  padding: var(--space-4) 0;
  border-bottom: 1px solid var(--color-border);
  margin-bottom: var(--space-6);
}
.filter-group {
  display: flex;
  gap: var(--space-2);
}
.filter-select {
  padding: var(--space-2) var(--space-3);
  border: 1px solid var(--color-border);
  border-radius: 0.375rem;
  font-size: var(--text-sm);
  background: var(--color-bg-surface);
  color: var(--color-text-secondary);
}
```

### Drill-Down Pattern

1. KPI card → Click → Detailed chart view
2. Chart segment → Click → Filtered data table
3. Table row → Click → Individual detail view

Each level provides more detail while maintaining context (breadcrumb or back button).

### Real-Time Data

```css
/* Pulsing dot for live data */
.live-indicator {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
}
.live-dot {
  width: 8px;
  height: 8px;
  background: var(--color-success);
  border-radius: 50%;
  animation: livePulse 2s ease-in-out infinite;
}
@keyframes livePulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}
```

Rules for real-time data:
- Show "Last updated" timestamp
- Use subtle animation on value changes (not jarring full refreshes)
- Auto-refresh every 30-60 seconds (configurable)
- Don't animate charts on every data point — batch updates

---

## Anti-Patterns

- **Cramming 20 metrics on one screen** — limit to 5-7 KPIs; use drill-down for the rest
- **Numbers without context** — "1,247" means nothing; "1,247 users (+12%)" means something
- **Pie charts for everything** — use bar charts for comparison; pie only for parts-of-whole with few slices
- **No time range controls** — dashboards must be filterable by date range
- **Dashboard as data dump** — dashboards answer questions; data tables display data

---

## Accessibility Notes

- KPI trends need text labels (not just color and arrows)
- Filter controls must be keyboard-accessible
- Charts need data table alternatives
- Real-time updates should use `aria-live="polite"` (not assertive — too frequent)
- Live indicator needs text label ("Live" or "Real-time")

---

## Related Skills

- [Chart Design](chart-design.md) — chart types, axes, legends
- [Data-Heavy UI](data-heavy-ui.md) — tables and large datasets
- [Spacing & Layout](../core/spacing-and-layout.md) — grid layout for dashboards
- [Information Architecture](../ux/information-architecture.md) — dashboard IA

---

## Checklist

- [ ] KPIs at the top with trend context (vs. period)
- [ ] 5-7 key metrics maximum on one dashboard
- [ ] Time range filter available
- [ ] Drill-down paths from KPI → chart → table → detail
- [ ] Charts have appropriate types for the data
- [ ] Mobile layout stacks to single column
- [ ] Real-time data shows "last updated" timestamp
- [ ] All metrics are labeled and contextualized
