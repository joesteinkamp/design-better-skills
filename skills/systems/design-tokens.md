---
name: design-tokens
description: Token architecture, naming conventions, DTCG-formatted source of truth, CSS custom properties, multi-theme support, and token organization.
category: systems
related:
  - skills/core/color-systems.md
  - skills/core/typography.md
  - skills/core/spacing-and-layout.md
  - skills/systems/component-api-design.md
  - skills/systems/component-manifest.md
platforms: both
---

# Design Tokens

> Design tokens are the single source of truth for design decisions — colors, spacing, typography, elevation, motion — encoded as named variables. They bridge design and code, enable theming, and ensure consistency across an entire product.

A canonical, DTCG-formatted starter lives at [`examples/design-tokens.json`](../../examples/design-tokens.json). Treat that file as the spec format you fill in for your design language; the CSS examples below illustrate how those tokens render at the consumption layer.

## Source of Truth: DTCG JSON

The canonical token file uses the [W3C Design Tokens Community Group](https://design-tokens.github.io/community-group/format/) format. A leaf token has `$value` and `$type`; aliases use `{group.subgroup.token}` references; groups can carry a `$description`.

```json
{
  "color": {
    "primitive": {
      "accent": {
        "500": { "$value": "#3a63e0", "$type": "color" },
        "600": { "$value": "#2a4cc2", "$type": "color" }
      }
    },
    "semantic": {
      "action": {
        "primary": {
          "background":      { "$value": "{color.primitive.accent.500}", "$type": "color" },
          "backgroundHover": { "$value": "{color.primitive.accent.600}", "$type": "color" }
        }
      }
    }
  }
}
```

Why DTCG: it's framework-neutral (transformers like Style Dictionary, Terrazzo, and Tokens Studio consume it directly to emit CSS, Swift, Compose, Tailwind config, etc.) and it's the format the component manifest expects when binding component properties to tokens.

## Principles

1. **Three tiers: global → semantic → component.** Raw values (blue-500) map to semantic roles (color-accent) which map to component usage (button-bg). Never skip tiers.
2. **Semantic names over descriptive names.** `--color-danger` not `--color-red`. Semantics survive rebranding; descriptions don't. In component code, never write `text-white` or `bg-blue-500` — always reach for semantic tokens like `text-foreground` or `bg-accent`. Direct color classes leak implementation into consumers.
3. **Tokens are the API of your design system.** Changing a token changes every component that uses it. This is power — and responsibility.
4. **Every magic number is a missing token.** If you wrote `padding: 13px`, you need a token.

---

## Patterns

### Three-Tier Architecture

```css
/* ── Tier 1: Global tokens (raw palette) ── */
:root {
  --blue-50: hsl(210, 100%, 97%);
  --blue-500: hsl(210, 90%, 50%);
  --blue-600: hsl(210, 90%, 42%);
  --blue-700: hsl(210, 90%, 35%);
  --gray-50: hsl(220, 20%, 98%);
  --gray-100: hsl(220, 16%, 95%);
  --gray-900: hsl(220, 16%, 12%);
  --space-4: 1rem;
  --space-6: 1.5rem;
  --radius-md: 0.5rem;
}

/* ── Tier 2: Semantic tokens (meaning) ── */
:root {
  --color-accent: var(--blue-500);
  --color-accent-hover: var(--blue-600);
  --color-text-primary: var(--gray-900);
  --color-bg-surface: #ffffff;
  --color-border: var(--gray-100);
  --padding-component: var(--space-6);
  --radius-component: var(--radius-md);
}

/* ── Tier 3: Component tokens (specific usage) ── */
:root {
  --btn-bg: var(--color-accent);
  --btn-bg-hover: var(--color-accent-hover);
  --btn-padding: var(--space-4) var(--space-6);
  --btn-radius: var(--radius-component);
  --card-bg: var(--color-bg-surface);
  --card-border: var(--color-border);
  --card-radius: var(--radius-component);
  --card-padding: var(--padding-component);
}
```

### Token Categories

```css
:root {
  /* Color */
  --color-*

  /* Typography */
  --font-family-*       /* font-display, font-body, font-mono */
  --font-size-*         /* text-xs through text-4xl */
  --font-weight-*       /* regular, medium, semibold, bold */
  --line-height-*       /* tight, normal, relaxed */
  --letter-spacing-*    /* tight, normal, wide */

  /* Spacing */
  --space-*             /* 0 through 32 */

  /* Size */
  --width-*             /* container widths */
  --height-*            /* component heights */

  /* Border */
  --radius-*            /* sm, md, lg, full */
  --border-width-*      /* thin, medium, thick */

  /* Shadow / Elevation */
  --shadow-*            /* sm, md, lg, xl */

  /* Motion */
  --duration-*          /* fast, normal, slow */
  --easing-*            /* default, in, out, in-out, spring */

  /* Z-index */
  --z-*                 /* base through max */
}
```

### Multi-Theme Support

```css
/* Light theme (default) */
:root, [data-theme="light"] {
  --color-bg-page: var(--gray-50);
  --color-bg-surface: #ffffff;
  --color-text-primary: var(--gray-900);
  --color-text-secondary: hsl(220, 10%, 36%);
  --color-border: var(--gray-100);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.08);
}

/* Dark theme */
[data-theme="dark"] {
  --color-bg-page: hsl(220, 18%, 8%);
  --color-bg-surface: hsl(220, 16%, 12%);
  --color-text-primary: hsl(220, 12%, 93%);
  --color-text-secondary: hsl(220, 10%, 62%);
  --color-border: hsl(220, 12%, 20%);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.4);
}

/* High contrast */
[data-theme="high-contrast"] {
  --color-text-primary: #000000;
  --color-text-secondary: hsl(220, 12%, 20%);
  --color-border: hsl(220, 14%, 40%);
}
```

### Naming Conventions

```
Pattern: --{category}-{property}-{variant}

Color:    --color-accent, --color-accent-hover, --color-text-primary
Spacing:  --space-4, --space-8
Font:     --font-family-body, --font-size-lg
Shadow:   --shadow-sm, --shadow-md
Radius:   --radius-sm, --radius-md
Motion:   --duration-fast, --easing-default
Z-index:  --z-modal, --z-toast
```

Rules:
- Use kebab-case
- Category prefix groups related tokens
- Avoid platform-specific values in names (not `--space-16px`)
- T-shirt sizing for scales: xs, sm, md, lg, xl (or numeric: 1, 2, 3...)
- Semantic naming at tier 2+ (--color-danger, not --color-red)

---

## Anti-Patterns

- **Skipping the semantic tier** — using `var(--blue-500)` directly in components; impossible to theme
- **Too many tokens** — creating tokens for one-off values defeats the purpose; tokens should be reused
- **Inconsistent naming** — mixing `--btn-color` and `--color-button` and `--buttonColor`
- **Tokens that never change** — if a value is truly constant (like `border-radius: 50%` for circles), it may not need a token
- **Hard-coded values alongside tokens** — defeats the system; everything should reference tokens

---

## Accessibility Notes

- Theme tokens must maintain WCAG AA contrast in all themes
- High-contrast theme should be available as a token override
- Motion tokens should respect `prefers-reduced-motion`
- Token values should use relative units (rem, em) for text sizing

---

## Related Skills

- [Color Systems](../core/color-systems.md) — color token construction
- [Typography](../core/typography.md) — font tokens
- [Spacing & Layout](../core/spacing-and-layout.md) — spacing tokens
- [Component API Design](component-api-design.md) — using tokens in component APIs
- [Component Manifest](component-manifest.md) — enumerated component contract that binds to these tokens

---

## Checklist

- [ ] Canonical tokens file exists in DTCG JSON format (see `examples/design-tokens.json`)
- [ ] Three-tier token architecture (primitive → semantic → component)
- [ ] All design decisions encoded as tokens (no magic numbers)
- [ ] Semantic naming used at tier 2+; components only consume tier 2 or tier 3
- [ ] Dark mode implemented via token overrides
- [ ] All tokens use relative units where appropriate
- [ ] Token names follow consistent naming convention
- [ ] Tokens documented with intended usage
- [ ] Component manifest references tokens via DTCG aliases, not inline values
