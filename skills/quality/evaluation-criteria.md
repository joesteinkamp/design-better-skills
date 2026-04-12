---
name: evaluation-criteria
description: Self-critique rubric for AI to evaluate its own design output before shipping. Catches AI slop, aesthetic drift, and missed differentiation.
category: quality
related:
  - skills/quality/ai-slop-anti-patterns.md
  - skills/aesthetics/aesthetic-direction.md
  - skills/aesthetics/differentiation.md
  - skills/aesthetics/hero-and-first-viewport.md
platforms: both
---

# Evaluation Criteria

> Before declaring a design complete, run it through this rubric. AI tends to stop at "looks clean" — this skill pushes past that into "is this intentional, distinctive, and correct?" Apply this as a final checkpoint on any design work.

## Principles

1. **"Clean" is the AI trap.** When a design looks "clean and modern," it's probably converged on category defaults. Clean isn't the goal; committed is.
2. **Every criterion is binary.** Either you can name the aesthetic (yes/no), either the brand is hero-grade (yes/no). Hedging is the enemy.
3. **Failing any criterion should trigger revision, not excuse.** "I couldn't think of a better font" is not a pass. Go back and think harder.

---

## The Rubric

Run every answer through this checklist. Any "no" requires a fix or a deliberate, defensible reason.

### 1. Aesthetic Commitment

- [ ] **Can I name the aesthetic in one word?** (Brutalist / Editorial / Maximalist / etc.)
- [ ] **Would a viewer name the same aesthetic in 2 seconds?**
- [ ] **Is there zero cross-tone contamination?** (No playful rounded corners on a brutalist design, no corporate sans on a luxury page)
- [ ] **Does the implementation complexity match the aesthetic?** (Maximalist = elaborate code; Minimalist = precision and restraint)

### 2. Differentiation

