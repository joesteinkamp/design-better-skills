---
name: ai-design-skills
description: Comprehensive design knowledge base for creating exceptional web and mobile interfaces. Use this as the entry point when asked to design, build, or improve any user interface. Analyzes the design request and guides you to load the right specialized skills for the task.
category: orchestrator
platforms: both
---

# AI Design Skills — Master Orchestrator

> This is the entry point for all AI-assisted design work. Before writing any code, use this document to analyze the design request, choose an aesthetic direction, and identify which specialized skills to load. Good design is intentional — every decision should have a reason.

## The Three Layers of This Design Language

This repo is a **design language template**. It has three layers, and they are NOT interchangeable:

| Layer | Format | Purpose | Where |
|-------|--------|---------|-------|
| **1. Tokens** | DTCG JSON | The values: colors, spacing, typography, motion | [`examples/design-tokens.json`](examples/design-tokens.json) |
| **2. Component manifest** | JSON | The closed set of components, with props, states, slots, token bindings, and constraints | [`examples/component-manifest.json`](examples/component-manifest.json) |
| **3. Skills (this file + `skills/`)** | Markdown | The judgment: when to use what, what to refuse, how to compose | this file, [`skills/`](skills/) |

**Generation rules:**
- Every visual decision MUST resolve to a token in layer 1. No magic numbers, no inline colors.
- Every component MUST exist in layer 2. Do not invent components outside the manifest.
- Every aesthetic choice MUST be informed by layer 3. Default to the always-on foundation skills below.

If you are generating UI: load this file, then `examples/design-tokens.json`, then `examples/component-manifest.json`, then the task-specific skills from the table below.

## Design Analysis Framework

When asked to design or build any interface, work through these steps before writing code:

### 1. Understand the Context

- **Who** is the user? (developer, consumer, enterprise, child, elderly, expert, novice)
- **What** is the core task? (browse, create, analyze, communicate, purchase, learn)
- **Where** will it be used? (desktop, mobile, tablet, kiosk, TV, watch)
- **When** does speed matter? (real-time data, leisurely browsing, urgent action)
- **Why** does this interface exist? (what problem does it solve that nothing else does)

### 2. Choose an Aesthetic Direction

Commit to a bold, clear direction. Generic is the enemy. Pick one or blend intentionally:

| Direction | Character | Best For |
|-----------|-----------|----------|
| **Brutally minimal** | Stark, confident, lots of whitespace | Developer tools, luxury, editorial |
| **Maximalist chaos** | Dense, colorful, layered, energetic | Creative tools, youth brands, entertainment |
| **Retro-futuristic** | Neon, grids, monospace, CRT glow | Gaming, tech, cyberpunk aesthetics |
| **Organic/natural** | Soft edges, earth tones, flowing shapes | Wellness, food, sustainability |
| **Luxury/refined** | Thin type, generous space, muted palette | Fashion, finance, premium SaaS |
| **Playful/toy-like** | Rounded, bright, bouncy animations | Children, casual apps, onboarding |
| **Editorial/magazine** | Strong grid, dramatic type, image-forward | Media, blogs, portfolios |
| **Brutalist/raw** | Exposed structure, system fonts, no decoration | Art, experimental, statements |
| **Geometric/art deco** | Sharp angles, gold accents, symmetry | Events, architecture, premium brands |
| **Soft/pastel** | Low contrast, rounded, gentle gradients | Health, baby, meditation |
| **Industrial/utilitarian** | Dense, efficient, monochrome, data-first | Admin panels, B2B, operations |
| **Glassmorphic/depth** | Translucency, blur, layered surfaces | Dashboards, modern consumer apps |

### 3. Identify Design Concerns

Map your task to the skills you need to load. **Always-on foundation skills** (load for any task): `skills/aesthetics/aesthetic-direction.md`, `skills/quality/ai-slop-anti-patterns.md`, `skills/core/design-thinking.md`, `skills/quality/evaluation-criteria.md`. See `skills/meta/activation-strategy.md` for the full loading model.

