# Design Language Template

A template for specifying a **design language** that AI can read, generate from, and lint against. It bundles three layers that together close the gap from values to judgment:

1. **Tokens** — a DTCG-formatted source of truth for colors, spacing, typography, motion, etc. → [`examples/design-tokens.json`](examples/design-tokens.json)
2. **Component manifest** — the enumerated, closed set of components with prop schemas, states, slots, token bindings, and constraints. → [`examples/component-manifest.json`](examples/component-manifest.json)
3. **Skills** — opinionated guidance the AI loads on demand: aesthetic direction, anti-slop, component patterns, accessibility, motion, and more. → [`SKILL.md`](SKILL.md) and [`skills/`](skills/)

Fork this repo, replace the example tokens and components with your design language's canonical decisions, edit the skills to reflect your house style and refusals, and you have a portable specification any AI agent can consume.

## How to Use

- **As a template**: fork this repo, then customize `examples/design-tokens.json`, `examples/component-manifest.json`, and the skills under `skills/quality/` and `skills/aesthetics/` to match your design language.
- **General design tasks**: Load `SKILL.md` (the master orchestrator) — it analyzes your request and guides you to the right skills.
- **Specific design areas**: Load individual skill files directly for focused guidance.
- **Multiple concerns**: Load several related skills together (each is 800–1500 lines, designed to fit in AI context windows).

## Specification Files

These files are the canonical, machine-readable parts of the design language. AI generators should treat them as authoritative.

| File | Purpose |
|------|---------|
| [`examples/design-tokens.json`](examples/design-tokens.json) | DTCG-formatted token source of truth (primitive → semantic tiers) |
| [`examples/component-manifest.json`](examples/component-manifest.json) | Enumerated component contract with props, states, slots, token bindings, and constraints |
| [`skills/quality/ai-slop-anti-patterns.md`](skills/quality/ai-slop-anti-patterns.md) | Explicit refusals — fonts, gradients, layouts, patterns to reject |
| [`skills/aesthetics/aesthetic-direction.md`](skills/aesthetics/aesthetic-direction.md) | The 12-tone aesthetic taxonomy — pick one identity before generating |

## Skill Index

### Aesthetics (Commit to a Direction)
| Skill | Description |
|-------|-------------|
| [Aesthetic Direction](skills/aesthetics/aesthetic-direction.md) | 12-tone taxonomy with commitment rules — pick one aesthetic before coding |
| [Typography Pairings](skills/aesthetics/typography-pairings.md) | Aesthetic-specific font palettes with anti-convergence rules |
| [Differentiation](skills/aesthetics/differentiation.md) | The "one unforgettable element" framework |
| [Hero & First Viewport](skills/aesthetics/hero-and-first-viewport.md) | Composition rules and hero-grade brand signaling |

### Quality (Avoid AI Slop)
| Skill | Description |
|-------|-------------|
| [AI Slop Anti-Patterns](skills/quality/ai-slop-anti-patterns.md) | Explicit blacklists — fonts, colors, layouts, patterns to refuse |
| [Evaluation Criteria](skills/quality/evaluation-criteria.md) | Self-critique rubric to catch slop before shipping |

### Meta (How to Use These Skills)
| Skill | Description |
|-------|-------------|
| [Prompting Patterns](skills/meta/prompting-patterns.md) | Atomic instructions, Lego modularity, starter prompts |
| [Activation Strategy](skills/meta/activation-strategy.md) | Three-tier loading — always-on / glob-triggered / agent-requested |

### Core
| Skill | Description |
|-------|-------------|
| [Design Thinking](skills/core/design-thinking.md) | Context analysis, aesthetic direction, differentiation strategies |
| [Visual Hierarchy](skills/core/visual-hierarchy.md) | Eye flow, emphasis, Gestalt principles, scanning patterns |
| [Typography](skills/core/typography.md) | Type scales, font pairing, fluid type, readability |
| [Color Systems](skills/core/color-systems.md) | Palettes, dark mode, semantic tokens, theme architecture |
| [Spacing & Layout](skills/core/spacing-and-layout.md) | Grid systems, whitespace, density, spatial composition |

### UI Components
| Skill | Description |
|-------|-------------|
| [Component Patterns](skills/ui/component-patterns.md) | Buttons, cards, modals, tables, lists, badges |
| [Form Design](skills/ui/form-design.md) | Inputs, validation, multi-step forms, error states |
| [Navigation Patterns](skills/ui/navigation-patterns.md) | Nav bars, sidebars, tabs, command palette, breadcrumbs |
| [Data Display](skills/ui/data-display.md) | Detail views, timelines, empty states, status indicators |
| [Feedback & Status](skills/ui/feedback-and-status.md) | Toasts, alerts, progress indicators, skeleton screens |

### UX
| Skill | Description |
|-------|-------------|
| [User Flows](skills/ux/user-flows.md) | Onboarding, authentication, checkout, error recovery |
| [Information Architecture](skills/ux/information-architecture.md) | Content structure, hierarchy, wayfinding, IA principles |
| [Interaction Patterns](skills/ux/interaction-patterns.md) | Click, hover, drag, swipe, keyboard shortcuts |
| [Content Strategy](skills/ux/content-strategy.md) | Microcopy, error messages, CTAs, empty state copy |

