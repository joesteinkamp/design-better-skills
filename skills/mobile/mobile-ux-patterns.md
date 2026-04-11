---
name: mobile-ux-patterns
description: Bottom sheets, gesture patterns, pull-to-refresh, offline-first, and mobile-specific interaction patterns.
category: mobile
related:
  - skills/mobile/ios-design.md
  - skills/mobile/android-design.md
  - skills/ux/interaction-patterns.md
  - skills/motion/animation-principles.md
platforms: mobile
---

# Mobile UX Patterns

> Mobile interactions are fundamentally different from desktop. Users have one thumb, a small viewport, unreliable networks, and frequent interruptions. These patterns solve for those constraints with touch-native, gesture-driven, resilient interfaces.

## Principles

1. **Thumb zone is king.** Primary actions belong at the bottom of the screen where thumbs can reach. Top corners are the hardest to reach one-handed.
2. **Gestures should be discoverable.** Swipe, pull, long-press are powerful but invisible. Pair with visual affordances and provide alternative touch targets.
3. **Offline-first, not offline-tolerant.** Assume the network will fail. Cache aggressively, queue actions, sync when possible.
4. **Interruption-resilient.** Users switch apps, receive calls, lose signal. Auto-save everything. Restore state perfectly.

---

## Patterns

### Bottom Sheet

The mobile alternative to modals and dropdowns.

**Three positions:**
- **Peek:** Small visible area (handle bar + title), swipe up to expand
- **Half:** Shows main content, covers bottom half of screen
- **Full:** Nearly full screen, with drag handle to dismiss

```css
/* Web implementation of bottom sheet */
.bottom-sheet {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--color-bg-surface);
  border-radius: 1rem 1rem 0 0;
  box-shadow: 0 -4px 24px rgba(0,0,0,0.1);
  z-index: var(--z-overlay);
  transform: translateY(100%);
  transition: transform 300ms cubic-bezier(0.32, 0.72, 0, 1);
  max-height: 90vh;
  overflow-y: auto;
  padding-bottom: env(safe-area-inset-bottom);
}
.bottom-sheet.open {
  transform: translateY(0);
}
.bottom-sheet-handle {
  width: 36px;
  height: 4px;
  background: var(--color-border-strong);
  border-radius: 2px;
  margin: var(--space-3) auto var(--space-4);
}
```

### Swipe Actions

Swipe left on a list item to reveal action buttons.

```html
<div class="swipe-item">
  <div class="swipe-actions-right">
    <button class="swipe-action swipe-action--danger">Delete</button>
    <button class="swipe-action swipe-action--warning">Archive</button>
  </div>
  <div class="swipe-content">
    <span>Inbox item content</span>
  </div>
</div>
```

```css
.swipe-item {
  position: relative;
  overflow: hidden;
}
.swipe-content {
  position: relative;
  background: var(--color-bg-surface);
  padding: var(--space-4);
  transition: transform 200ms ease;
  z-index: 1;
}
.swipe-actions-right {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  display: flex;
}
.swipe-action {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 var(--space-6);
  color: white;
  font-weight: 600;
  font-size: var(--text-sm);
  border: none;
}
.swipe-action--danger { background: var(--color-danger); }
.swipe-action--warning { background: var(--color-warning); }
```

### Pull to Refresh

```css
.pull-indicator {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 0;
  overflow: hidden;
  transition: height 200ms ease;
}
.pull-indicator.pulling {
  height: 60px;
}
.pull-indicator .spinner {
  opacity: 0;
  transition: opacity 200ms;
}
.pull-indicator.refreshing .spinner {
  opacity: 1;
}
```

### Offline-First Patterns

**Connection status indicator:**
```html
<div class="offline-banner" role="alert" hidden>
  <svg aria-hidden="true"><use href="#icon-wifi-off" /></svg>
  <span>You're offline. Changes will sync when you reconnect.</span>
</div>
```

```css
.offline-banner {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  background: var(--color-warning-bg);
  color: var(--color-warning-text);
  font-size: var(--text-sm);
  text-align: center;
  justify-content: center;
}
```

**Design rules for offline:**
- Cache critical data on first load
- Queue write actions locally, sync when online
- Show "syncing" indicator when reconnected
- Never silently fail — tell users what happened and what will happen next
- Timestamps show "Last synced: 5 min ago" for offline data

### App Onboarding (Mobile)

**Permission requests:** Ask in context (when the user does something that needs the permission), not upfront.

```
❌ On first launch: "Allow notifications? Allow location? Allow camera?"
✅ When user taps "Take Photo": "Camera access is needed to take a photo. Allow?"
```

**Walkthrough (if needed):** Maximum 3 screens, swipeable, with a "Skip" button. Focus on value, not features.

### Gesture Guidelines

| Gesture | Convention | Use for |
|---------|-----------|---------|
| Tap | Primary action | Buttons, links, selections |
| Long press | Secondary actions | Context menus, drag initiation |
| Swipe left | Destructive/secondary action | Delete, archive on list items |
| Swipe right | Primary action | Mark complete, accept |
| Swipe down | Dismiss or refresh | Close modal, refresh content |
| Pinch | Scale | Zoom images, maps |
| Two-finger scroll | Scroll within scroll | Maps within scrolling pages |

---

## Anti-Patterns

- **Important actions at the top** — hardest to reach one-handed; put them at the bottom
- **Non-dismissible overlays** — every modal/sheet must be dismissible by tapping outside or swiping down
- **No offline handling** — blank screens or generic errors when offline is hostile UX
- **Permission requests on launch** — ask in context when the user actually needs the feature
- **Hidden gestures with no alternative** — swipe actions must also be accessible via visible buttons
- **Not preserving state** — losing form data, scroll position, or unsaved work on app switch

---

## Accessibility Notes

- Gestures must have tap-target alternatives (WCAG 2.5.1)
- Bottom sheets need proper focus trapping
- Swipe actions need visible button alternatives for motor-impaired users
- Offline states must be announced to screen readers
- All gesture shortcuts must be discoverable

---

## Related Skills

- [iOS Design](ios-design.md) — iOS-specific patterns and conventions
- [Android Design](android-design.md) — Material Design patterns
- [Interaction Patterns](../ux/interaction-patterns.md) — general interaction design
- [Animation Principles](../motion/animation-principles.md) — gesture-driven animation

---

## Checklist

- [ ] Primary actions are in the thumb zone (bottom of screen)
- [ ] Bottom sheets used instead of centered modals on mobile
- [ ] Swipe actions have tap-target alternatives
- [ ] Offline state is handled with clear messaging
- [ ] State is preserved across app switches
- [ ] Permission requests happen in context (not on launch)
- [ ] Pull-to-refresh available on list/feed screens
- [ ] All gestures are discoverable
