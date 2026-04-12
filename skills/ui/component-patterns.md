---
name: component-patterns
description: Production-grade UI component patterns — buttons, cards, modals, tables, lists, badges — with accessible, framework-agnostic implementations.
category: ui
related:
  - skills/core/visual-hierarchy.md
  - skills/core/spacing-and-layout.md
  - skills/core/color-systems.md
  - skills/accessibility/accessibility-foundations.md
  - skills/systems/component-api-design.md
platforms: both
---

# Component Patterns

> Components are the atoms of interface design. A button, a card, a modal — each has decades of user expectation baked in. Deviate from expected behavior and users stumble. Nail the details — states, spacing, accessibility — and the interface feels effortless.

## Principles

1. **Every component needs all its states.** Default, hover, focus, active, disabled, loading, error. If you ship a button without a focus ring, keyboard users can't see it.

2. **Accessibility is built in, not bolted on.** Semantic HTML first. ARIA only when native elements can't do the job. Every interactive component must be keyboard-operable.

3. **Consistency beats novelty.** A custom-styled select might look unique, but if it breaks keyboard navigation or screen reader announcements, the trade-off isn't worth it.

4. **Size and emphasis encode hierarchy.** Primary buttons are large and filled. Secondary are outlined. Tertiary are text-only. This visual hierarchy must be consistent across the entire interface.

---

## Patterns

### Buttons

The most common interactive element. Get buttons right and half the interface feels solid.

**Hierarchy: Primary → Secondary → Tertiary → Ghost → Destructive**

```html
<button class="btn btn-primary">Save Changes</button>
<button class="btn btn-secondary">Cancel</button>
<button class="btn btn-tertiary">Learn More</button>
<button class="btn btn-ghost">Skip</button>
<button class="btn btn-danger">Delete Account</button>
```

```css
/* Base button */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.625rem 1.25rem;
  font-size: 0.875rem;
  font-weight: 500;
  line-height: 1;
  border-radius: 0.5rem;
  border: 1.5px solid transparent;
  cursor: pointer;
  transition: background-color 150ms ease, border-color 150ms ease, color 150ms ease;
  white-space: nowrap;
  user-select: none;
}
.btn:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* Primary: high emphasis, filled */
.btn-primary {
  background: var(--color-accent);
  color: var(--color-text-inverse);
}
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-primary:active { background: var(--color-accent-active); }

/* Secondary: medium emphasis, outlined */
.btn-secondary {
  background: transparent;
  color: var(--color-accent);
  border-color: var(--color-accent);
}
.btn-secondary:hover {
  background: var(--color-accent-subtle);
}

/* Tertiary: low emphasis, text with underline */
.btn-tertiary {
  background: transparent;
  color: var(--color-accent);
  padding-left: 0.5rem;
  padding-right: 0.5rem;
  text-decoration: underline;
  text-underline-offset: 3px;
}
.btn-tertiary:hover { text-decoration-thickness: 2px; }

/* Ghost: minimal, for dense UIs */
.btn-ghost {
  background: transparent;
  color: var(--color-text-secondary);
}
.btn-ghost:hover { background: var(--color-bg-surface-raised); }

/* Danger: destructive actions */
.btn-danger {
  background: var(--color-danger);
  color: white;
}
.btn-danger:hover { background: hsl(0, 72%, 44%); }

/* Sizes */
.btn-sm { padding: 0.375rem 0.75rem; font-size: 0.8125rem; }
.btn-lg { padding: 0.875rem 1.75rem; font-size: 1rem; }
```

**Loading state:**
```html
<button class="btn btn-primary" disabled aria-busy="true">
  <svg class="btn-spinner" viewBox="0 0 24 24" aria-hidden="true">
    <circle cx="12" cy="12" r="10" fill="none" stroke="currentColor" stroke-width="3" stroke-dasharray="40 60" />
  </svg>
  Saving...
</button>
```

```css
.btn-spinner {
  width: 1em;
  height: 1em;
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
```

### Cards

Containers for grouped content. The most versatile UI component.

```html
<article class="card">
  <img class="card-image" src="cover.jpg" alt="Project screenshot" />
  <div class="card-body">
    <span class="card-eyebrow">Case Study</span>
    <h3 class="card-title">Redesigning the Checkout Flow</h3>
    <p class="card-description">How we reduced cart abandonment by 23% through progressive disclosure and trust signals.</p>
  </div>
  <footer class="card-footer">
    <span class="card-meta">5 min read</span>
    <a href="/case-study/checkout" class="btn btn-tertiary">Read More</a>
  </footer>
</article>
```

