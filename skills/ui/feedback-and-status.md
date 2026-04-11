---
name: feedback-and-status
description: Toast notifications, alerts, progress indicators, skeleton screens, loading states, and confirmation patterns.
category: ui
related:
  - skills/ui/component-patterns.md
  - skills/motion/micro-interactions.md
  - skills/performance/perceived-performance.md
  - skills/accessibility/screen-reader.md
platforms: both
---

# Feedback & Status

> Every user action must produce visible feedback. Clicked a button? Show it. Submitted a form? Confirm it. Loading data? Show progress. Silence is the worst UX — users will click again, leave, or lose trust. Feedback is the conversation between user and interface.

## Principles

1. **Every action needs feedback within 100ms.** If an operation takes longer, show a loading indicator at 200ms. Show progress at 1000ms.
2. **Feedback must match the importance of the action.** A saved draft gets a subtle toast. A deleted account gets a prominent confirmation dialog.
3. **Inline feedback over global feedback.** Show the error next to the field, not in a banner at the top of the page.
4. **Loading states should indicate progress, not just activity.** A determinate progress bar is better than an indeterminate spinner when you can estimate completion.

---

## Patterns

### Toast Notifications

```html
<div class="toast-container" aria-live="polite" aria-atomic="true">
  <div class="toast toast--success" role="status">
    <svg class="toast-icon" aria-hidden="true"><use href="#icon-check-circle" /></svg>
    <div class="toast-content">
      <p class="toast-message">Changes saved successfully</p>
    </div>
    <button class="toast-dismiss" aria-label="Dismiss notification">
      <svg aria-hidden="true"><use href="#icon-x" /></svg>
    </button>
  </div>
</div>
```

```css
.toast-container {
  position: fixed;
  bottom: var(--space-6);
  right: var(--space-6);
  z-index: var(--z-toast);
  display: flex;
  flex-direction: column-reverse;
  gap: var(--space-3);
  pointer-events: none;
}
.toast {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.625rem;
  box-shadow: 0 8px 24px rgba(0,0,0,0.12);
  pointer-events: auto;
  max-width: 400px;
  animation: toast-in 300ms ease-out;
}
.toast--success { border-left: 3px solid var(--color-success); }
.toast--error   { border-left: 3px solid var(--color-danger); }
.toast--warning { border-left: 3px solid var(--color-warning); }
.toast--info    { border-left: 3px solid var(--color-info); }

.toast-icon {
  width: 1.25rem;
  height: 1.25rem;
  flex-shrink: 0;
}
.toast--success .toast-icon { color: var(--color-success); }
.toast--error .toast-icon   { color: var(--color-danger); }

.toast-message {
  font-size: var(--text-sm);
  color: var(--color-text-primary);
}
.toast-dismiss {
  background: none;
  border: none;
  color: var(--color-text-tertiary);
  cursor: pointer;
  padding: var(--space-1);
  border-radius: 0.25rem;
  flex-shrink: 0;
}
.toast-dismiss:hover { background: var(--color-bg-surface-raised); }

@keyframes toast-in {
  from { opacity: 0; transform: translateY(1rem); }
  to { opacity: 1; transform: translateY(0); }
}

/* Toast with undo action */
.toast-action {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-accent);
  background: none;
  border: none;
  cursor: pointer;
  white-space: nowrap;
}
```

### Inline Alerts / Banners

```html
<div class="alert alert--warning" role="alert">
  <svg class="alert-icon" aria-hidden="true"><use href="#icon-alert-triangle" /></svg>
  <div class="alert-content">
    <p class="alert-title">Your trial expires in 3 days</p>
    <p class="alert-description">Upgrade now to keep access to all features.</p>
  </div>
  <button class="btn btn-sm btn-primary">Upgrade</button>
  <button class="alert-dismiss" aria-label="Dismiss">
    <svg aria-hidden="true"><use href="#icon-x" /></svg>
  </button>
</div>
```

