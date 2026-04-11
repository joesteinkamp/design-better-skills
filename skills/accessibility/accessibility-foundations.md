---
name: accessibility-foundations
description: WCAG principles, semantic HTML, ARIA patterns, landmark roles, and the foundation of accessible interface design.
category: accessibility
related:
  - skills/accessibility/keyboard-and-focus.md
  - skills/accessibility/screen-reader.md
  - skills/accessibility/visual-accessibility.md
  - skills/ui/component-patterns.md
platforms: both
---

# Accessibility Foundations

> Accessibility is not a feature — it's a quality bar. An interface that can't be used with a keyboard, screen reader, or under varying visual conditions is broken for 15-20% of users. Accessible design starts with semantic HTML, proceeds through ARIA when needed, and is verified through real testing.

## Principles

1. **Semantic HTML first, ARIA second.** A `<button>` is always better than `<div role="button" tabindex="0">`. Native elements have built-in keyboard handling, focus management, and screen reader announcements.
2. **The first rule of ARIA is don't use ARIA.** Only use ARIA when no native HTML element provides the needed semantics. Incorrect ARIA is worse than no ARIA.
3. **Test with real tools.** Use a keyboard, run a screen reader, enable high contrast mode. Automated tools catch ~30% of issues; manual testing catches the rest.
4. **Accessibility is everyone's job.** It starts in design (contrast, hierarchy), continues in development (semantics, ARIA), and is verified in QA (keyboard, screen reader).

---

## Patterns

### Semantic Page Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title — Site Name</title>
</head>
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  
  <header role="banner">
    <nav aria-label="Main navigation">
      <!-- Primary nav links -->
    </nav>
  </header>

  <aside aria-label="Sidebar">
    <nav aria-label="Section navigation">
      <!-- Secondary nav -->
    </nav>
  </aside>

  <main id="main-content">
    <h1>Page Title</h1>
    <article>
      <h2>Section Title</h2>
      <p>Content...</p>
    </article>
  </main>

  <footer role="contentinfo">
    <nav aria-label="Footer navigation">
      <!-- Footer links -->
    </nav>
  </footer>
</body>
</html>
```

### Heading Hierarchy

Headings must be sequential — never skip levels for visual styling. Use CSS for sizing.

```html
<!-- Correct -->
<h1>Dashboard</h1>
  <h2>Revenue</h2>
    <h3>Monthly Breakdown</h3>
  <h2>Users</h2>
    <h3>Active Users</h3>

<!-- Wrong: skipping from h1 to h4 -->
<h1>Dashboard</h1>
  <h4>Revenue</h4>  <!-- ❌ Skipped h2 and h3 -->
```

### Link vs Button

```html
<!-- Links navigate to a new page or location -->
<a href="/settings">Settings</a>
<a href="#section-2">Jump to section 2</a>

<!-- Buttons perform actions -->
<button type="button" onclick="save()">Save</button>
<button type="submit">Submit</button>

<!-- NEVER do this -->
<div onclick="navigate('/settings')">Settings</div>  <!-- ❌ Not focusable, no role -->
<a href="#" onclick="save()">Save</a>                 <!-- ❌ Link that acts as button -->
```

### ARIA Patterns (When Native Won't Do)

**Tabs:**
```html
<div role="tablist" aria-label="Settings tabs">
  <button role="tab" aria-selected="true" aria-controls="panel-general" id="tab-general">General</button>
  <button role="tab" aria-selected="false" aria-controls="panel-security" id="tab-security" tabindex="-1">Security</button>
</div>
<div role="tabpanel" id="panel-general" aria-labelledby="tab-general">
  <!-- General content -->
</div>
<div role="tabpanel" id="panel-security" aria-labelledby="tab-security" hidden>
  <!-- Security content -->
</div>
```

**Disclosure (show/hide):**
```html
<button aria-expanded="false" aria-controls="details-content">
  Show details
</button>
<div id="details-content" hidden>
  <p>Details content here...</p>
</div>
```

**Alert:**
```html
<div role="alert">
  <p>Your session will expire in 5 minutes.</p>
</div>
<!-- Screen reader announces immediately when content changes -->
```

### Accessible Forms

```html
<form>
  <!-- Every input needs a label -->
  <label for="name">Full name</label>
  <input type="text" id="name" name="name" required autocomplete="name">

  <!-- Group related inputs with fieldset/legend -->
  <fieldset>
    <legend>Shipping address</legend>
    <label for="street">Street</label>
    <input type="text" id="street" autocomplete="street-address">
    <label for="city">City</label>
    <input type="text" id="city" autocomplete="address-level2">
  </fieldset>

  <!-- Error association -->
  <label for="email">Email</label>
  <input type="email" id="email" aria-invalid="true" aria-describedby="email-error">
  <p id="email-error" role="alert">Please enter a valid email address.</p>
</form>
```

### Image Accessibility

```html
<!-- Informative image: describe the content -->
<img src="chart.png" alt="Line chart showing 45% revenue increase from Q1 to Q4 2025">

<!-- Decorative image: empty alt -->
<img src="divider.svg" alt="" aria-hidden="true">

<!-- Complex image: detailed description -->
<figure>
  <img src="architecture.png" alt="System architecture diagram" aria-describedby="arch-desc">
  <figcaption id="arch-desc">
    Three-tier architecture: React frontend connects to Node.js API, 
    which queries PostgreSQL database. Redis cache sits between API and database.
  </figcaption>
</figure>
```

### Visually Hidden Utility

```css
/* Hide visually but remain accessible to screen readers */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

Usage:
```html
<button>
  <svg aria-hidden="true"><use href="#icon-search" /></svg>
  <span class="sr-only">Search</span>
</button>
```

---

## Anti-Patterns

- **`<div>` as a button** — missing keyboard handling, focus, screen reader announcement
- **Skipping heading levels** — breaks screen reader navigation
- **`aria-label` on non-interactive elements** — doesn't help; use `aria-labelledby` or visible text
- **`tabindex="5"`** — positive tabindex creates unpredictable focus order; use 0 or -1 only
- **`display: none` for "accessible" hidden content** — this hides from everyone, including screen readers. Use `.sr-only` instead
- **`alt="image"` or `alt="photo.jpg"`** — describe what the image shows, not that it's an image

---

## Accessibility Notes

- **WCAG 2.2 Level AA** is the standard target for most projects
- **Four principles (POUR):** Perceivable, Operable, Understandable, Robust
- Test with: VoiceOver (macOS/iOS), NVDA (Windows), TalkBack (Android)
- Automated tools: axe DevTools, Lighthouse, WAVE. But they only catch ~30% of issues.
- Run keyboard-only testing: Tab, Shift+Tab, Enter, Space, Escape, Arrow keys

---

## Related Skills

- [Keyboard & Focus](keyboard-and-focus.md) — tab order, focus traps, skip links
- [Screen Reader](screen-reader.md) — live regions, announcements, landmarks
- [Visual Accessibility](visual-accessibility.md) — contrast, color blindness, reduced motion
- [Component Patterns](../ui/component-patterns.md) — accessible component implementations

---

## Checklist

- [ ] Semantic HTML used (nav, main, header, footer, button, a)
- [ ] Heading hierarchy is sequential (h1 → h2 → h3, no skipping)
- [ ] All images have appropriate alt text
- [ ] All form inputs have visible labels
- [ ] Links navigate, buttons act (never swapped)
- [ ] ARIA used only when native HTML can't do the job
- [ ] Skip link exists for keyboard users
- [ ] Page has a meaningful `<title>`
- [ ] `lang` attribute set on `<html>`
- [ ] Tested with keyboard navigation