```css
.card {
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: box-shadow 200ms ease, border-color 200ms ease;
}
.card:hover {
  border-color: var(--color-border-strong);
  box-shadow: 0 4px 12px rgba(0,0,0,0.06);
}
.card-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
.card-body {
  padding: var(--space-6);
  flex: 1;
}
.card-eyebrow {
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--color-accent);
  margin-bottom: var(--space-2);
  display: block;
}
.card-title {
  font-size: var(--text-md);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-2);
  line-height: 1.3;
}
.card-description {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  line-height: 1.5;
}
.card-footer {
  padding: var(--space-4) var(--space-6);
  border-top: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.card-meta {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
}
```

**Interactive card (entire card is clickable):**
```html
<article class="card card-interactive">
  <a href="/case-study/checkout" class="card-link">
    <span class="sr-only">Read: Redesigning the Checkout Flow</span>
  </a>
  <!-- Rest of card content -->
</article>
```

```css
.card-interactive { position: relative; cursor: pointer; }
.card-interactive .card-link {
  position: absolute;
  inset: 0;
  z-index: 1;
}
/* Any links/buttons inside need z-index: 2 to remain clickable */
.card-interactive .btn { position: relative; z-index: 2; }
```

### Modals / Dialogs

```html
<dialog class="modal" id="confirm-modal" aria-labelledby="modal-title">
  <div class="modal-content">
    <header class="modal-header">
      <h2 id="modal-title">Confirm Deletion</h2>
      <button class="modal-close" aria-label="Close dialog">
        <svg aria-hidden="true" width="20" height="20"><use href="#icon-x" /></svg>
      </button>
    </header>
    <div class="modal-body">
      <p>This action cannot be undone. All associated data will be permanently removed.</p>
    </div>
    <footer class="modal-footer">
      <button class="btn btn-secondary" data-action="cancel">Cancel</button>
      <button class="btn btn-danger" data-action="confirm">Delete</button>
    </footer>
  </div>
</dialog>
```

```css
.modal {
  border: none;
  border-radius: 0.75rem;
  padding: 0;
  max-width: 480px;
  width: calc(100% - var(--space-8));
  box-shadow: 0 16px 48px rgba(0,0,0,0.15);
  background: var(--color-bg-surface);
}
.modal::backdrop {
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(4px);
}
.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-6) var(--space-6) 0;
}
.modal-header h2 {
  font-size: var(--text-lg);
  font-weight: 600;
}
.modal-close {
  background: none;
  border: none;
  color: var(--color-text-tertiary);
  cursor: pointer;
  padding: var(--space-1);
  border-radius: 0.375rem;
}
.modal-close:hover { background: var(--color-bg-surface-raised); }
.modal-body {
  padding: var(--space-4) var(--space-6);
  color: var(--color-text-secondary);
}
.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
  padding: var(--space-4) var(--space-6) var(--space-6);
}

/* Mobile: full-width at bottom */
@media (max-width: 640px) {
  .modal {
    max-width: 100%;
    width: 100%;
    margin: auto 0 0;
    border-radius: 0.75rem 0.75rem 0 0;
    max-height: 85vh;
  }
}
```

```javascript
// Open/close with native <dialog> API
const modal = document.getElementById('confirm-modal');
modal.showModal(); // Opens with backdrop, traps focus
modal.close();     // Closes, returns focus to trigger
```

### Tables

```html
<div class="table-wrapper" role="region" aria-label="Team members" tabindex="0">
  <table class="table">
    <thead>
      <tr>
        <th scope="col">Name</th>
        <th scope="col">Role</th>
        <th scope="col">Status</th>
        <th scope="col"><span class="sr-only">Actions</span></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Alex Chen</strong></td>
        <td>Engineering Lead</td>
        <td><span class="badge badge-success">Active</span></td>
        <td><button class="btn btn-ghost btn-sm">Edit</button></td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
.table-wrapper {
  overflow-x: auto;
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
}
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-sm);
}
.table th {
  text-align: left;
  font-weight: 600;
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--color-text-tertiary);
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--color-border);
  background: var(--color-bg-surface-raised);
}
.table td {
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--color-border);
  color: var(--color-text-secondary);
  vertical-align: middle;
}
.table tbody tr:hover {
  background: var(--color-bg-surface-raised);
}
.table tbody tr:last-child td {
  border-bottom: none;
}
```

