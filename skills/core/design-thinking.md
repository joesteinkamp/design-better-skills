---
name: design-thinking
description: Framework for analyzing design context, choosing aesthetic direction, and making intentional design decisions before writing code.
category: core
related:
  - skills/core/visual-hierarchy.md
  - skills/core/typography.md
  - skills/core/color-systems.md
  - skills/core/spacing-and-layout.md
platforms: both
---

# Design Thinking

> Before writing a single line of CSS, understand the problem. Design thinking is the discipline of analyzing context, choosing a direction, and making every decision intentional. Skip this step and you'll produce generic, forgettable interfaces. Do it well and every design choice becomes defensible.

## Principles

1. **Design is problem-solving, not decoration.** Every visual choice should trace back to a user need or business goal. If you can't explain why an element looks the way it does, redesign it.

2. **Context determines everything.** A banking app and a skateboarding brand need fundamentally different interfaces even if they share the same components. The audience, purpose, and emotional tone shape every decision.

3. **Commit to a bold direction.** The enemy of good design is generic. A brutally minimal dashboard and a maximalist creative portfolio can both be excellent — the key is intentional commitment, not tentative half-measures.

4. **Design decisions must be defensible.** "It looked nice" is not a reason. "High contrast headlines with generous whitespace create a luxury feel that matches the brand's premium positioning" is a reason.

5. **Simplicity is the result of iteration, not the starting point.** Start with the full problem space, then ruthlessly cut. Premature simplicity leads to interfaces that look clean but don't actually work.

6. **Design for the daily user, not the demo.** The first impression matters, but the 500th session matters more. Prioritize efficiency and clarity for repeated use over flashy first-run experiences.

7. **Intentionality beats intensity.** Match implementation complexity to your aesthetic commitment. Maximalist designs need elaborate code with layered effects. Minimalist designs need precision and restraint. A minimalist design with half-hearted flourishes is worse than either extreme. See [`aesthetic-direction.md`](../aesthetics/aesthetic-direction.md) for commitment rules.

---

## Patterns

### 1. Context Analysis

Before any design work, answer these questions. Incomplete answers lead to generic output.

**User Profile**
- Who is the primary user? (age, technical skill, domain expertise, accessibility needs)
- What device and environment? (desktop at office, phone on subway, tablet on couch)
- What's their emotional state? (stressed and rushing, relaxed and browsing, anxious and uncertain)
- How often will they use this? (daily power user, weekly check-in, one-time setup)

**Task Analysis**
- What is the single most important action on this screen?
- What are the secondary actions?
- What information must the user see to make decisions?
- What can be hidden behind progressive disclosure?

**Constraints**
- Technical: framework, browser support, performance budget, offline requirements
- Brand: existing guidelines, tone of voice, color restrictions
- Regulatory: WCAG level, GDPR notices, financial disclosures
- Content: how much content, how dynamic, how unpredictable

**Design Brief Template:**

```
PURPOSE:    [What problem does this solve?]
USER:       [Who is the primary user and what do they need?]
CONTEXT:    [Where and how will this be used?]
TONE:       [What emotion should this evoke?]
AESTHETIC:  [What visual direction? See tone spectrum below]
CONSTRAINT: [Technical, brand, regulatory, or content limits]
SUCCESS:    [How do we know this design works?]
DIFFERENTIATOR: [What makes this memorable?]
```

### 2. Aesthetic Direction

Every interface needs a clear aesthetic point of view. Choose one direction and execute it fully. Mixing directions without intention creates visual confusion.

**The Tone Spectrum**

| Direction | Characteristics | Signals | Best For |
|-----------|----------------|---------|----------|
| **Brutally Minimal** | Maximum whitespace, monochrome, stark typography, almost nothing on screen | Confidence, exclusivity, focus | Luxury brands, developer tools, editorial, high-end SaaS |
| **Maximalist/Dense** | Rich color, layered information, multiple visual elements competing | Energy, excitement, abundance | Creative tools, social platforms, entertainment, news |
| **Editorial/Magazine** | Strong grid, dramatic type hierarchy, image-forward, column layouts | Authority, sophistication, storytelling | Media, blogs, portfolios, case studies |
| **Organic/Natural** | Soft edges, earth tones, flowing shapes, hand-drawn elements | Warmth, trust, sustainability | Wellness, food, eco brands, community platforms |
| **Retro-Futuristic** | Neon accents, dark backgrounds, monospace type, glowing elements, grid lines | Innovation, tech-forward, nostalgia | Gaming, crypto, developer tools, creative agencies |
| **Luxury/Refined** | Thin typography, muted palette, generous space, restrained animation | Premium, exclusive, tasteful | Fashion, finance, real estate, premium SaaS |
| **Playful/Toy-like** | Rounded shapes, bright primary colors, bouncy animations, large touch targets | Fun, approachable, friendly | Children's apps, onboarding, casual games, consumer apps |
| **Geometric/Art Deco** | Sharp angles, repeating patterns, gold accents, symmetry | Elegance, precision, heritage | Events, architecture firms, premium brands |
| **Brutalist/Raw** | Exposed structure, system fonts, visible borders, no decoration, raw HTML feel | Authenticity, anti-establishment, boldness | Art galleries, experimental projects, personal sites |
| **Industrial/Utilitarian** | Monospace, dense data, minimal color, functional above all | Efficiency, seriousness, no-nonsense | Admin panels, B2B tools, monitoring dashboards |
| **Glassmorphic/Depth** | Translucent surfaces, blur effects, layered cards, depth cues | Modern, polished, dimensional | Consumer dashboards, music apps, modern SaaS |
| **Soft/Pastel** | Low contrast, rounded corners, gentle gradients, light backgrounds | Calm, gentle, non-threatening | Health apps, meditation, baby products, note-taking |