| If your task involves... | Load these skills |
|--------------------------|-------------------|
| **Any design task (foundation)** | `skills/aesthetics/aesthetic-direction.md` + `skills/quality/ai-slop-anti-patterns.md` + `skills/quality/evaluation-criteria.md` |
| Landing pages, marketing, brand sites | `skills/aesthetics/hero-and-first-viewport.md` + `skills/aesthetics/differentiation.md` |
| Font selection | `skills/aesthetics/typography-pairings.md` + `skills/core/typography.md` |
| Prompting another AI to do design | `skills/meta/prompting-patterns.md` |
| Any interface design | `skills/core/design-thinking.md` + `skills/core/visual-hierarchy.md` |
| Choosing fonts | `skills/core/typography.md` |
| Color palette or dark mode | `skills/core/color-systems.md` |
| Page or component layout | `skills/core/spacing-and-layout.md` |
| Buttons, cards, modals, tables | `skills/ui/component-patterns.md` |
| Forms, inputs, validation | `skills/ui/form-design.md` |
| Navigation structure | `skills/ui/navigation-patterns.md` |
| Displaying data or content | `skills/ui/data-display.md` |
| Loading states, toasts, alerts | `skills/ui/feedback-and-status.md` |
| Onboarding, auth, checkout | `skills/ux/user-flows.md` |
| Content organization | `skills/ux/information-architecture.md` |
| Drag, swipe, keyboard controls | `skills/ux/interaction-patterns.md` |
| Writing UI text | `skills/ux/content-strategy.md` |
| Design tokens or theming | `skills/systems/design-tokens.md` + `examples/design-tokens.json` |
| Reusable component API | `skills/systems/component-api-design.md` |
| Defining or extending the component set | `skills/systems/component-manifest.md` + `examples/component-manifest.json` |
| Design system documentation | `skills/systems/documentation.md` |
| Multi-device support | `skills/responsive/responsive-strategy.md` |
| Mobile-first approach | `skills/responsive/mobile-first.md` |
| Responsive components | `skills/responsive/responsive-patterns.md` |
| iOS app or Safari experience | `skills/mobile/ios-design.md` |
| Android app or Chrome experience | `skills/mobile/android-design.md` |
| Mobile interaction patterns | `skills/mobile/mobile-ux-patterns.md` |
| Cross-platform consistency | `skills/mobile/cross-platform.md` |
| WCAG compliance | `skills/accessibility/accessibility-foundations.md` |
| Keyboard navigation | `skills/accessibility/keyboard-and-focus.md` |
| Screen reader support | `skills/accessibility/screen-reader.md` |
| Color contrast, reduced motion | `skills/accessibility/visual-accessibility.md` |
| Animations and transitions | `skills/motion/animation-principles.md` |
| Micro-interactions | `skills/motion/micro-interactions.md` |
| Page/route transitions | `skills/motion/page-transitions.md` |
| Charts and graphs | `skills/data-viz/chart-design.md` |
| Dashboards | `skills/data-viz/dashboard-design.md` |
| Data tables, large datasets | `skills/data-viz/data-heavy-ui.md` |
| Perceived speed, loading UX | `skills/performance/perceived-performance.md` |
| Font/image/layout performance | `skills/performance/design-for-performance.md` |

---

## Universal Design Principles

These apply to every interface regardless of platform or aesthetic:

### 1. Clarity Over Cleverness
Users should never wonder "what does this do?" or "where am I?" Every element must communicate its purpose. If something needs a tooltip to be understood, redesign it.

### 2. Consistency Creates Confidence
Same action = same appearance = same behavior, everywhere. Inconsistency erodes trust. Use design tokens to enforce consistency at scale.

### 3. Feedback is Mandatory
Every user action must produce visible feedback. Clicked a button? Show it. Submitted a form? Confirm it. Loading data? Show progress. Silence is the worst UX.

### 4. Progressive Disclosure
Show only what's needed at each step. Complexity should unfold gradually, not confront the user all at once. Defaults should be smart. Advanced options should be reachable but hidden.

### 5. Forgiveness Enables Exploration
Users should never fear making mistakes. Undo, confirmation dialogs for destructive actions, draft saving, and gentle error messages all reduce anxiety and encourage exploration.

