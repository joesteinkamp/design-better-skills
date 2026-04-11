---
name: content-strategy
description: Microcopy principles, error messages, button labels, empty states, and UI writing guidelines.
category: ux
related:
  - skills/ui/form-design.md
  - skills/ui/feedback-and-status.md
  - skills/ui/data-display.md
  - skills/ux/user-flows.md
platforms: both
---

# Content Strategy

> Words are interface elements. A well-written error message prevents a support ticket. A clear button label eliminates hesitation. A thoughtful empty state converts confusion into action. Every string in your UI is a design decision.

## Principles

1. **Clear over clever.** Puns and personality are nice, but clarity always wins. If a user has to think about what a button does, the label has failed.
2. **Action-oriented labels.** "Save changes" not "OK." "Delete account" not "Yes." Labels should describe what happens when you click.
3. **Front-load the important word.** "Settings for notifications" not "Notifications settings configuration." The first word should tell users if they're in the right place.
4. **Write for scanning, not reading.** Short sentences. Simple words. One idea per line.

---

## Patterns

### Button Labels

```
✅ Good                    ❌ Bad
Save changes              Submit
Create project            OK
Delete account            Yes
Download invoice          Click here
Send invitation           Process
Sign in                   Go
Upload file               Continue (ambiguous)
```

Rules:
- Start with a verb (Save, Create, Delete, Send, Upload)
- Be specific about what happens ("Delete project" not just "Delete")
- Match the action to the consequence ("Delete permanently" for irreversible actions)
- Confirmation dialogs: repeat the action in the button ("Delete project" not "OK")

### Error Messages

**Formula: What happened + Why + How to fix**

```
✅ "Email address is already registered. Sign in instead, or use a different email."
❌ "Error: Duplicate entry"

✅ "Password must be at least 8 characters. Add 3 more characters."
❌ "Invalid password"

✅ "Unable to save. Check your internet connection and try again."
❌ "Error 500"

✅ "File must be under 10MB. Your file is 14.2MB. Try compressing it first."
❌ "File too large"

✅ "This email doesn't look right. Did you mean name@gmail.com?"
❌ "Invalid email format"
```

### Empty State Copy

**First use (no data yet):**
```
Title:  No projects yet
Body:   Create your first project to start organizing work
        and collaborating with your team.
CTA:    Create a Project
```

**No results (search/filter):**
```
Title:  No results for "quantum physics"
Body:   Try different keywords or remove some filters.
CTA:    Clear filters
```

**Completed state (all done):**
```
Title:  All caught up!
Body:   You've completed all your tasks for today.
        New tasks will appear here when assigned.
```

**Error state:**
```
Title:  Unable to load projects
Body:   We're having trouble connecting to the server.
        This is usually temporary.
CTA:    Try again
```

### Confirmation Dialog Copy

```
Reversible action:
  Title:  Archive this project?
  Body:   You can restore it from the archive at any time.
  CTA:    Archive project  |  Cancel

Destructive action:
  Title:  Delete this project?
  Body:   This will permanently delete "My Project" and all its data.
          This action cannot be undone.
  CTA:    Delete project  |  Cancel

High-stakes action:
  Title:  Publish changes to production?
  Body:   These changes will be visible to all users immediately.
          3 files modified, 1 new endpoint added.
  CTA:    Publish to production  |  Review changes
```

### Tooltip & Help Text

```
Tooltip:  Brief, single line, answers "what is this?"
          Example: "Keyboard shortcut: Ctrl+K"

Help text: Below a form field, answers "what should I enter?"
          Example: "Use your company email for SSO to work"

Inline link: Within text, answers "where can I learn more?"
          Example: "Learn more about permissions →"
```

Rules:
- Tooltips: max 1 sentence, triggered on hover/focus
- Help text: always visible (not tooltip-gated), under the input
- Don't use tooltips to fix bad labels — fix the label instead

### Loading & Status Messages

```
Loading:
  Brief:    "Loading..."
  Better:   "Loading your projects..."
  Best:     "Loading 24 projects..." (specific)

Saving:
  Brief:    "Saving..."
  Better:   "Saving changes..."
  Success:  "Changes saved" (auto-dismiss after 3s)
  
Processing:
  Brief:    "Processing..."
  Better:   "Analyzing 3 files..."
  Progress: "Analyzing file 2 of 3..."
```

### Accessibility Labels

```html
<!-- Icon buttons need aria-label -->
<button aria-label="Close dialog">
  <svg aria-hidden="true"><!-- X icon --></svg>
</button>

<!-- Images need meaningful alt text -->
<img alt="Bar chart showing revenue growth from $2M to $5M in Q4" src="chart.png">
<!-- NOT: alt="chart" or alt="image" -->

<!-- Links need context -->
<a href="/report">View Q4 revenue report</a>
<!-- NOT: <a href="/report">Click here</a> -->

<!-- Form labels should be explicit -->
<label for="search">Search projects</label>
<!-- NOT: relying on placeholder as the only label -->
```

---

## Anti-Patterns

- **"Click here"** — links should describe the destination, not the action of clicking
- **"Something went wrong"** — the laziest error message; always explain what and how to fix
- **Technical jargon** — "ECONNRESET" or "null reference" exposed to users
- **Walls of text** — in dialogs, onboarding, or tooltips. If it's more than 2 sentences, it won't be read
- **Inconsistent terminology** — calling it "project" in one place and "workspace" in another
- **Placeholder as label** — placeholders disappear on input; always use visible labels

---

## Accessibility Notes

- All images need meaningful `alt` text (describe the content, not "image of...")
- Icon buttons must have `aria-label` or visually hidden text
- Links must describe their destination (not "click here" or "read more")
- Error messages must be associated with inputs via `aria-describedby`
- Status messages should use `aria-live` regions

---

## Related Skills

- [Form Design](../ui/form-design.md) — writing form labels, validation messages
- [Feedback & Status](../ui/feedback-and-status.md) — toast and alert copy
- [Data Display](../ui/data-display.md) — empty state copy
- [User Flows](user-flows.md) — onboarding and error recovery copy

---

## Checklist

- [ ] Button labels are action-specific verbs ("Save changes" not "OK")
- [ ] Error messages explain what happened and how to fix it
- [ ] Empty states have copy and a CTA
- [ ] Terminology is consistent across the entire interface
- [ ] No technical jargon in user-facing messages
- [ ] All icon buttons have aria-labels
- [ ] All images have meaningful alt text
- [ ] Confirmation dialogs repeat the action in the button label