**How to Choose:**
1. Start with the user's emotional context — a stressed user needs calm, a bored user needs energy
2. Match the brand's personality — a law firm is not playful, a toy store is not brutalist
3. Consider the content density — data-heavy screens need industrial, content-light screens can be minimal
4. Think about repeated use — daily-use interfaces favor restraint, occasional-use can be more expressive

### 3. Differentiation Strategies

Generic interfaces are forgettable. Distinctive interfaces build brand recognition and user delight. Here's how to make a design memorable:

**The "One Unforgettable Thing" Framework**

Every interface should have one element that someone would remember and describe to a colleague. Not everything needs to be unique — but one thing must be.

Options for the unforgettable element:
- **Typography**: An unexpected, characterful display font that defines the personality
- **Color**: A bold, non-obvious accent color (not blue, not purple-gradient)
- **Layout**: An asymmetric or unconventional spatial arrangement
- **Motion**: A signature animation or transition that feels ownable
- **Texture**: A background treatment, grain, pattern, or illustration style
- **Interaction**: A novel way to accomplish a common task

**Differentiation through Typography:**
```css
/* Generic (forgettable) */
font-family: Inter, sans-serif;

/* Distinctive (memorable) */
font-family: 'Fraunces', serif;           /* Soft, quirky serif */
font-family: 'Space Mono', monospace;      /* Techy, structured */
font-family: 'Instrument Serif', serif;    /* Elegant editorial */
font-family: 'Syne', sans-serif;           /* Bold, geometric */
font-family: 'Bricolage Grotesque', sans-serif; /* Warm, characterful */
```

**Differentiation through Color:**
```css
/* Generic (forgettable) */
--accent: #3b82f6; /* Blue. Every SaaS looks like this. */

/* Distinctive (memorable) */
--accent: #e11d48; /* Rose — bold, warm, energetic */
--accent: #059669; /* Emerald — fresh, natural, trustworthy */
--accent: #d97706; /* Amber — warm, inviting, premium */
--accent: #7c3aed; /* Violet — creative, modern, distinct */
--accent: #0891b2; /* Cyan — cool, clean, technical */
--accent: #dc2626; /* Red — urgent, powerful, passionate */
```

**Differentiation through Layout:**
```css
/* Generic: centered content, equal columns */
.layout { max-width: 1200px; margin: 0 auto; }

/* Distinctive: asymmetric with dramatic whitespace */
.layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 0;
  min-height: 100vh;
}
.layout-sidebar {
  padding: 4rem;
  position: sticky;
  top: 0;
  height: 100vh;
}
.layout-main {
  padding: 8rem 4rem 4rem 6rem; /* Asymmetric padding */
}
```

### 4. Extracting Direction from Vague Requirements

Users often provide incomplete briefs. Here's how to extract what you need:

**Vague request:** "Build me a landing page"
**Extracted brief:**
- PURPOSE: Convert visitors to sign-ups
- USER: First-time visitors, likely from a link or ad
- CONTEXT: Web, likely mobile-heavy traffic
- TONE: Needs to establish trust and communicate value quickly
- AESTHETIC: Start with editorial/magazine for storytelling, or minimal for focus
- CONSTRAINT: Must load fast (landing page = performance-critical)
- DIFFERENTIATOR: Ask about brand personality, or choose a bold typographic direction

