---
name: chart-design
description: Chart type selection, axis design, legend placement, color usage, and accessible chart patterns.
category: data-viz
related:
  - skills/data-viz/dashboard-design.md
  - skills/core/color-systems.md
  - skills/accessibility/visual-accessibility.md
platforms: both
---

# Chart Design

> Charts translate numbers into visual insight. The right chart makes a trend obvious; the wrong chart obscures it. Chart design is about choosing the right visualization for the data, then removing everything that doesn't serve understanding.

## Principles

1. **Data first, decoration never.** Every element in a chart should encode data or help interpret it. Remove gridlines, borders, and effects that don't add information.
2. **Choose chart type by relationship.** Comparison → bar. Trend → line. Proportion → pie/donut (one only). Distribution → histogram. Correlation → scatter.
3. **Labels over legends when possible.** Direct labels on data points are faster to read than cross-referencing a legend.
4. **Accessible by default.** Never rely on color alone. Use patterns, direct labels, or distinct shapes.

---

## Patterns

### Chart Type Selection

| Data Relationship | Chart Type | When to Use |
|-------------------|-----------|-------------|
| **Comparison** | Horizontal bar | Comparing categories (revenue by product) |
| **Trend over time** | Line chart | Showing change over continuous time |
| **Part of whole** | Donut / stacked bar | Showing percentages (max 5-6 slices) |
| **Distribution** | Histogram | Showing frequency across ranges |
| **Correlation** | Scatter plot | Comparing two variables |
| **Ranking** | Horizontal bar (sorted) | Showing ordered values |
| **Composition over time** | Stacked area | Showing how parts change over time |
| **Single value** | KPI card / gauge | Showing one key metric with context |

### Axis Design

```css
.chart-axis-label {
  font-size: 0.75rem;
  fill: var(--color-text-tertiary);
  font-weight: 400;
}
.chart-axis-title {
  font-size: 0.8125rem;
  fill: var(--color-text-secondary);
  font-weight: 500;
}
.chart-gridline {
  stroke: var(--color-border);
  stroke-width: 1;
  stroke-dasharray: 4 4;
  opacity: 0.5;
}
```

Rules:
- Y-axis starts at zero for bar charts (truncated axes mislead)
- Line charts can have non-zero baselines when showing change
- Label every 3-5 gridlines (not every one — too dense)
- Use abbreviated formats: "10K" not "10,000"
- Time axis: adapt granularity to range (hours for a day, months for a year)

### Color in Charts

```css
/* Categorical palette: distinct, colorblind-safe */
:root {
  --chart-1: hsl(210, 80%, 50%);  /* Blue */
  --chart-2: hsl(30, 90%, 55%);   /* Orange */
  --chart-3: hsl(150, 60%, 40%);  /* Green */
  --chart-4: hsl(340, 70%, 50%);  /* Pink */
  --chart-5: hsl(270, 60%, 55%);  /* Purple */
  --chart-6: hsl(50, 85%, 50%);   /* Yellow */
}

/* Sequential palette: single hue, varying lightness */
:root {
  --chart-seq-1: hsl(210, 80%, 85%);  /* Lightest = lowest value */
  --chart-seq-2: hsl(210, 80%, 70%);
  --chart-seq-3: hsl(210, 80%, 55%);
  --chart-seq-4: hsl(210, 80%, 40%);
  --chart-seq-5: hsl(210, 80%, 25%);  /* Darkest = highest value */
}
```

### Accessible Charts

```html
<!-- SVG chart with ARIA and patterns -->
<figure role="img" aria-label="Monthly revenue: Jan $45K, Feb $52K, Mar $61K">
  <svg class="chart" viewBox="0 0 400 200">
    <!-- Bars with patterns for colorblind users -->
    <rect x="20" y="80" width="60" height="120" fill="var(--chart-1)" />
    <rect x="100" y="60" width="60" height="140" fill="var(--chart-2)">
      <pattern id="stripe"><!-- Stripe pattern --></pattern>
    </rect>
    <!-- Direct labels: better than legend -->
    <text x="50" y="75" class="chart-label">$45K</text>
    <text x="130" y="55" class="chart-label">$52K</text>
  </svg>
  <!-- Screen reader alternative -->
  <table class="sr-only">
    <caption>Monthly Revenue</caption>
    <tr><th>Month</th><th>Revenue</th></tr>
    <tr><td>January</td><td>$45,000</td></tr>
    <tr><td>February</td><td>$52,000</td></tr>
    <tr><td>March</td><td>$61,000</td></tr>
  </table>
</figure>
```

### Tooltips

```css
.chart-tooltip {
  position: absolute;
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  padding: var(--space-3);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  font-size: var(--text-sm);
  pointer-events: none;
  z-index: var(--z-popover);
  white-space: nowrap;
}
```

Tooltip content: label, value, and context (vs. previous period, % of total).

### Responsive Charts

```css
.chart-container {
  width: 100%;
  aspect-ratio: 16 / 9;  /* Maintain proportion */
  min-height: 200px;
}

@media (max-width: 640px) {
  .chart-container {
    aspect-ratio: 4 / 3;  /* Taller on mobile */
  }
  /* Horizontal bar → use fewer labels on mobile */
  /* Rotate axis labels if needed */
}
```

---

## Anti-Patterns

- **3D charts** — distort data perception; always use 2D
- **Pie charts with 10+ slices** — unreadable; use a bar chart instead
- **Truncated Y-axis on bar charts** — makes small differences look dramatic
- **Rainbow color palettes** — not colorblind-safe; use a curated palette
- **Chart junk** — gradients, shadows, decorative borders that don't encode data
- **Missing zero baseline on bar charts** — bars must start at zero to be honest

---

## Accessibility Notes

- Provide a data table alternative (visible or `sr-only`) for screen readers
- Use `role="img"` with `aria-label` on chart containers
- Never rely on color alone — use patterns, labels, or shapes
- Tooltips should be keyboard-accessible (focusable data points)
- High contrast mode must keep chart elements visible

---

## Related Skills

- [Dashboard Design](dashboard-design.md) — chart placement and layout
- [Color Systems](../core/color-systems.md) — palette construction for data viz
- [Visual Accessibility](../accessibility/visual-accessibility.md) — contrast and color blindness

---

## Checklist

- [ ] Chart type matches the data relationship
- [ ] Direct labels used where possible (over legends)
- [ ] Color palette is colorblind-safe
- [ ] Data table alternative exists for screen readers
- [ ] Y-axis starts at zero for bar charts
- [ ] Tooltips show label, value, and context
- [ ] Charts are responsive (maintain aspect ratio)
- [ ] No 3D effects, gradients, or chart junk
