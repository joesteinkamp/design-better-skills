---
name: component-api-design
description: Component prop design, variants, composition patterns, and framework-agnostic component thinking.
category: systems
related:
  - skills/ui/component-patterns.md
  - skills/systems/design-tokens.md
  - skills/systems/component-manifest.md
  - skills/systems/documentation.md
platforms: both
---

# Component API Design

> A component API is the contract between the component and its consumer. Well-designed APIs are predictable, composable, and hard to misuse. They use sensible defaults so the simple case is simple, and offer escape hatches for complex cases.

This skill teaches the principles behind a good component API. Once you have the principles, encode the resulting components as enumerated entries in a [component manifest](component-manifest.md) — that's the machine-checkable contract a generator consumes. See [`examples/component-manifest.json`](../../examples/component-manifest.json) for the canonical format.

## Principles

1. **Sensible defaults.** A component with zero props should render something useful. `<Button>Save</Button>` should work without specifying size, variant, or color.
2. **Variants over booleans.** `variant="primary"` is clearer than `primary={true} secondary={false}`. Booleans create impossible states (`primary` and `secondary` both true).
3. **Composition over configuration.** Instead of `<Card title="..." subtitle="..." image="...">`, prefer `<Card><CardImage /><CardTitle /></Card>`.  Composition is more flexible and harder to outgrow.
4. **Consistent naming.** If buttons use `size="sm"`, inputs should too. If cards use `variant`, alerts should too. Same concept = same prop name.

---

## Patterns

### Variant Props (Not Booleans)

```html
<!-- ✅ Variant: clear, mutually exclusive -->
<button class="btn" data-variant="primary">Save</button>
<button class="btn" data-variant="secondary">Cancel</button>
<button class="btn" data-variant="danger">Delete</button>

<!-- ❌ Booleans: what if both are true? -->
<button class="btn primary">Save</button>
```

**Standard variant names:**
- `variant`: visual style (primary, secondary, ghost, danger)
- `size`: dimensions (sm, md, lg)
- `state`: interactive state (default, hover, active, disabled, loading)

### Size System

Consistent across all components:

```css
/* All components share the same size tokens */
.btn-sm, .input-sm, .badge-sm  { height: 32px; font-size: 0.8125rem; padding: 0 0.75rem; }
.btn-md, .input-md, .badge-md  { height: 40px; font-size: 0.875rem;  padding: 0 1rem; }
.btn-lg, .input-lg, .badge-lg  { height: 48px; font-size: 1rem;      padding: 0 1.5rem; }
```

A button `size="md"` should be the same height as an input `size="md"` so they align when placed side by side.

### Composition Pattern

```html
<!-- Composable: flexible, extensible -->
<div class="card">
  <img class="card-image" src="..." alt="...">
  <div class="card-body">
    <span class="card-eyebrow">Category</span>
    <h3 class="card-title">Title</h3>
    <p class="card-description">Description</p>
  </div>
  <div class="card-footer">
    <button class="btn btn-sm">Action</button>
  </div>
</div>

<!-- vs. Configured: limited, rigid -->
<div class="card"
  data-image="..."
  data-eyebrow="Category"
  data-title="Title"
  data-description="Description"
  data-action-label="Action">
</div>
```

Composition lets consumers:
- Reorder sections
- Omit sections
- Add custom sections
- Use any component inside slots

### Polymorphic Elements

A component that can render as different HTML elements:

```html
<!-- Renders as <button> by default -->
<div class="btn btn-primary">Save</div>

<!-- Can also be an <a> -->
<a href="/next" class="btn btn-primary">Continue</a>

<!-- Framework example: as prop -->
<!-- <Button as="a" href="/next">Continue</Button> -->
```

CSS classes work on any element. The styling is separate from the semantics.

### State Management

```css
/* Component states via data attributes or classes */
.btn[disabled],
.btn[aria-disabled="true"] {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn[aria-busy="true"] {
  cursor: wait;
}

.input[aria-invalid="true"] {
  border-color: var(--color-danger);
}

/* Interactive states via pseudo-classes */
.btn:hover { /* hover style */ }
.btn:active { /* pressed style */ }
.btn:focus-visible { /* keyboard focus */ }
```

---

## Anti-Patterns

- **Boolean soup** — `<Button primary large disabled loading>` — use `variant`, `size`, and state props
- **God components** — a component with 20+ props that tries to do everything
- **Inconsistent prop names** — `size` on buttons but `scale` on inputs and `dimension` on cards
- **Prop-driven layout** — `<Card layout="horizontal">` — use CSS or separate components instead
- **Exposing internal implementation** — `<Button _internalPadding={12}>` leaks abstraction

---

## Accessibility Notes

- Component APIs should enforce accessibility: require `aria-label` for icon-only buttons
- Disabled state: use `aria-disabled` for screen reader visibility, `disabled` for full prevention
- Loading state: use `aria-busy="true"` to announce to screen readers

---

## Related Skills

- [Component Patterns](../ui/component-patterns.md) — visual implementation of components
- [Design Tokens](design-tokens.md) — tokens powering component styles
- [Component Manifest](component-manifest.md) — encoding the API as a machine-checkable contract
- [Documentation](documentation.md) — documenting component APIs

---

## Checklist

- [ ] Components work with zero props (sensible defaults)
- [ ] Variants used instead of boolean props
- [ ] Size system is consistent across all components
- [ ] Composition preferred over configuration
- [ ] Prop names are consistent across the system
- [ ] All states handled: default, hover, focus, active, disabled, loading, error
- [ ] Accessibility requirements enforced at the API level
