---
name: form-design
description: Input types, validation patterns, multi-step forms, error handling, and accessible form implementations.
category: ui
related:
  - skills/ui/component-patterns.md
  - skills/ui/feedback-and-status.md
  - skills/ux/content-strategy.md
  - skills/accessibility/accessibility-foundations.md
platforms: both
---

# Form Design

> Forms are where users give you their data, their trust, and their patience. Every unnecessary field, confusing label, or unhelpful error message erodes all three. Great form design is invisible — users complete it without thinking about the form itself.

## Principles

1. **Every field must justify its existence.** If you can derive it, default it, or defer it — don't ask. Each field is friction.

2. **Labels above inputs, always.** Top-aligned labels are fastest to scan, work on all screen sizes, and accommodate any label length. Floating labels are fragile and inaccessible.

3. **Validate inline, on blur.** Don't wait until submit to reveal errors. Don't validate on every keystroke (too aggressive). Validate when the user leaves the field.

4. **Error messages must explain how to fix, not what went wrong.** "Invalid email" is useless. "Please enter a valid email address (e.g., name@example.com)" helps.

5. **One column, always.** Multi-column forms break scanning flow. The only exception: short related fields (city + state + zip).

---

## Patterns

### Basic Input with Label

```html
<div class="form-field">
  <label for="email" class="form-label">Email address</label>
  <input type="email" id="email" name="email" class="form-input"
         placeholder="you@example.com" autocomplete="email" required>
  <p class="form-hint" id="email-hint">We'll never share your email.</p>
</div>
```

```css
.form-field {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}
.form-label {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--color-text-primary);
}
.form-input {
  padding: 0.625rem 0.75rem;
  font-size: 1rem;
  border: 1.5px solid var(--color-border);
  border-radius: 0.5rem;
  background: var(--color-bg-surface);
  color: var(--color-text-primary);
  transition: border-color 150ms ease, box-shadow 150ms ease;
  width: 100%;
}
.form-input::placeholder {
  color: var(--color-text-tertiary);
}
.form-input:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px var(--color-accent-subtle);
}
.form-hint {
  font-size: var(--text-xs);
  color: var(--color-text-tertiary);
}
```

### Inline Validation

```html
<div class="form-field" data-state="error">
  <label for="password" class="form-label">Password</label>
  <input type="password" id="password" class="form-input"
         aria-describedby="password-error" aria-invalid="true">
  <p class="form-error" id="password-error" role="alert">
    Password must be at least 8 characters with one number.
  </p>
</div>

<div class="form-field" data-state="success">
  <label for="username" class="form-label">Username</label>
  <input type="text" id="username" class="form-input"
         aria-describedby="username-success">
  <p class="form-success" id="username-success">
    Username is available.
  </p>
</div>
```

```css
/* Error state */
.form-field[data-state="error"] .form-input {
  border-color: var(--color-danger);
}
.form-field[data-state="error"] .form-input:focus {
  box-shadow: 0 0 0 3px var(--color-danger-subtle);
}
.form-error {
  font-size: var(--text-xs);
  color: var(--color-danger-text);
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

/* Success state */
.form-field[data-state="success"] .form-input {
  border-color: var(--color-success);
}
.form-success {
  font-size: var(--text-xs);
  color: var(--color-success-text);
}
```

**Validation on blur:**
```javascript
const input = document.getElementById('email');
input.addEventListener('blur', () => {
  const field = input.closest('.form-field');
  if (!input.validity.valid) {
    field.dataset.state = 'error';
    input.setAttribute('aria-invalid', 'true');
  } else {
    field.dataset.state = 'success';
    input.removeAttribute('aria-invalid');
  }
});
// Clear error on input (so user sees immediate feedback as they fix)
input.addEventListener('input', () => {
  if (input.closest('.form-field').dataset.state === 'error') {
    input.closest('.form-field').dataset.state = '';
    input.removeAttribute('aria-invalid');
  }
});
```

### Select / Dropdown

```html
<div class="form-field">
  <label for="country" class="form-label">Country</label>
  <div class="form-select-wrapper">
    <select id="country" name="country" class="form-select" required>
      <option value="" disabled selected>Select a country</option>
      <option value="us">United States</option>
      <option value="uk">United Kingdom</option>
      <option value="ca">Canada</option>
    </select>
    <svg class="form-select-icon" aria-hidden="true" viewBox="0 0 20 20">
      <path d="M5.23 7.21a.75.75 0 011.06.02L10 11.168l3.71-3.938a.75.75 0 111.08 1.04l-4.25 4.5a.75.75 0 01-1.08 0l-4.25-4.5a.75.75 0 01.02-1.06z"/>
    </svg>
  </div>
</div>
```