### Design Systems
| Skill | Description |
|-------|-------------|
| [Design Tokens](skills/systems/design-tokens.md) | DTCG token architecture, naming conventions, theme mapping |
| [Component API Design](skills/systems/component-api-design.md) | Props, variants, slots, composition patterns |
| [Component Manifest](skills/systems/component-manifest.md) | Enumerated component contract — closed set of components with token bindings |
| [Documentation](skills/systems/documentation.md) | Design system docs, usage guidelines, do/don't patterns |

### Responsive
| Skill | Description |
|-------|-------------|
| [Responsive Strategy](skills/responsive/responsive-strategy.md) | Breakpoints, fluid vs adaptive, container queries |
| [Mobile First](skills/responsive/mobile-first.md) | Progressive enhancement, content priority, touch targets |
| [Responsive Patterns](skills/responsive/responsive-patterns.md) | Responsive tables, navigation, grids, modals |

### Mobile
| Skill | Description |
|-------|-------------|
| [iOS Design](skills/mobile/ios-design.md) | Human Interface Guidelines, SF Symbols, iOS patterns |
| [Android Design](skills/mobile/android-design.md) | Material Design 3, dynamic color, Android patterns |
| [Mobile UX Patterns](skills/mobile/mobile-ux-patterns.md) | Bottom sheets, gestures, pull-to-refresh, offline-first |
| [Cross-Platform](skills/mobile/cross-platform.md) | Shared patterns, platform divergences, when to adapt |

### Accessibility
| Skill | Description |
|-------|-------------|
| [Accessibility Foundations](skills/accessibility/accessibility-foundations.md) | WCAG, semantic HTML, ARIA, landmark roles |
| [Keyboard & Focus](skills/accessibility/keyboard-and-focus.md) | Tab order, focus traps, skip links, roving tabindex |
| [Screen Reader](skills/accessibility/screen-reader.md) | Live regions, announcements, landmarks, hidden text |
| [Visual Accessibility](skills/accessibility/visual-accessibility.md) | Contrast, color blindness, reduced motion, zoom |

### Motion
| Skill | Description |
|-------|-------------|
| [Animation Principles](skills/motion/animation-principles.md) | Timing, easing, purpose-driven animation, restraint |
| [Micro-Interactions](skills/motion/micro-interactions.md) | Hover effects, toggles, loading states, success animations |
| [Page Transitions](skills/motion/page-transitions.md) | Route transitions, FLIP technique, View Transitions API |

### Data Visualization
| Skill | Description |
|-------|-------------|
| [Chart Design](skills/data-viz/chart-design.md) | Chart type selection, axes, legends, accessible charts |
| [Dashboard Design](skills/data-viz/dashboard-design.md) | KPI cards, filters, drill-down, real-time data display |
| [Data-Heavy UI](skills/data-viz/data-heavy-ui.md) | Large tables, virtual scroll, bulk actions, search/filter |

### Performance
| Skill | Description |
|-------|-------------|
| [Perceived Performance](skills/performance/perceived-performance.md) | Skeleton screens, optimistic UI, progressive loading |
| [Design for Performance](skills/performance/design-for-performance.md) | Font loading, image optimization, CLS prevention |

## Skill File Format

Every skill follows a consistent structure:

```
---
name: skill-name
description: One-line description
category: core | ui | ux | systems | responsive | mobile | accessibility | motion | data-viz | performance
related: [list of related skill paths]
platforms: web | mobile | both
---

# Title
> Summary

## Principles — Opinionated, actionable guidelines
## Patterns — Implementations with inline code
## Anti-Patterns — What to avoid and why
## Platform Considerations — Web/iOS/Android specifics
## Accessibility Notes — Key a11y considerations
## Related Skills — Links to companion skills
## Checklist — Quality verification items
```

## Customizing the Template

This repo is meant to be forked and adapted. Typical customization order:

1. **Replace `examples/design-tokens.json`** with your design language's canonical token values. Preserve the DTCG structure and the primitive → semantic tier split.
2. **Replace `examples/component-manifest.json`** with your enumerated component set. Bind every component to your tokens via `{group.subgroup.token}` aliases. Treat the manifest as closed — generators must refuse components not in it.
3. **Edit `skills/aesthetics/aesthetic-direction.md`** to reflect the aesthetic identity you've committed to (or trim the taxonomy down to your one).
4. **Edit `skills/quality/ai-slop-anti-patterns.md`** to encode your house refusals (banned fonts, banned patterns, banned color combinations).
5. **Add or trim skills** in `skills/` to match the surfaces you care about (e.g., remove `mobile/` if you're web-only).

To add a new skill:
1. Create a markdown file in the appropriate `skills/` subdirectory
2. Follow the skill file format above
3. Add cross-references to related skills (both in YAML frontmatter and inline)
4. Update this README's skill index
5. Update `SKILL.md` orchestrator references