### 6. Hierarchy Guides Attention
Not everything is equally important. Use size, color, contrast, position, and spacing to create a clear reading order. One primary action per screen. One focal point per section.

### 7. Accessibility is Not Optional
Every interface must be usable with keyboard only, screen readers, and under various visual conditions. Accessibility is not a feature — it's a quality bar.

---

## Anti-Patterns Index

**See [`skills/quality/ai-slop-anti-patterns.md`](skills/quality/ai-slop-anti-patterns.md) for the full, opinionated blacklist.**

### Anti-Convergence Clause
LLMs converge on recognizable defaults even when instructed to vary. These defaults are the fingerprint of AI-generated design. Reject them on sight:

- **Fonts to refuse:** Inter, Roboto, Arial, Space Grotesk, Montserrat, Lato (as defaults)
- **Colors to refuse:** Purple-to-blue gradients on white, generic SaaS blue accent, neutral gray scales
- **Layouts to refuse:** 3-column feature grid, pill clusters, stat strips, inset hero images, boxed promos
- **Patterns to refuse:** Universal 16px border-radius, subtle shadow on every card, every section wrapped in a card

### The Decardification Rule
**If removing the border, background, shadow, and radius doesn't hurt comprehension — it wasn't a card.** Most content doesn't need to be boxed. Cards exist for genuine grouping, not visual variety.

### Generic AI Aesthetics (Legacy List)
- Purple-to-blue gradients on white backgrounds
- Inter, Roboto, or Arial as the only font
- Identical card grids with rounded corners and subtle shadows
- Gray text on white backgrounds (#666 on #fff)
- Stock illustration styles (undraw, humaaans)
- "Hero section with headline, subtext, and CTA button" without any distinctive character
- Uniform 16px border-radius on everything
- Predictable 3-column feature grids
- Safe, unsurprising color palettes

### Structural Anti-Patterns
- Walls of text without visual breaks
- Every element the same visual weight
- Navigation deeper than 3 levels
- Modals on top of modals
- Infinite scroll without position memory
- Forms longer than 7 fields without grouping
- Disabled buttons without explanation
- Icons without labels (except universally understood ones)
- Hamburger menus on desktop

### Technical Anti-Patterns
- Fixed pixel sizes instead of relative units
- `!important` as a layout strategy
- Inline styles that override system tokens
- Z-index wars (random high numbers)
- Layout shift from late-loading content
- Missing focus indicators
- Contrast ratios below WCAG AA

---

## Quality Checklist

Before shipping any design, verify:

### Visual Quality
- [ ] Clear visual hierarchy — the eye knows where to go
- [ ] Consistent spacing using a defined scale
- [ ] Typography hierarchy is clear (heading/body/caption are distinct)
- [ ] Color palette is cohesive with sufficient contrast
- [ ] The design has a distinctive point of view (not generic)

### Functional Quality
- [ ] Every interactive element has hover, focus, active, and disabled states
- [ ] Loading states exist for all async operations
- [ ] Empty states are designed (not just blank space)
- [ ] Error states are helpful (explain what happened, how to fix)
- [ ] Success states confirm the action was completed

### Accessibility
- [ ] Keyboard navigation works through all interactive elements
- [ ] Focus indicators are visible
- [ ] Screen reader announces content correctly
- [ ] Color contrast meets WCAG AA (4.5:1 normal text, 3:1 large text)
- [ ] Interface works at 200% zoom
- [ ] Reduced motion preference is respected

### Responsive
- [ ] Works on 320px width (small phones)
- [ ] Works on 768px width (tablets)
- [ ] Works on 1024px+ width (desktop)
- [ ] Touch targets are at least 44x44px on mobile
- [ ] No horizontal scroll on any viewport
- [ ] Content is readable without zooming on mobile

### Performance
- [ ] No layout shift from late-loading content
- [ ] Images are appropriately sized and formatted
- [ ] Fonts load without FOUT/FOIT disruption
- [ ] Skeleton screens or loading indicators for content > 200ms
- [ ] Above-the-fold content loads first
