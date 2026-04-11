---
name: user-flows
description: Onboarding, authentication, checkout, error recovery, and undo patterns for complete user journeys.
category: ux
related:
  - skills/ui/form-design.md
  - skills/ui/navigation-patterns.md
  - skills/ui/feedback-and-status.md
  - skills/ux/content-strategy.md
platforms: both
---

# User Flows

> A user flow is the complete path from intent to accomplishment. Every screen is a step in a journey — design each step to move users forward with confidence. The best flows feel inevitable: each screen makes the next action obvious.

## Principles

1. **One primary action per step.** Don't split attention. Each screen should have one clear "next thing to do."
2. **Show progress on multi-step flows.** Users need to know where they are and how much is left.
3. **Always provide a way back.** Back buttons, undo, and escape hatches reduce anxiety and encourage exploration.
4. **Design for the error case, not just the happy path.** What happens when payment fails? When the network drops? When validation errors appear?
5. **Reduce time to first value.** Get users to their "aha moment" as fast as possible. Defer optional setup.

---

## Patterns

### Onboarding

**Progressive onboarding (best for most apps):**
```
Step 1: Sign up (minimal: email + password, or SSO)
Step 2: One essential question (role, use case, team size)
Step 3: First action (create first project, import data, invite teammate)
Skip: Everything else deferred to contextual prompts later
```

Design rules:
- Maximum 3 setup steps before the user sees the core product
- Let users skip non-essential steps
- Use contextual tooltips or coach marks after setup instead of upfront tutorials
- Show the product interface early — even before setup is complete

**Coach marks (contextual onboarding):**
```html
<div class="coach-mark" role="tooltip">
  <div class="coach-mark-content">
    <p class="coach-mark-text">Click here to create your first project</p>
    <div class="coach-mark-actions">
      <button class="btn btn-sm btn-ghost">Skip tour</button>
      <button class="btn btn-sm btn-primary">Got it</button>
    </div>
    <span class="coach-mark-step">1 of 3</span>
  </div>
  <div class="coach-mark-arrow" aria-hidden="true"></div>
</div>
```

```css
.coach-mark {
  position: absolute;
  z-index: var(--z-popover);
  max-width: 280px;
}
.coach-mark-content {
  background: var(--color-accent);
  color: white;
  padding: var(--space-4);
  border-radius: 0.625rem;
  box-shadow: 0 8px 24px rgba(0,0,0,0.2);
}
.coach-mark-text {
  font-size: var(--text-sm);
  line-height: 1.5;
  margin-bottom: var(--space-3);
}
.coach-mark-actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-2);
}
.coach-mark-step {
  font-size: var(--text-xs);
  opacity: 0.7;
  display: block;
  margin-top: var(--space-2);
}
```

### Authentication Flow

**Sign Up:**
```
1. Email + Password (or SSO buttons: Google, GitHub, etc.)
2. Email verification (magic link or 6-digit code)
3. Redirect to onboarding
```

**Sign In:**
```
1. Email + Password (with "Forgot password?" link)
   - OR: SSO buttons
   - OR: Magic link option
2. 2FA if enabled (TOTP code or passkey)
3. Redirect to last visited page (not always dashboard)
```

**Password Reset:**
```
1. Enter email address
2. "Check your email" confirmation (show even if email doesn't exist — prevent enumeration)
3. Click link → Set new password (with strength indicator)
4. Auto-sign-in and redirect to app
```

Design rules:
- SSO buttons above email/password (if SSO is primary)
- "Remember me" checkbox for non-sensitive apps
- Password visibility toggle (eye icon)
- Password strength indicator on registration
- Link to sign-up from sign-in (and vice versa)
- Error: "Invalid email or password" (never reveal which one is wrong)