```css
.form-select-wrapper {
  position: relative;
}
.form-select {
  appearance: none;
  width: 100%;
  padding: 0.625rem 2.5rem 0.625rem 0.75rem;
  font-size: 1rem;
  border: 1.5px solid var(--color-border);
  border-radius: 0.5rem;
  background: var(--color-bg-surface);
  color: var(--color-text-primary);
  cursor: pointer;
}
.form-select:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px var(--color-accent-subtle);
}
.form-select-icon {
  position: absolute;
  right: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  width: 1.25rem;
  height: 1.25rem;
  fill: var(--color-text-tertiary);
  pointer-events: none;
}
```

### Checkbox & Radio

```html
<fieldset class="form-fieldset">
  <legend class="form-legend">Notification preferences</legend>
  <label class="form-check">
    <input type="checkbox" name="notify-email" class="form-checkbox" checked>
    <span class="form-check-label">Email notifications</span>
  </label>
  <label class="form-check">
    <input type="checkbox" name="notify-push" class="form-checkbox">
    <span class="form-check-label">Push notifications</span>
  </label>
</fieldset>
```

```css
.form-fieldset {
  border: none;
  padding: 0;
  margin: 0;
}
.form-legend {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--color-text-primary);
  margin-bottom: var(--space-3);
}
.form-check {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) 0;
  cursor: pointer;
}
.form-checkbox {
  width: 1.125rem;
  height: 1.125rem;
  accent-color: var(--color-accent);
  cursor: pointer;
}
.form-check-label {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
}
```

### Toggle Switch

```html
<label class="toggle">
  <input type="checkbox" class="toggle-input" role="switch" aria-checked="false">
  <span class="toggle-track"></span>
  <span class="toggle-label">Dark mode</span>
</label>
```

```css
.toggle {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  cursor: pointer;
}
.toggle-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}
.toggle-track {
  position: relative;
  width: 44px;
  height: 24px;
  background: var(--color-border-strong);
  border-radius: 12px;
  transition: background-color 200ms ease;
  flex-shrink: 0;
}
.toggle-track::after {
  content: '';
  position: absolute;
  top: 2px;
  left: 2px;
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  transition: transform 200ms ease;
  box-shadow: 0 1px 3px rgba(0,0,0,0.15);
}
.toggle-input:checked + .toggle-track {
  background: var(--color-accent);
}
.toggle-input:checked + .toggle-track::after {
  transform: translateX(20px);
}
.toggle-input:focus-visible + .toggle-track {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
.toggle-label {
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
}
```

### Multi-Step Form

```html
<form class="wizard">
  <nav class="wizard-steps" aria-label="Form progress">
    <ol>
      <li class="wizard-step completed" aria-current="false">
        <span class="wizard-step-number">1</span>
        <span class="wizard-step-label">Account</span>
      </li>
      <li class="wizard-step active" aria-current="step">
        <span class="wizard-step-number">2</span>
        <span class="wizard-step-label">Profile</span>
      </li>
      <li class="wizard-step" aria-current="false">
        <span class="wizard-step-number">3</span>
        <span class="wizard-step-label">Confirm</span>
      </li>
    </ol>
  </nav>
  <div class="wizard-panel" role="tabpanel">
    <!-- Current step content -->
  </div>
  <footer class="wizard-footer">
    <button type="button" class="btn btn-secondary">Back</button>
    <button type="button" class="btn btn-primary">Continue</button>
  </footer>
</form>
```

```css
.wizard-steps ol {
  display: flex;
  list-style: none;
  padding: 0;
  margin: 0 0 var(--space-8);
}
.wizard-step {
  flex: 1;
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-sm);
  color: var(--color-text-tertiary);
}
.wizard-step.active {
  color: var(--color-accent);
  font-weight: 600;
}
.wizard-step.completed {
  color: var(--color-success-text);
}
.wizard-step-number {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--text-xs);
  font-weight: 600;
  border: 2px solid currentColor;
  flex-shrink: 0;
}
.wizard-step.active .wizard-step-number {
  background: var(--color-accent);
  color: white;
  border-color: var(--color-accent);
}
.wizard-step.completed .wizard-step-number {
  background: var(--color-success);
  color: white;
  border-color: var(--color-success);
}
/* Connector line between steps */
.wizard-step + .wizard-step::before {
  content: '';
  flex: 1;
  height: 2px;
  background: var(--color-border);
  margin: 0 var(--space-2);
}
.wizard-step.completed + .wizard-step::before {
  background: var(--color-success);
}
.wizard-footer {
  display: flex;
  justify-content: space-between;
  margin-top: var(--space-8);
}
```

### Search with Autocomplete