- [ ] **Can I describe the design in one sentence using SPECIFIC choices** (not words like "clean" or "modern")?
- [ ] **Is there one memorable element visible in the first viewport?**
- [ ] **Does that differentiator appear at least 3 times throughout the design?**
- [ ] **Would someone describe the design to a colleague?** (If not, it's forgettable.)
- [ ] **Brand-identity embed test:** if I removed the logo, would the design still feel like this specific brand?

### 3. AI Slop Avoidance

- [ ] **No blacklisted fonts** (Inter, Roboto, Arial, Space Grotesk, Montserrat, Lato as defaults)
- [ ] **No purple-to-blue gradient backgrounds**
- [ ] **No pill clusters floating near the hero**
- [ ] **No stat strip of three big numbers**
- [ ] **No 3-column feature grid with identical cards**
- [ ] **No universal 16px border-radius**
- [ ] **No default subtle drop shadow on every element**
- [ ] **No "Supercharge/Revolutionize your X" copy**
- [ ] **Not every section wrapped in a card**

### 4. Hero & Composition

- [ ] **Hero reads as a composition, not a dashboard of UI blocks**
- [ ] **Brand has hero-grade treatment on branded pages** (not relegated to nav)
- [ ] **Hero extends to viewport edges** (no inset margin moat)
- [ ] **One primary CTA in hero** (not two competing buttons)
- [ ] **Hero typography scales to the composition** (at least 3x body text)

### 5. Section Discipline

- [ ] **Each section has one clear purpose** (not kitchen-sink sections)
- [ ] **Each section has one headline and one supporting sentence max**
- [ ] **No section is a dump of 6 unrelated elements**
- [ ] **Sections read like chapters, not info-dumps**

### 6. Typography

- [ ] **Weight contrast is extreme** (not all-medium)
- [ ] **Size contrast is extreme** (hero at least 3x body)
- [ ] **No more than 2-3 font families**
- [ ] **Display font is intentionally chosen** (not the AI default)
- [ ] **Body text is 16px minimum at all viewports**

### 7. Color

- [ ] **Palette is committed** (one dominant direction, not safe neutrals)
- [ ] **Accent color is not default blue**
- [ ] **Color is used with discipline** (not sprinkled everywhere)
- [ ] **All text meets WCAG AA contrast** (4.5:1 normal, 3:1 large)
- [ ] **Color is not the only signal** for important states

### 8. Spacing & Layout

- [ ] **Spacing comes from a defined scale** (no magic pixel values)
- [ ] **Decardification check:** removing border/bg/shadow wouldn't hurt comprehension
- [ ] **Content width is constrained for readability** (max 65ch on prose)
- [ ] **Whitespace is intentional** (not just "leftover space")

### 9. Motion

- [ ] **Each animation has a clear purpose** (feedback, orientation, delight)
- [ ] **One orchestrated page-load sequence** (not scattered micro-animations)
- [ ] **Only `transform` and `opacity` animated** (no layout-triggering properties)
- [ ] **`prefers-reduced-motion` respected**
- [ ] **No pulsing-glow-on-CTA desperation**

### 10. Accessibility

- [ ] **Works with keyboard only**
- [ ] **Focus indicators visible**
- [ ] **Semantic HTML used** (button for actions, a for links)
- [ ] **Images have alt text**
- [ ] **Color contrast passes WCAG AA**
- [ ] **Layout works at 200% zoom**

### 11. Responsive

- [ ] **No horizontal scroll at 320px viewport**
- [ ] **Touch targets are 44px+ on mobile**
- [ ] **Mobile-first CSS architecture**
- [ ] **Tables become cards on mobile** (not tiny squeezed tables)
- [ ] **Modals become bottom sheets on mobile**

### 12. Performance

- [ ] **Images have width/height** (prevents layout shift)
- [ ] **Fonts use `font-display: swap`**
- [ ] **No render-blocking resources**
- [ ] **Critical content loads first**

---

## The Single Most Important Question

> **If I removed all the copy, could someone tell this design apart from 10 other AI-generated designs in the same category?**

If the answer is no — back to the aesthetic commitment step. The design hasn't differentiated.

---

## How to Use This Rubric

### During design
After writing the first pass, run through each category. Flag every "no."

### Before shipping
Do a full rubric check. Any "no" answers either:
1. Get fixed, OR
2. Get explicitly documented as a deliberate trade-off with reasoning

### In review
Use as a feedback framework: "The aesthetic is brutally minimal (section 1 passes). Differentiation is weak — I can describe this as 'monochrome minimal site' but not more specifically. Let's amplify one element."

---

## Common Failures and Fixes

| Failure | Symptom | Fix |
|---------|---------|-----|
| No aesthetic commitment | "It's clean and modern" | Pick one aesthetic from the taxonomy; commit |
| Weak differentiation | Can't describe specifically | Amplify one element (type, color, layout, motion) |
| AI slop creep | Purple gradient hero with Inter | Purge blacklisted choices; rebuild |
| Kitchen-sink sections | Each section has 5+ elements | One-purpose rule; split or delete |
| Safe typography | All-medium weight, conservative scale | Extreme weight + size contrast |
| Inset hero | Hero has equal margin all sides | Edge-to-edge composition |
| Dashboard thinking | Hero arranged like a form | Composition thinking — what's the single impression? |
| Weak brand signaling | Logo small in nav, generic headline shouts | Brand IS the hero on brand pages |

---

## Self-Critique Script

When reviewing your own output, talk through it explicitly:

> "The aesthetic is [name]. I can tell because [specific signals]. The primary differentiator is [element], which appears in [places]. I've avoided [specific blacklisted patterns]. The hero is composed, not arranged — specifically, [how]. Each section has one purpose: [list]. Typography weights and sizes create extreme contrast: [values]. Color is committed to [direction], with [accent] used [pattern]."

If any part of that script requires hedging or vague language, fix the design.

---

## Related Skills

- [AI Slop Anti-Patterns](ai-slop-anti-patterns.md) — the blacklist this rubric checks against
- [Aesthetic Direction](../aesthetics/aesthetic-direction.md) — the commitment this rubric verifies
- [Differentiation](../aesthetics/differentiation.md) — the memorable element this rubric looks for
- [Hero & First Viewport](../aesthetics/hero-and-first-viewport.md) — composition rules this rubric checks

---

## Checklist

- [ ] All 12 rubric categories reviewed
- [ ] Any "no" answers have explicit, defensible reasoning OR have been fixed
- [ ] Single-most-important-question answered "yes": design is distinguishable from 10 similar AI outputs
- [ ] Self-critique script runs without hedging
