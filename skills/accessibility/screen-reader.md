---
name: screen-reader
description: ARIA live regions, dynamic announcements, landmarks, visually hidden text, and screen reader testing.
category: accessibility
related:
  - skills/accessibility/accessibility-foundations.md
  - skills/accessibility/keyboard-and-focus.md
  - skills/ui/feedback-and-status.md
platforms: both
---

# Screen Reader Support

> Screen readers convert visual interfaces into spoken audio. They read content sequentially, announce element roles and states, and navigate by landmarks and headings. If your interface doesn't communicate its structure through the DOM, screen reader users get a different (worse) experience.

## Principles

1. **DOM order = reading order.** Screen readers follow source order, not visual position. CSS Grid `order` or `position: absolute` layout tricks don't change what screen readers read.
2. **Announce dynamic changes.** When content updates without a page reload (toasts, live data, form errors), use `aria-live` to announce it.
3. **Every interactive element needs an accessible name.** If there's no visible text, provide `aria-label` or visually hidden text.
4. **Test with actual screen readers.** VoiceOver (macOS/iOS), NVDA (Windows free), TalkBack (Android).

---

## Patterns

### ARIA Live Regions

```html
<!-- Polite: announces when screen reader is idle (most common) -->
<div aria-live="polite" aria-atomic="true" class="sr-announcer">
  <!-- JS injects status messages here -->
</div>

<!-- Assertive: interrupts immediately (use sparingly — errors, urgent alerts) -->
<div role="alert">
  Your session will expire in 2 minutes.
</div>

<!-- Status: polite by default, for status bar-like updates -->
<div role="status">
  3 items selected
</div>
```

**Toast notification announcement:**
```javascript
// Dedicated live region for dynamic announcements
const liveRegion = document.getElementById('sr-announcer');

function announce(message) {
  // Clear then set — ensures re-announcement of identical messages
  liveRegion.textContent = '';
  requestAnimationFrame(() => {
    liveRegion.textContent = message;
  });
}

// Usage
announce('Changes saved successfully');
announce('3 items deleted. Undo available for 5 seconds.');
```

### Accessible Names

```html
<!-- Visible label (preferred) -->
<button>Save changes</button>

<!-- aria-label for icon-only buttons -->
<button aria-label="Close">
  <svg aria-hidden="true"><use href="#icon-x" /></svg>
</button>

<!-- aria-labelledby references another element -->
<section aria-labelledby="revenue-heading">
  <h2 id="revenue-heading">Revenue</h2>
</section>

<!-- aria-describedby adds supplementary description -->
<input type="password" aria-describedby="password-hint">
<p id="password-hint">Must be at least 8 characters with one number.</p>

<!-- Visually hidden text when no other option -->
<a href="/report">
  Q4 Revenue Report
  <span class="sr-only">(PDF, 2.4MB)</span>
</a>
```

### Landmark Regions

Screen readers let users jump between landmarks. Use them:

```html
<header>      <!-- banner landmark -->
<nav>         <!-- navigation landmark (use aria-label when multiple) -->
<main>        <!-- main landmark (exactly one per page) -->
<aside>       <!-- complementary landmark -->
<footer>      <!-- contentinfo landmark -->
<section>     <!-- region landmark (when it has aria-label/labelledby) -->
<form>        <!-- form landmark (when it has aria-label/labelledby) -->
<search>      <!-- search landmark -->
```

Multiple navs need distinct labels:
```html
<nav aria-label="Main navigation">...</nav>
<nav aria-label="Footer links">...</nav>
```

### Dynamic Content Updates

```html
<!-- Loading state: aria-busy -->
<div aria-busy="true" aria-live="polite">
  <div class="skeleton">Loading...</div>
</div>

<!-- After load completes -->
<div aria-busy="false" aria-live="polite">
  <ul>
    <li>Item 1</li>
    <li>Item 2</li>
  </ul>
</div>

<!-- Counter/badge updates -->
<button>
  Notifications
  <span aria-live="polite" class="badge">3</span>
</button>

<!-- Sort/filter results announcement -->
<div role="status" aria-live="polite">
  Showing 24 of 156 results, sorted by date
</div>
```

### Tables for Screen Readers

```html
<table>
  <caption>Team members and their roles</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Role</th>
      <th scope="col">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Alex Chen</th>
      <td>Engineering Lead</td>
      <td>Active</td>
    </tr>
  </tbody>
</table>
```

Key attributes:
- `<caption>` describes the table's purpose
- `scope="col"` on column headers
- `scope="row"` on row headers
- `aria-sort="ascending"` on sortable columns

---

## Anti-Patterns

- **Missing `aria-live` on dynamic content** — screen readers won't announce toasts, errors, or updates
- **`aria-hidden="true"` on focusable elements** — creates a disconnect between what's announced and what's focused
- **Redundant ARIA** — `<button role="button">` or `<nav role="navigation">` is redundant
- **`aria-label` on non-interactive `<div>`** — screen readers may ignore it; use `aria-labelledby` or visible text
- **Over-announcing** — setting `aria-live` on rapidly updating content floods the user with announcements

---

## Accessibility Notes

- `aria-live="polite"`: waits for screen reader to finish current content
- `aria-live="assertive"` / `role="alert"`: interrupts immediately (errors, time-critical)
- `role="status"`: equivalent to `aria-live="polite"` (use for status updates)
- `aria-atomic="true"`: re-reads the entire region when any part changes
- Test announcement timing — some screen readers batch or debounce live region updates
- VoiceOver (Mac): Cmd+F5 to enable, VO+Right to navigate
- NVDA (Windows): free download, Insert key is the NVDA modifier

---

## Related Skills

- [Accessibility Foundations](accessibility-foundations.md) — semantic HTML, ARIA basics
- [Keyboard & Focus](keyboard-and-focus.md) — focus management with screen readers
- [Feedback & Status](../ui/feedback-and-status.md) — announcing dynamic feedback

---

## Checklist

- [ ] All interactive elements have accessible names
- [ ] Landmark regions are used and labeled
- [ ] Dynamic content updates use `aria-live`
- [ ] Errors use `role="alert"` for immediate announcement
- [ ] `aria-hidden="true"` not used on focusable elements
- [ ] Tables have `caption`, `scope`, and proper structure
- [ ] Loading states use `aria-busy`
- [ ] Tested with at least one screen reader