### Badges & Tags

```html
<span class="badge badge-success">Active</span>
<span class="badge badge-warning">Pending</span>
<span class="badge badge-danger">Failed</span>
<span class="badge badge-neutral">Draft</span>
```

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.125rem 0.5rem;
  font-size: 0.75rem;
  font-weight: 500;
  border-radius: 9999px;
  line-height: 1.4;
  white-space: nowrap;
}
.badge-success { background: var(--color-success-bg); color: var(--color-success-text); }
.badge-warning { background: var(--color-warning-bg); color: var(--color-warning-text); }
.badge-danger  { background: var(--color-danger-bg);  color: var(--color-danger-text); }
.badge-neutral { background: var(--color-bg-surface-raised); color: var(--color-text-secondary); }

/* Dot indicator variant */
.badge-dot::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}
```

### Avatar

```html
<div class="avatar avatar-md">
  <img src="user.jpg" alt="Alex Chen" />
</div>
<div class="avatar avatar-md" data-initials="AC" aria-label="Alex Chen">
  <!-- Fallback when no image -->
</div>
```

```css
.avatar {
  border-radius: 50%;
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: var(--color-accent-subtle);
  color: var(--color-accent);
  font-weight: 600;
  flex-shrink: 0;
}
.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.avatar[data-initials]::after {
  content: attr(data-initials);
}
.avatar-sm { width: 32px; height: 32px; font-size: 0.75rem; }
.avatar-md { width: 40px; height: 40px; font-size: 0.875rem; }
.avatar-lg { width: 56px; height: 56px; font-size: 1.125rem; }
```

---

## Anti-Patterns

### The Decardification Rule
**If removing the border, background, shadow, and radius doesn't hurt comprehension — it wasn't a card.** LLMs default to wrapping every content block in a card with rounded corners and subtle shadow. Most content doesn't need this chrome. Before wrapping in a card, ask: does this cluster of info need to be *separable* from what's around it? See [AI Slop Anti-Patterns](../quality/ai-slop-anti-patterns.md).

### Missing States
Shipping a button without hover, focus, active, and disabled styles. Every state must be designed.

### Inaccessible Custom Components
Replacing `<select>` with a `<div>` that looks nice but doesn't support keyboard navigation, screen readers, or form submission.

### Inconsistent Component Sizing
Large buttons next to tiny inputs. Components should share a sizing system (sm, md, lg) with consistent heights.

### Overusing Modals
Opening modals for non-critical information. Modals interrupt flow — use them for confirmations and focused tasks, not for notifications.

### Cards Without Hierarchy
Every card looking identical in a grid. Use featured cards (larger, different layout) to create visual interest.

---

## Accessibility Notes

- Use `<button>` for actions and `<a>` for navigation — never swap them
- Modals must trap focus and return focus to the trigger on close
- Tables need `scope="col"` on headers and `role="region"` with `aria-label` on the wrapper
- Disabled buttons: use `aria-disabled="true"` instead of `disabled` if you want them screen-reader-visible
- Status badges need text content, not just color (don't rely on color alone)
- The native `<dialog>` element handles focus trapping automatically

---

## Related Skills

- [Visual Hierarchy](../core/visual-hierarchy.md) — component sizing and emphasis
- [Spacing & Layout](../core/spacing-and-layout.md) — consistent padding and gaps
- [Color Systems](../core/color-systems.md) — component color tokens
- [Accessibility Foundations](../accessibility/accessibility-foundations.md) — ARIA and semantic HTML
- [Component API Design](../systems/component-api-design.md) — designing reusable component interfaces

---

## Checklist

- [ ] All interactive components have hover, focus, active, disabled states
- [ ] Buttons follow a clear hierarchy (primary/secondary/tertiary)
- [ ] Modals use native `<dialog>` with proper focus management
- [ ] Tables have proper `scope` attributes and are responsive
- [ ] Components are keyboard-navigable
- [ ] Focus indicators are visible on all interactive elements
- [ ] Loading states exist for async operations
