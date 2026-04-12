---
name: prompting-patterns
description: How to structure design prompts for AI — atomic instructions, Lego modularity, isolated-dimension layering, and starter prompts per aesthetic.
category: meta
related:
  - skills/meta/activation-strategy.md
  - skills/aesthetics/aesthetic-direction.md
  - skills/quality/ai-slop-anti-patterns.md
platforms: both
---

# Prompting Patterns

> This is a meta-skill about how to prompt AI for design work. Different prompt structures produce dramatically different quality. This skill documents the patterns that actually work, drawn from Anthropic's Cookbook, Lovable's Prompting Bible, and OpenAI's GPT-5.4 playbook.

## Principles

1. **Atomic instructions over mega-prompts.** "Change the headline font to Fraunces" works better than "redesign the page to feel editorial." Break big asks into small operations.
2. **Lego modularity: layer narrow prompts.** Typography-only prompt + color-only prompt + motion-only prompt combined produce better output than one all-inclusive brief.
3. **Real content over lorem ipsum.** AI optimizes for the content it sees. Placeholder content produces placeholder design.
4. **Negative constraints outperform positive guidance.** "Don't use Inter" is more effective than "choose a distinctive font."
5. **Low-reasoning first, high-reasoning for polish.** Fast mode for scaffolding; deep mode for refinement and critique.

---

## Pattern 1: Atomic Instructions

Instead of one big ask, sequence small ones.

### Weak (mega-prompt):
> "Build me a beautiful, modern landing page for a coffee subscription service. Make it feel premium and editorial with great typography and a unique layout. Include a hero, features, testimonials, and footer."

This produces generic output because every instruction is vague ("beautiful," "modern," "unique").

### Strong (atomic sequence):

**Prompt 1 — Aesthetic commitment:**
> "Design a landing page for a coffee subscription service. The aesthetic is editorial/magazine. Use Fraunces for display, Söhne for body. Palette: cream `hsl(35, 30%, 96%)` background, `hsl(20, 20%, 15%)` text, oxblood `hsl(0, 50%, 30%)` accent. No cards."

**Prompt 2 — Composition:**
> "Hero: full viewport. Magazine-cover layout — massive wordmark 'CRAFT' at 18vw taking the left 60%. Right 40%: image of coffee beans. Below: single sentence tagline in 1.5rem Söhne, max 20 words."

**Prompt 3 — Section after section:**
> "Next section: single large image of the subscription box, edge-to-edge. One line of text below: 'Delivered every Tuesday.' Nothing else in this section."

Each prompt is specific, scoped, and verifiable.

---

## Pattern 2: Isolated-Dimension Layering

From Anthropic's Cookbook: offer AI isolated prompt blocks for each dimension, layerable.

```
<typography_block>
  Display: Fraunces Variable (100-900)
  Body: Söhne Breit (400, 600)
  Scale: hero clamp(5rem, 15vw, 18rem), h1 3rem, body 1rem
  Weight contrast: hero 900, body 400 — extreme
  Letter-spacing: -0.04em on display
</typography_block>

<color_block>
  Background: hsl(35, 30%, 96%)
  Text primary: hsl(20, 20%, 15%)
  Text secondary: hsl(20, 10%, 45%)
  Accent: hsl(0, 50%, 30%) (oxblood)
  Used only for: primary CTA, section break markers, footer accent
</color_block>

<layout_block>
  No cards. Content lives directly on the page.
  Grid: 12 columns, `--space-8` gutter
  Heroes: full viewport, edge-to-edge
  Sections: 8rem vertical padding between
  Prose: max-width: 65ch
</layout_block>

<motion_block>
  Page load: orchestrated stagger (100ms between elements)
  Hover: no scale effects; underline draw on links
  Scroll: no parallax; IntersectionObserver reveals with 400ms fade-up
  Reduced motion: disable all; keep content instantly visible
</motion_block>
```

Each block can be reused across pages. Consistency comes from reusing blocks, not re-prompting.

---

## Pattern 3: Real Content First

AI optimizes for what it sees. Placeholder content = placeholder design.

### Weak:
> "Add three feature cards."

AI fills in with "Fast / Secure / Reliable" — the SaaS cliché.

### Strong:
> "Add a section highlighting three specific product benefits with REAL copy:
> 1. 'Arrives ground within 48 hours of roast.'
> 2. 'Origin traceable to the farm, not just the country.'
> 3. 'Pause or swap blends anytime from your dashboard.'
>
> Design the section around these exact sentences. No icons. Typography carries the weight."

Specific content constrains design in productive ways.

### The "Real or Nothing" Rule
If the user hasn't provided copy, ask for it or use placeholder that EXPLICITLY says "PLACEHOLDER — replace with real copy." Don't silently fill in "Lorem ipsum" or generic SaaS slogans.

---

## Pattern 4: Mood-Board Prompting

Instead of describing the aesthetic in words, reference specific visual touchstones.

### Weak:
> "Make it feel premium and editorial."

### Strong:
> "Reference aesthetic touchstones:
> - Kinfolk magazine covers (typography + whitespace)
> - Stripe's original docs (restraint + hierarchy)
> - The typography of books from Penguin's Clothbound Classics series
> - Color palette inspired by Aesop's flagship stores (cream, deep green, black)"