```html
<div class="auth-page">
  <div class="auth-card">
    <h1 class="auth-title">Sign in to your account</h1>
    <div class="auth-sso">
      <button class="btn-sso"><svg aria-hidden="true"><!-- Google --></svg> Continue with Google</button>
      <button class="btn-sso"><svg aria-hidden="true"><!-- GitHub --></svg> Continue with GitHub</button>
    </div>
    <div class="auth-divider"><span>or</span></div>
    <form class="auth-form">
      <div class="form-field">
        <label for="auth-email" class="form-label">Email</label>
        <input type="email" id="auth-email" class="form-input" autocomplete="email" required>
      </div>
      <div class="form-field">
        <div class="form-label-row">
          <label for="auth-password" class="form-label">Password</label>
          <a href="/forgot-password" class="form-label-link">Forgot password?</a>
        </div>
        <input type="password" id="auth-password" class="form-input" autocomplete="current-password" required>
      </div>
      <button type="submit" class="btn btn-primary" style="width:100%">Sign In</button>
    </form>
    <p class="auth-footer">Don't have an account? <a href="/signup">Sign up</a></p>
  </div>
</div>
```

```css
.auth-page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: var(--space-4);
  background: var(--color-bg-page);
}
.auth-card {
  width: 100%;
  max-width: 400px;
  background: var(--color-bg-surface);
  padding: var(--space-8);
  border-radius: 0.75rem;
  border: 1px solid var(--color-border);
}
.auth-title {
  font-size: var(--text-xl);
  font-weight: 700;
  text-align: center;
  margin-bottom: var(--space-6);
}
.auth-sso {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}
.btn-sso {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: 0.625rem;
  border: 1.5px solid var(--color-border);
  border-radius: 0.5rem;
  background: var(--color-bg-surface);
  font-size: var(--text-sm);
  font-weight: 500;
  cursor: pointer;
}
.btn-sso:hover { background: var(--color-bg-surface-raised); }
.auth-divider {
  display: flex;
  align-items: center;
  gap: var(--space-4);
  margin: var(--space-6) 0;
  color: var(--color-text-tertiary);
  font-size: var(--text-sm);
}
.auth-divider::before, .auth-divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--color-border);
}
.auth-form {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}
.form-label-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
}
.form-label-link {
  font-size: var(--text-xs);
  color: var(--color-accent);
}
.auth-footer {
  text-align: center;
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  margin-top: var(--space-6);
}
```

### Error Recovery

Design every error to be recoverable:
- **Network error:** "Unable to connect. Check your connection and try again." + Retry button
- **Server error:** "Something went wrong on our end. We've been notified." + Retry / Go Home
- **Permission error:** "You don't have access to this page. Request access from your admin."
- **Not found:** Custom 404 with search and navigation back to known pages
- **Expired session:** Auto-save draft → show sign-in form → restore state after sign-in

### Undo Pattern

For non-destructive reversible actions, use undo instead of confirmation dialogs:

```html
<div class="toast toast--info" role="status">
  <p class="toast-message">Message archived</p>
  <button class="toast-action">Undo</button>
</div>
```

Implementation approach:
1. Execute the action immediately (optimistic UI)
2. Show a toast with "Undo" button for 5-8 seconds
3. If user clicks Undo: reverse the action
4. If toast expires: commit the action permanently

This is faster and less disruptive than "Are you sure?" dialogs.

---

## Anti-Patterns

- **Long onboarding before value** — users should see the product within 2 minutes of sign-up
- **"Are you sure?" for everything** — use undo for reversible actions, confirmation only for destructive ones
- **Dead-end error pages** — every error must offer a path forward (retry, go back, contact support)
- **Forcing email verification before access** — let users in immediately, verify in background
- **Requiring all profile fields upfront** — collect only what's needed now; ask for the rest later

---

## Accessibility Notes

- Multi-step flows need visible progress indicators
- Authentication forms must support password managers (`autocomplete` attributes)
- Error recovery pages must be navigable by keyboard
- Coach marks should be dismissible with Escape key
- Undo toasts must be announced to screen readers and persist long enough to act on

---

## Related Skills

- [Form Design](../ui/form-design.md) — input patterns for auth and checkout forms
- [Navigation Patterns](../ui/navigation-patterns.md) — wayfinding during multi-step flows
- [Feedback & Status](../ui/feedback-and-status.md) — toasts, progress, and error displays
- [Content Strategy](content-strategy.md) — writing error messages and onboarding copy

---

## Checklist

- [ ] Onboarding is 3 steps or fewer before first value
- [ ] Every step has one clear primary action
- [ ] Progress is visible on multi-step flows
- [ ] Back navigation works on every step
- [ ] Error states offer clear recovery paths
- [ ] Undo is available for reversible actions
- [ ] Auth forms use proper `autocomplete` attributes
- [ ] Session expiry preserves unsaved work