```html
<div class="search-field" role="combobox" aria-expanded="false" aria-haspopup="listbox">
  <label for="search" class="sr-only">Search</label>
  <svg class="search-icon" aria-hidden="true"><use href="#icon-search" /></svg>
  <input type="search" id="search" class="search-input"
         placeholder="Search..." autocomplete="off"
         aria-autocomplete="list" aria-controls="search-results">
  <ul id="search-results" class="search-results" role="listbox" hidden>
    <li role="option" id="result-1">Result one</li>
    <li role="option" id="result-2">Result two</li>
  </ul>
</div>
```

```css
.search-field {
  position: relative;
}
.search-icon {
  position: absolute;
  left: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  width: 1.25rem;
  height: 1.25rem;
  color: var(--color-text-tertiary);
  pointer-events: none;
}
.search-input {
  width: 100%;
  padding: 0.625rem 0.75rem 0.625rem 2.5rem;
  font-size: 1rem;
  border: 1.5px solid var(--color-border);
  border-radius: 0.5rem;
  background: var(--color-bg-surface);
}
.search-results {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
  right: 0;
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border);
  border-radius: 0.5rem;
  box-shadow: 0 8px 24px rgba(0,0,0,0.1);
  list-style: none;
  padding: var(--space-1);
  z-index: var(--z-dropdown);
  max-height: 300px;
  overflow-y: auto;
}
.search-results [role="option"] {
  padding: 0.5rem 0.75rem;
  border-radius: 0.375rem;
  cursor: pointer;
  font-size: var(--text-sm);
}
.search-results [role="option"]:hover,
.search-results [role="option"][aria-selected="true"] {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
}
```

### Complete Form Layout

```html
<form class="form" novalidate>
  <div class="form-section">
    <h3 class="form-section-title">Personal Information</h3>
    <div class="form-fields">
      <div class="form-field">
        <label for="fullname" class="form-label">Full name <span class="form-required">*</span></label>
        <input type="text" id="fullname" class="form-input" required autocomplete="name">
      </div>
      <div class="form-field">
        <label for="email2" class="form-label">Email <span class="form-required">*</span></label>
        <input type="email" id="email2" class="form-input" required autocomplete="email">
      </div>
    </div>
  </div>
  <div class="form-actions">
    <button type="button" class="btn btn-secondary">Cancel</button>
    <button type="submit" class="btn btn-primary">Save</button>
  </div>
</form>
```

```css
.form {
  max-width: 560px;
}
.form-section + .form-section {
  margin-top: var(--space-8);
  padding-top: var(--space-8);
  border-top: 1px solid var(--color-border);
}
.form-section-title {
  font-size: var(--text-md);
  font-weight: 600;
  margin-bottom: var(--space-4);
}
.form-fields {
  display: flex;
  flex-direction: column;
  gap: var(--space-5);
}
.form-required {
  color: var(--color-danger);
}
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
  margin-top: var(--space-8);
  padding-top: var(--space-6);
  border-top: 1px solid var(--color-border);
}
```

---

## Anti-Patterns

- **Placeholder as label** — disappears on input, fails accessibility, no persistent context
- **Validate on every keystroke** — red borders appearing while typing is hostile UX
- **"Invalid input"** — error messages that don't explain how to fix the problem
- **Multi-column forms** — breaks natural top-to-bottom scanning, except for short related fields
- **Required asterisks without explanation** — mark optional fields instead if most fields are required
- **Disabled submit without explanation** — users can't tell why they can't proceed

---

## Accessibility Notes

- Every input MUST have a visible `<label>` with matching `for`/`id`
- Use `<fieldset>` and `<legend>` for groups of related inputs (radio/checkbox groups)
- Error messages must be associated with `aria-describedby` and use `role="alert"` or `aria-live="polite"`
- Use `aria-invalid="true"` on inputs with errors
- Use `autocomplete` attributes for common fields (name, email, address) to help password managers and assistive tech
- Toggle switches need `role="switch"` and `aria-checked`

---

## Related Skills

- [Component Patterns](component-patterns.md) — buttons, inputs, and other base components
- [Feedback & Status](feedback-and-status.md) — toast notifications, success confirmations
- [Content Strategy](../ux/content-strategy.md) — writing error messages and microcopy
- [Accessibility Foundations](../accessibility/accessibility-foundations.md) — ARIA patterns for forms
- [Interaction Patterns](../ux/interaction-patterns.md) — keyboard shortcuts and focus management

---

## Checklist

- [ ] Every input has a visible label (not just placeholder)
- [ ] Validation happens on blur, not on every keystroke
- [ ] Error messages explain how to fix the problem
- [ ] `autocomplete` attributes set on common fields
- [ ] Form works with keyboard only (Tab, Enter, Escape)
- [ ] Required fields are clearly indicated
- [ ] Multi-step forms show progress and allow going back
- [ ] Form fits in one column (except related short fields)
- [ ] Submit button is disabled during submission (with loading state)
- [ ] Success state confirms what was saved