```css
.alert {
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
  padding: var(--space-4);
  border-radius: 0.5rem;
  border: 1px solid;
}
.alert--success { background: var(--color-success-bg); border-color: var(--color-success-border); }
.alert--warning { background: var(--color-warning-bg); border-color: var(--color-warning-border); }
.alert--danger  { background: var(--color-danger-bg);  border-color: var(--color-danger-border); }
.alert--info    { background: var(--color-info-bg);    border-color: var(--color-info-border); }

.alert-icon { width: 1.25rem; height: 1.25rem; flex-shrink: 0; margin-top: 1px; }
.alert--warning .alert-icon { color: var(--color-warning-text); }

.alert-title {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-text-primary);
}
.alert-description {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  margin-top: var(--space-1);
}
.alert-dismiss {
  background: none;
  border: none;
  color: var(--color-text-tertiary);
  cursor: pointer;
  padding: var(--space-1);
  margin-left: auto;
}
```

### Progress Indicators

**Determinate progress bar:**
```html
<div class="progress" role="progressbar" aria-valuenow="65" aria-valuemin="0" aria-valuemax="100" aria-label="Upload progress">
  <div class="progress-bar" style="width: 65%"></div>
</div>
<span class="progress-label">65% complete</span>
```

```css
.progress {
  height: 8px;
  background: var(--color-bg-surface-raised);
  border-radius: 9999px;
  overflow: hidden;
}
.progress-bar {
  height: 100%;
  background: var(--color-accent);
  border-radius: 9999px;
  transition: width 300ms ease;
}
.progress-label {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
  margin-top: var(--space-1);
  display: block;
}
```

**Stepped progress:**
```html
<div class="step-progress" aria-label="Checkout progress">
  <div class="step completed">
    <span class="step-indicator">&#10003;</span>
    <span class="step-label">Cart</span>
  </div>
  <div class="step-connector completed"></div>
  <div class="step active">
    <span class="step-indicator">2</span>
    <span class="step-label">Shipping</span>
  </div>
  <div class="step-connector"></div>
  <div class="step">
    <span class="step-indicator">3</span>
    <span class="step-label">Payment</span>
  </div>
</div>
```

```css
.step-progress {
  display: flex;
  align-items: center;
}
.step {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-2);
}
.step-indicator {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--text-sm);
  font-weight: 600;
  border: 2px solid var(--color-border);
  color: var(--color-text-tertiary);
}
.step.active .step-indicator {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: white;
}
.step.completed .step-indicator {
  background: var(--color-success);
  border-color: var(--color-success);
  color: white;
}
.step-label {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
}
.step.active .step-label { color: var(--color-text-primary); font-weight: 500; }
.step-connector {
  flex: 1;
  height: 2px;
  background: var(--color-border);
  margin: 0 var(--space-2);
  margin-bottom: calc(var(--text-xs) + var(--space-2)); /* Align with indicators */
}
.step-connector.completed { background: var(--color-success); }
```

### Skeleton Screens

Show the layout shape before content loads. Much better than spinners.

```html
<div class="skeleton-card">
  <div class="skeleton skeleton-image"></div>
  <div class="skeleton-body">
    <div class="skeleton skeleton-title"></div>
    <div class="skeleton skeleton-text"></div>
    <div class="skeleton skeleton-text skeleton-text--short"></div>
  </div>
</div>
```

```css
.skeleton {
  background: var(--color-bg-surface-raised);
  border-radius: 0.375rem;
  position: relative;
  overflow: hidden;
}
/* Shimmer animation */
.skeleton::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(255,255,255,0.4) 50%,
    transparent 100%
  );
  animation: shimmer 1.5s ease-in-out infinite;
}
@keyframes shimmer {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.skeleton-card {
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
  overflow: hidden;
}
.skeleton-image { height: 200px; border-radius: 0; }
.skeleton-body { padding: var(--space-6); display: flex; flex-direction: column; gap: var(--space-3); }
.skeleton-title { height: 24px; width: 60%; }
.skeleton-text { height: 16px; width: 100%; }
.skeleton-text--short { width: 40%; }
```

### Spinner