**Vague request:** "Make a dashboard"
**Extracted brief:**
- PURPOSE: Monitor and act on data
- USER: Daily users who need efficiency over aesthetics
- CONTEXT: Primarily desktop, possibly with mobile check-in view
- TONE: Professional, trustworthy, data-confident
- AESTHETIC: Industrial/utilitarian for data-heavy, glassmorphic for consumer-facing
- CONSTRAINT: Must handle dense information without overwhelm
- DIFFERENTIATOR: Ask about the single most important metric, design around it

### 5. Decision Documentation

For every significant design choice, document the rationale. This prevents arbitrary changes later and helps collaborators understand intent.

**Decision Spec Format:**

```
DECISION: [What was chosen]
CONTEXT:  [What problem this solves]
OPTIONS:  [What alternatives were considered]
RATIONALE: [Why this option was selected]
TRADE-OFF: [What was sacrificed for this choice]
```

**Example:**
```
DECISION: Use a single-column layout with 640px max-width for the settings page
CONTEXT:  Settings contain form fields and toggles that users scan vertically
OPTIONS:  Two-column with sidebar nav, single column with anchor links, tabbed sections
RATIONALE: Single column matches the mental model of a vertical form; the page has
           only 12 settings, so sectioning adds complexity without reducing scroll
TRADE-OFF: Less spatial efficiency on wide screens; accepted because settings is
           a low-frequency page where clarity > density
```

---

## Anti-Patterns

### Designing Without Context
Building a UI before understanding who uses it, why, and where. Results in technically correct but emotionally wrong interfaces.

### Defaulting to Safe
Choosing Inter, blue accent, white background, rounded cards, subtle shadows because it's "clean." It's not clean — it's invisible. Nobody remembers invisible.

### Designing by Committee
Trying to please every stakeholder produces averaged-out, personality-free design. Good design has a point of view. Defend it.

### Cargo-Culting
Copying Stripe's design because Stripe looks good, without understanding that Stripe's choices serve Stripe's specific context (developer audience, financial trust, API documentation).

### Premature Polish
Perfecting border-radius and shadow values before the information architecture is right. Structure first, then aesthetics.

### Designing for the Screenshot
Optimizing for a beautiful static preview rather than the real usage: form validation errors, empty states, loading states, long content, internationalized text.

---

## Platform Considerations

### Web
- Viewport ranges from 320px to 3840px — design must adapt
- Input methods vary: mouse, touch, keyboard, voice
- Browser differences affect rendering — test across engines
- Performance varies enormously — design for slow connections too
- Users control font size — design must accommodate scaling

### iOS
- Users expect polish, smooth animations, and platform conventions
- Human Interface Guidelines set baseline expectations
- System gestures (swipe-back, pull-down-to-dismiss) are expected
- Dynamic Type means your layout must handle font size changes
- Safe areas (notch, home indicator) must be respected

### Android
- Material Design provides a strong baseline but isn't mandatory
- Device diversity is enormous — test on different screen densities
- Back button/gesture behavior must be consistent
- Adaptive design across phones, tablets, foldables, Chromebooks
- Users expect customization (themes, widgets)

### Cross-Platform
- **Converge on**: information architecture, content hierarchy, feature parity
- **Diverge on**: navigation patterns (tabs vs drawer), gestures, typography (system fonts), component styling (follow platform conventions)

---

## Accessibility Notes

- **Inclusive design starts here**, not at the end. Consider motor, visual, auditory, and cognitive differences in the context analysis phase.
- **Aesthetic direction must not compromise access.** A beautiful low-contrast design that's unreadable fails everyone.
- **Test with real constraints.** Navigate your design with keyboard only. Use a screen reader. Simulate color blindness. Zoom to 200%. If the experience degrades, the design thinking was incomplete.
- **Cognitive load is an accessibility concern.** Complex layouts, too many choices, and unclear hierarchy create barriers for users with cognitive differences.

---

## Related Skills

- [Visual Hierarchy](visual-hierarchy.md) — how to execute the hierarchy decisions made during design thinking
- [Typography](typography.md) — detailed guidance on the typographic choices identified here
- [Color Systems](color-systems.md) — building the color palette for your chosen aesthetic direction
- [Spacing & Layout](spacing-and-layout.md) — implementing the spatial composition strategy
- [Content Strategy](../ux/content-strategy.md) — writing the UI text that brings the design to life

---

## Checklist

- [ ] Context analysis complete: user, task, constraints, and tone are documented
- [ ] Aesthetic direction chosen and committed to (not "we'll figure it out later")
- [ ] Primary action on each screen is identified
- [ ] The "one unforgettable thing" is identified
- [ ] Design brief exists (even if informal)
- [ ] Decisions can be explained with rationale (not just "it looks good")
- [ ] Daily-use ergonomics considered (not just first-impression aesthetics)
- [ ] Accessibility constraints identified upfront
- [ ] Platform conventions understood for target platforms
