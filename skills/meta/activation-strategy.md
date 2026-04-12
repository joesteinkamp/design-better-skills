---
name: activation-strategy
description: Three-tier skill loading model — which skills are always-on, glob-triggered, or agent-requested. Inspired by Cursor-Designer.
category: meta
related:
  - skills/meta/prompting-patterns.md
platforms: both
---

# Activation Strategy

> Not every skill should load for every task. This knowledge base has 46+ skills totaling tens of thousands of lines. Loading all of them consumes context without benefit. This skill defines when each skill should activate.

## Principles

1. **Always-on skills are the foundation.** The orchestrator and highest-leverage rules (design thinking, AI slop blacklist) must be present for any design task.
2. **Glob-triggered skills match file context.** When editing `*.tsx`, load component patterns. When editing `*.svg`, load iconography. Match the skill to the work.
3. **Agent-requested skills are specialized.** Mobile, data viz, performance, specific aesthetics — loaded only when the task explicitly calls for them.
4. **Loading is cheap when targeted, expensive when indiscriminate.** Prefer a small, precise set over a large, permissive one.

---

## The Three Tiers

### Tier 1: Always-On (Foundation)

These skills should be loaded for any design task. They establish the thinking framework and highest-leverage constraints.

- **`SKILL.md`** (root orchestrator) — entry point, skill selection guide
- **`skills/quality/ai-slop-anti-patterns.md`** — negative constraints that apply universally
- **`skills/core/design-thinking.md`** — context analysis framework
- **`skills/aesthetics/aesthetic-direction.md`** — commitment to an aesthetic before coding
- **`skills/quality/evaluation-criteria.md`** — self-critique rubric for final review

Total: ~5 files. Always present.

### Tier 2: Glob-Triggered (Context-Matched)

Load automatically based on what the user is editing. Use file glob patterns.

| Glob Pattern | Skills to Load |
|-------------|----------------|
| `*.html`, `*.tsx`, `*.jsx`, `*.vue`, `*.svelte` | `skills/ui/component-patterns.md`, `skills/core/visual-hierarchy.md`, `skills/core/spacing-and-layout.md` |
| `*.css`, `*.scss`, `*.sass` | `skills/core/typography.md`, `skills/core/color-systems.md`, `skills/systems/design-tokens.md` |
| `*.svg`, `**/icons/**` | `skills/aesthetics/differentiation.md` (icon system as differentiator) |
| `**/tailwind.config.*`, `**/theme.*` | `skills/systems/design-tokens.md`, `skills/core/color-systems.md` |
| `**/forms/**`, `*Form.tsx`, `*Input.tsx` | `skills/ui/form-design.md`, `skills/accessibility/accessibility-foundations.md` |
| `**/*.test.tsx`, `**/a11y/**` | `skills/accessibility/accessibility-foundations.md`, `skills/accessibility/keyboard-and-focus.md`, `skills/accessibility/screen-reader.md` |
| `**/mobile/**`, `**/native/**`, `*.swift`, `*.kt` | `skills/mobile/ios-design.md`, `skills/mobile/android-design.md`, `skills/mobile/mobile-ux-patterns.md` |
| `**/dashboard/**`, `**/charts/**`, `**/viz/**` | `skills/data-viz/chart-design.md`, `skills/data-viz/dashboard-design.md`, `skills/data-viz/data-heavy-ui.md` |
| `**/animations/**`, `**/motion/**`, `**/*.lottie` | `skills/motion/animation-principles.md`, `skills/motion/micro-interactions.md` |

### Tier 3: Agent-Requested (Specialized)

Loaded only when the task explicitly calls for them. These are heavier, more specific skills.