Specific references give AI a bounded target.

---

## Pattern 5: Starter Prompts Per Aesthetic

When the user is vague, offer starter prompts as options:

### "Editorial / Magazine" starter:
```
Aesthetic: Editorial / Magazine
Display font: Fraunces (serif, variable)
Body: Söhne (sans-serif)
Palette: Cream bg, near-black text, single oxblood accent
Layout: Strong grid, large hero wordmark, asymmetric splits
Rules: No cards. Every section has one purpose. Brand is hero-grade.
Motion: Restrained — orchestrated page load only.
```

### "Brutally Minimal" starter:
```
Aesthetic: Brutally Minimal
Font: Söhne (one family, two weights max)
Palette: Monochrome (off-white + near-black + one bright accent used rarely)
Layout: Massive whitespace. Asymmetric. No decoration.
Rules: No shadows. No gradients. No icons unless essential. Type does all the work.
Motion: None, except focus/hover state changes.
```

### "Retro-Futuristic" starter:
```
Aesthetic: Retro-Futuristic
Font: Berkeley Mono or JetBrains Mono
Palette: Dark background hsl(230, 30%, 10%), neon magenta + electric cyan accents
Layout: Grid-lined, crosshair-aligned, terminal-style
Rules: Monospace everywhere. Text-shadow for glow. ASCII art flourishes welcome.
Motion: Subtle CRT flicker, cursor-blink caret, scanline overlays
```

Maintain a library of these; paste into prompts to bootstrap aesthetic commitment.

---

## Pattern 6: Critique-and-Revise Loop

After initial generation, prompt AI to critique its own output:

```
1. "Build [design]"
2. "Evaluate the design you just built against [evaluation-criteria.md].
    Name the aesthetic. Identify the differentiator.
    List any AI-slop patterns present. Identify weaknesses."
3. "Revise to fix the weaknesses. Specifically: [targeted changes]."
```

AI's first pass tends toward convergence. The critique step breaks it.

---

## Pattern 7: The "Delete It" Prompt

Counteract AI's tendency to add. Force subtraction:

> "Look at the design you just built. Identify the 3 elements that add the least value. Delete them. Recompose the remaining elements to fill the space."

Subtraction is almost always an improvement.

---

## Pattern 8: Named Constraints

Constraints produce better design than freedom. Give AI explicit, named limits:

```
Constraints:
- Maximum 2 colors plus 3 neutral shades
- Maximum 2 font families
- Hero section: 100vh, must contain only wordmark + one sentence
- No cards, no shadows, no gradients
- Every animation must be under 300ms
- Every heading must be at least 3x the body text size
```

Named constraints are easier for AI to verify than aspirational goals.

---

## Pattern 9: Low → High Reasoning

For Claude / OpenAI models with reasoning modes:

- **Scaffolding phase:** fast mode. Quick iteration, broad strokes.
- **Refinement phase:** deep reasoning mode. Critique, evaluate, optimize.

Don't burn tokens on deep reasoning for "add a new section." Use it for "evaluate this against the rubric and recommend fixes."

---

## Anti-Patterns

- **"Make it beautiful"** — vague; produces beautiful-mean-nothing defaults
- **"Make it unique / stand out"** — AI interprets as "add decoration"; actually commit to an aesthetic instead
- **"Modern and clean"** — the phrase that guarantees generic output
- **Single giant prompt** — layer instead of dump
- **No negative constraints** — positive guidance alone doesn't break convergence
- **Lorem ipsum** — produces placeholder-feeling design
- **Skipping evaluation** — first drafts always need critique

---

## Prompt Templates

### New design, from scratch
```
Aesthetic: [pick from taxonomy]
Primary differentiator: [typography | color | layout | motion | texture | interaction]
Content: [real copy or content]
Constraints: [named limits]
Avoid: [specific blacklisted patterns]
Reference touchstones: [2-3 specific examples]
```

### Refinement
```
Current design: [describe what exists]
Issues: [from evaluation rubric]
Target aesthetic: [commitment]
Keep: [what's working]
Change: [atomic, specific changes]
```

### Evaluation
```
Design: [what exists]
Rubric: evaluate against skills/quality/evaluation-criteria.md
Report: each category, pass/fail with specific reasons
Recommend: top 3 revisions prioritized by impact
```

---

## Related Skills

- [Activation Strategy](activation-strategy.md) — when to load which skills
- [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md) — what to name in "avoid" constraints
- [Evaluation Criteria](../quality/evaluation-criteria.md) — what to evaluate against
- [Aesthetic Direction](../aesthetics/aesthetic-direction.md) — the commitment to prompt for

---

## Checklist

- [ ] Prompts are atomic (not mega-prompts)
- [ ] Isolated dimension blocks layered (typography / color / layout / motion)
- [ ] Real content used (no lorem ipsum)
- [ ] Negative constraints included (what to avoid)
- [ ] Reference touchstones named (not vague adjectives)
- [ ] Critique step included after generation
- [ ] Constraints are named and specific
