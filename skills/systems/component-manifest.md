---
name: component-manifest
description: Define the closed set of components in a design language as a structured contract. The manifest tells AI generators which components exist, what props/variants/states are allowed, and which design tokens each component binds to. Without a manifest, AI invents components — which is the consistency failure design systems are meant to prevent.
category: systems
related:
  - skills/systems/design-tokens.md
  - skills/systems/component-api-design.md
  - skills/systems/documentation.md
platforms: both
---

# Component Manifest

> A component manifest is the **enumerated contract** that lists every component permitted in your design language, its public API, and its token bindings. It turns "describe a button" into "look up Button in the manifest." This is the layer that closes the gap between design tokens (values) and design judgment (skills) — without it, AI generators drift into ad-hoc components on every request.

A canonical starter lives at [`examples/component-manifest.json`](../../examples/component-manifest.json) and references [`examples/design-tokens.json`](../../examples/design-tokens.json).

## Principles

1. **The manifest is closed.** If a component is not in the manifest, it does not exist. Generators MUST refuse to invent a `<FancyHero>` component when only `Card`, `Button`, and `Heading` are declared. To add a component, extend the manifest first; then implement.
2. **Variants, sizes, and states are enumerated.** No open-ended strings. `variant: "primary" | "secondary" | "ghost" | "danger"` — not `variant: string`. Open enums let generators invent values; closed enums force decisions.
3. **Token bindings are explicit.** Each component declares which semantic tokens it consumes for each role (background, foreground, border, radius, padding, motion). Components MUST NOT reach into the primitive tier of `design-tokens.json`.
4. **Slots are typed.** A `Card` slot named `footer` declares `accepts: ["Button", "Link", "Badge"]`. Generators may not stuff arbitrary children into slots.
5. **Constraints are first-class.** Hard rules ("at most one primary Button per view", "do not nest Cards") sit alongside the API. Constraints are how the manifest expresses design judgment in machine-checkable form.
6. **One manifest per design language.** One file, one source of truth. Sub-systems (marketing site, app shell) should consume the same manifest, not fork it.

---

## Patterns

### Minimum viable component entry

Every component entry should declare these fields:

```json
{
  "ComponentName": {
    "description": "One-line purpose statement.",
    "element": "button",
    "polymorphic": ["button", "a"],
    "props":   { /* enums with defaults */ },
    "states":  ["default", "hover", "focus", "active", "disabled"],
    "slots":   { "children": { "accepts": ["text"], "optional": false } },
    "tokens":  { /* semantic-tier bindings, organized by role and size */ },
    "accessibility": { "role": "...", "requires": [ /* hard rules */ ] },
    "constraints":   [ /* design rules generators must respect */ ]
  }
}
```

### Token bindings reference the semantic tier

```json
"tokens": {
  "background":      "{color.semantic.action.primary.background}",
  "backgroundHover": "{color.semantic.action.primary.backgroundHover}",
  "foreground":      "{color.semantic.action.primary.foreground}",
  "shape": {
    "radius":      "{dimension.radius.md}",
    "borderWidth": "{dimension.border.thin}"
  },
  "spacing": {
    "sm": { "paddingX": "{dimension.space.3}", "paddingY": "{dimension.space.1}" },
    "md": { "paddingX": "{dimension.space.4}", "paddingY": "{dimension.space.2}" },
    "lg": { "paddingX": "{dimension.space.6}", "paddingY": "{dimension.space.3}" }
  }
}
```

The `{...}` syntax matches DTCG token aliases — the same references resolve in both files. A transformer (Style Dictionary, Tokens Studio) can resolve manifest bindings against `design-tokens.json` to produce CSS, Swift, Compose, etc.

### Constraints encode design judgment

Constraints are short, declarative rules. They are how a manifest expresses the *opinions* from the skills layer:

```json
"constraints": [
  "At most one Button[variant=primary] per visible view.",
  "Do not nest Cards inside Cards.",
  "Apply the decardification rule before reaching for Card."
]
```

Generators that consume the manifest should treat constraints as MUST-level rules. A linter can also parse them.

### Slots, not configuration

Prefer composable slots over flat configuration props. The manifest declares what each slot accepts:

```json
"slots": {
  "media":  { "accepts": ["Image", "Video"], "optional": true },
  "header": { "accepts": ["text", "Heading", "Badge"], "optional": true },
  "body":   { "accepts": ["text", "*"], "optional": false },
  "footer": { "accepts": ["Button", "Link", "Badge"], "optional": true }
}
```

`accepts: ["*"]` is an explicit escape hatch — use it sparingly, and only where genuine flexibility is needed.

### Versioning the manifest

```json
{
  "$schema": "./component-manifest.schema.json",
  "version": "0.1.0",
  "tokens":  "./design-tokens.json",
  "components": { /* ... */ }
}
```

Treat the manifest as a public API. Bump major version on breaking changes (renaming a variant, removing a component); minor on additive changes (new component, new variant); patch on token rebindings that don't change shape.

---

## Anti-Patterns

- **Open enums.** `variant: string` lets generators invent `variant: "fancy"`. Always enumerate.
- **Unbound prop sprawl.** A `Button` with 22 boolean props is a god component — see `component-api-design.md`. Manifest entries should be tight.
- **Inline token values.** `"background": "#3a63e0"` defeats the manifest. Always alias to `design-tokens.json`.
- **Splitting the manifest by surface.** "App manifest" + "marketing manifest" leads to drift. One language, one manifest.
- **Implicit components.** Documenting `Button` and `Card` while letting generators emit `<HeroSection>` ad hoc. The manifest is closed; if it's not declared, refuse to render it.
- **Constraints in prose only.** "Use one primary button per page" buried in docs is invisible to generators. Put it in `constraints` so it travels with the contract.

---

## Authoring Workflow

1. Pick the smallest viable component set (10–25 components is plenty to start). Avoid pre-emptively cataloging components you don't yet need.
2. For each component, enumerate variants, sizes, and states. Refuse to ship `variant: string`.
3. Bind every visual property to a token in `design-tokens.json` (semantic tier).
4. Add accessibility requirements as MUST rules.
5. Add design constraints — the rules from your skills layer that generators must obey.
6. Validate: can a generator instantiate every component using only this manifest plus the tokens? If it needs additional knowledge, that knowledge belongs in the manifest.

---

## Related Skills

- [Design Tokens](design-tokens.md) — the value layer the manifest binds to
- [Component API Design](component-api-design.md) — the principles that shape each entry's API
- [Documentation](documentation.md) — generating human-readable docs from the manifest

---

## Checklist

- [ ] One canonical `component-manifest.json` exists and is referenced from the README
- [ ] Every component declares `props`, `states`, `slots`, `tokens`, `accessibility`, `constraints`
- [ ] All variant/size/tone props use closed enums with defaults
- [ ] Every token binding references the semantic tier of `design-tokens.json` (no inline values, no primitive references)
- [ ] Every interactive component declares default, hover, focus, active, disabled states
- [ ] Constraints capture the design rules generators must respect
- [ ] Manifest is versioned; breaking changes bump the major version