Use spinners only for short, indeterminate waits (under 3 seconds). For longer waits, use skeleton screens or progress bars.

```html
<div class="spinner" role="status">
  <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
    <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="3" opacity="0.25" />
    <path d="M12 2a10 10 0 0 1 10 10" stroke="currentColor" stroke-width="3" stroke-linecap="round" />
  </svg>
  <span class="sr-only">Loading...</span>
</div>
```

```css
.spinner {
  display: inline-flex;
  color: var(--color-accent);
}
.spinner svg {
  width: 1.5rem;
  height: 1.5rem;
  animation: spin 0.75s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Sizes */
.spinner-sm svg { width: 1rem; height: 1rem; }
.spinner-lg svg { width: 2.5rem; height: 2.5rem; }
```

### Confirmation Dialog (Destructive Actions)

```html
<dialog class="confirm-dialog" aria-labelledby="confirm-title" aria-describedby="confirm-desc">
  <div class="confirm-icon confirm-icon--danger" aria-hidden="true">
    <svg><use href="#icon-alert-triangle" /></svg>
  </div>
  <h2 id="confirm-title">Delete this project?</h2>
  <p id="confirm-desc">
    This will permanently delete <strong>My Project</strong> and all its data.
    This action cannot be undone.
  </p>
  <footer class="confirm-actions">
    <button class="btn btn-secondary">Cancel</button>
    <button class="btn btn-danger">Delete Project</button>
  </footer>
</dialog>
```

```css
.confirm-dialog {
  max-width: 400px;
  width: calc(100% - var(--space-8));
  border: none;
  border-radius: 0.75rem;
  padding: var(--space-6);
  text-align: center;
  background: var(--color-bg-surface);
  box-shadow: 0 16px 48px rgba(0,0,0,0.15);
}
.confirm-icon {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto var(--space-4);
}
.confirm-icon--danger {
  background: var(--color-danger-bg);
  color: var(--color-danger);
}
.confirm-icon svg { width: 24px; height: 24px; }
.confirm-dialog h2 {
  font-size: var(--text-lg);
  font-weight: 600;
  margin-bottom: var(--space-2);
}
.confirm-dialog p {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  line-height: 1.5;
}
.confirm-actions {
  display: flex;
  gap: var(--space-3);
  margin-top: var(--space-6);
}
.confirm-actions .btn { flex: 1; }
```

---

## Anti-Patterns

- **No feedback on button click** — users will click again (and again)
- **Spinner for everything** — use skeleton screens for page loads, spinners only for short inline waits
- **Auto-dismissing error toasts** — errors need to stay until acknowledged; only auto-dismiss success toasts
- **Confirmation dialogs for non-destructive actions** — "Are you sure?" for a save operation is patronizing
- **Generic "Something went wrong"** — explain what failed and how to fix it

---

## Accessibility Notes

- Toast containers need `aria-live="polite"` for screen reader announcements
- Error alerts need `role="alert"` for immediate announcement
- Progress bars need `role="progressbar"` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax`
- Skeleton screens should have `aria-busy="true"` on the loading container
- Spinners need `role="status"` and visually hidden "Loading..." text

---

## Related Skills

- [Component Patterns](component-patterns.md) — buttons, modals, badges
- [Micro-Interactions](../motion/micro-interactions.md) — animation for feedback
- [Perceived Performance](../performance/perceived-performance.md) — optimistic UI, skeleton screens
- [Screen Reader](../accessibility/screen-reader.md) — live regions for dynamic feedback
- [Content Strategy](../ux/content-strategy.md) — writing error and success messages

---

## Checklist

- [ ] Every button click produces visible feedback
- [ ] Loading states appear after 200ms delay (no flash for fast operations)
- [ ] Error messages explain the problem and how to fix it
- [ ] Success toasts auto-dismiss; error toasts persist
- [ ] Skeleton screens match the layout shape of real content
- [ ] Destructive actions have confirmation dialogs
- [ ] `aria-live` regions announce dynamic changes
- [ ] Progress bars have proper ARIA attributes
