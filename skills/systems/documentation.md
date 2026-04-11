---
name: documentation
description: Design system documentation patterns, usage guidelines, do/don't examples, and component docs structure.
category: systems
related:
  - skills/systems/design-tokens.md
  - skills/systems/component-api-design.md
platforms: both
---

# Design System Documentation

> Documentation is the interface to your design system. If developers can't find how to use a component, they'll build their own. Good docs are scannable, example-driven, and opinionated — they don't just show what's possible, they recommend what's best.

## Principles

1. **Examples first, API reference second.** Developers copy-paste examples; they read API docs only when stuck.
2. **Show do/don't patterns.** Opinions prevent misuse better than rules. Visual do/don't pairs communicate instantly.
3. **One source of truth.** Docs live next to code. If they drift, the code wins.
4. **Progressive disclosure.** Quick start → common patterns → full API reference → edge cases.

---

## Patterns

### Component Doc Structure

```markdown
# Button

> Buttons trigger actions. Use the right variant for the right emphasis level.

## Quick Start
[Code example of the most common usage]

## Variants
### Primary / Secondary / Ghost / Danger
[Visual example of each with code]

## Sizes
### Small / Medium / Large
[Visual example of each]

## States
### Default / Hover / Focus / Active / Disabled / Loading
[Visual example of each state]

## Props / API
| Prop | Type | Default | Description |
|------|------|---------|-------------|
| variant | 'primary' \| 'secondary' \| 'ghost' \| 'danger' | 'primary' | Visual style |
| size | 'sm' \| 'md' \| 'lg' | 'md' | Button size |
| disabled | boolean | false | Disable interaction |

## Do / Don't
✅ Use primary for the single main action per screen
❌ Don't use multiple primary buttons in the same section

✅ Use specific labels: "Save changes", "Delete project"
❌ Don't use vague labels: "OK", "Submit", "Click here"

## Accessibility
- Uses <button> element (not <div> or <a>)
- Focus ring visible for keyboard users
- Loading state announced via aria-busy

## Related
- [Form Design] — buttons in form contexts
- [Feedback] — button loading and success states
```

### Do / Don't Visual Patterns

```html
<div class="doc-dos-donts">
  <div class="doc-do">
    <div class="doc-example">
      <!-- Good example rendered here -->
      <button class="btn btn-primary">Save Changes</button>
    </div>
    <p class="doc-label doc-label--do">✓ Do</p>
    <p class="doc-caption">Use specific, action-oriented labels</p>
  </div>
  <div class="doc-dont">
    <div class="doc-example">
      <!-- Bad example rendered here -->
      <button class="btn btn-primary">Submit</button>
    </div>
    <p class="doc-label doc-label--dont">✗ Don't</p>
    <p class="doc-caption">Avoid vague, generic labels</p>
  </div>
</div>
```

### Token Documentation

```markdown
# Color Tokens

## Semantic Colors
| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| --color-text-primary | gray-900 | gray-50 | Headings, key text |
| --color-text-secondary | gray-600 | gray-400 | Body text, descriptions |
| --color-accent | blue-500 | blue-400 | Interactive elements, links |

## Usage Guidelines
- Always use semantic tokens in components, never global tokens
- Dark mode is handled automatically via semantic tokens
- Test all color combinations for WCAG AA contrast
```

### Migration Guide Template

```markdown
# Migrating from v2 to v3

## Breaking Changes
1. `Button` variant prop renamed: `type` → `variant`
2. Spacing tokens renamed: `--spacing-*` → `--space-*`

## Step-by-Step
1. Find and replace: `type="primary"` → `variant="primary"`
2. Update token references (see mapping table below)

## Token Mapping
| v2 | v3 |
|----|-----|
| --spacing-sm | --space-2 |
| --spacing-md | --space-4 |
```

---

## Anti-Patterns

- **No examples** — API tables without copy-paste examples
- **Outdated docs** — documentation that doesn't match current implementation
- **No do/don't guidance** — showing what's possible without recommending what's best
- **Dense walls of text** — docs should be scannable, not verbose

---

## Related Skills

- [Design Tokens](design-tokens.md) — the tokens to document
- [Component API Design](component-api-design.md) — the APIs to document

---

## Checklist

- [ ] Every component has a doc page with examples
- [ ] Do/Don't patterns included for common misuse cases
- [ ] API reference table with types, defaults, and descriptions
- [ ] Docs live near code (single source of truth)
- [ ] Migration guides exist for breaking changes
- [ ] Token documentation includes usage guidelines