Load when user request mentions:
- **Hero / landing page** → `skills/aesthetics/hero-and-first-viewport.md`
- **Typography / fonts** → `skills/aesthetics/typography-pairings.md`
- **Responsive / mobile-first** → `skills/responsive/responsive-strategy.md`, `skills/responsive/mobile-first.md`
- **User flow / onboarding / auth** → `skills/ux/user-flows.md`, `skills/ux/content-strategy.md`
- **Navigation / IA / sitemap** → `skills/ux/information-architecture.md`, `skills/ui/navigation-patterns.md`
- **Performance / Core Web Vitals** → `skills/performance/perceived-performance.md`, `skills/performance/design-for-performance.md`
- **Page transitions / route animations** → `skills/motion/page-transitions.md`
- **Component library / design system** → `skills/systems/component-api-design.md`, `skills/systems/documentation.md`
- **Prompting / meta / workflow** → `skills/meta/prompting-patterns.md`

---

## Activation Script

For a given task, select skills using this flow:

```
1. Always load Tier 1 (5 files).
2. Scan task context (file paths, code being edited).
3. For each glob pattern that matches, load the associated Tier 2 skills.
4. Scan user's request text for Tier 3 triggers.
5. Load matched Tier 3 skills.
6. Deduplicate. Proceed.
```

---

## Example Activations

### Task: "Build a landing page for a coffee subscription service"

**Activated skills:**
- Tier 1: orchestrator, anti-patterns, design-thinking, aesthetic-direction, evaluation-criteria
- Tier 3 (from "landing page"): hero-and-first-viewport, typography-pairings
- Glob (when generating HTML/CSS): component-patterns, visual-hierarchy, typography, color-systems, spacing-and-layout

### Task: "Fix the accessibility issues in our form"

**Activated skills:**
- Tier 1: orchestrator, anti-patterns, design-thinking, aesthetic-direction, evaluation-criteria
- Glob (from `*Form.tsx`): form-design, accessibility-foundations
- Tier 3 (from "accessibility"): keyboard-and-focus, screen-reader, visual-accessibility

### Task: "Add animations to our dashboard"

**Activated skills:**
- Tier 1: orchestrator, anti-patterns, design-thinking, aesthetic-direction, evaluation-criteria
- Glob (from dashboard context): chart-design, dashboard-design, data-heavy-ui
- Tier 3 (from "animations"): animation-principles, micro-interactions, page-transitions

### Task: "Redesign our iOS settings screen"

**Activated skills:**
- Tier 1: orchestrator, anti-patterns, design-thinking, aesthetic-direction, evaluation-criteria
- Glob (from iOS context): ios-design, android-design (for cross-platform awareness), mobile-ux-patterns, cross-platform
- Additional: form-design (settings = forms), accessibility-foundations

---

## What to Skip (Usually)

For most design tasks, these are NOT needed:
- Platform-specific skills when working cross-platform on web
- Data-viz skills on non-data interfaces
- Performance skills during initial composition (add during polish)
- Documentation skill unless explicitly building a design system
- Mobile-specific skills on desktop-first work

---

## Override: "Load Everything"

Sometimes the full context is needed — major redesigns, architectural decisions, or when evaluating a design comprehensively. In those cases:

> "Load all skills from skills/ directory recursively."

This consumes significant context. Use sparingly.

---

## Anti-Patterns

- **Loading all skills by default** — wastes context; produces noisier recommendations
- **Hardcoding a fixed skill set** — misses context-specific needs
- **Ignoring Tier 1** — shipping without the quality rails produces AI slop
- **Over-specializing Tier 2** — if glob patterns are too narrow, skills don't load when they should
- **Loading based on recency** — "I loaded X recently so I'll keep it" isn't a strategy

---

## Related Skills

- [Prompting Patterns](prompting-patterns.md) — how to structure prompts once skills are loaded
- [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) — always-on quality gate
- [Evaluation Criteria](../quality/evaluation-criteria.md) — always-on final check

---

## Checklist

- [ ] Tier 1 skills are loaded for the current task
- [ ] Glob patterns have been scanned for Tier 2 matches
- [ ] User request scanned for Tier 3 keyword triggers
- [ ] Skills that don't apply are NOT loaded (context conservation)
- [ ] If the task is a major redesign, override to "load all" if needed
