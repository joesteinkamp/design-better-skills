---
name: ios-design
description: Human Interface Guidelines principles, SF Symbols, iOS navigation patterns, and platform conventions.
category: mobile
related:
  - skills/mobile/android-design.md
  - skills/mobile/mobile-ux-patterns.md
  - skills/mobile/cross-platform.md
platforms: mobile
---

# iOS Design

> iOS users expect polish, consistency, and delight. Apple's Human Interface Guidelines (HIG) set a baseline that users internalize — deviating from platform conventions without good reason creates friction. Design that feels native earns trust.

## Principles

1. **Clarity.** Text is legible at every size, icons are precise and readable, adornments are subtle and appropriate, focus on functionality drives design.
2. **Deference.** The UI helps users understand and interact with content without competing with it. Fluid motion, subtle blur, and translucency hint at layers.
3. **Depth.** Distinct visual layers and realistic motion convey hierarchy. Transitions connect the spatial model.

---

## Patterns

### Navigation Paradigms

**Tab Bar (primary nav — bottom):**
- 3-5 tabs maximum
- Always visible (persist across all screens within a tab)
- Use SF Symbols for icons, with text labels
- Active tab uses filled icon, inactive uses outlined
- Height: 49pt (83pt including safe area on notched devices)

**Navigation Controller (push/pop stack):**
- Large title that collapses on scroll (`prefersLargeTitles`)
- Back button always top-left (system provides it automatically)
- Swipe from left edge to go back (don't disable this gesture)

**Modal / Sheet:**
- Pull-down to dismiss (standard behavior since iOS 13)
- Modal height: `.medium` (half screen) or `.large` (near full)
- Use for focused tasks that interrupt the main flow

### iOS Design Metrics

```
Navigation bar:     44pt height (standard), 96pt (large title)
Tab bar:           49pt + safe area
Status bar:        44pt (notched), 20pt (legacy)
Minimum tap target: 44x44pt
Margin:            16pt standard, 20pt on larger iPhones
Safe area bottom:  34pt (notched devices)
Corner radius:     10pt (cards), match device corners for full-screen
```

### SF Symbols

Apple's icon system with 5000+ symbols. Use them for native feel.
- Support Dynamic Type scaling
- Available in 9 weights and 3 scales
- Rendering modes: monochrome, hierarchical, palette, multicolor
- Always pair with text labels for accessibility

### System Colors

```
iOS Dynamic Colors (adapt to light/dark automatically):
.label           — Primary text
.secondaryLabel  — Secondary text
.tertiaryLabel   — Tertiary text
.systemBackground — Page background
.secondarySystemBackground — Cards
.tertiarySystemBackground — Grouped content inside cards
.tintColor       — Accent/interactive color
.systemRed/Green/Blue/etc. — Semantic status colors
```

### Dynamic Type

Support the user's preferred text size. Sizes range from `xSmall` to `AX5` (largest accessibility size).

```
Text Styles (recommended, scale automatically):
.largeTitle    — 34pt → scales up to 44pt+
.title1        — 28pt
.title2        — 22pt
.title3        — 20pt
.headline      — 17pt semibold
.body          — 17pt (the standard body text)
.callout       — 16pt
.subheadline   — 15pt
.footnote      — 13pt
.caption1      — 12pt
.caption2      — 11pt
```

### iOS-Specific Patterns

**Search bar:** Collapses into navigation bar, expands on tap, with suggestions.

**Pull to refresh:** Native behavior on scroll views. Don't override or remove.

**Haptic feedback:** Use UIFeedbackGenerator for button taps, success/error states, and selection changes.

**Context menus:** Long-press reveals a preview with action menu. Use for secondary actions.

**Swipe actions:** Swipe left on list rows to reveal actions (delete, archive, flag). Swipe right for primary action.

### Settings Screen

Use grouped table view (`.insetGrouped` style):
```
[Profile Section]
  Name                    Alex Chen >
  Email                   alex@example.com >

[Preferences]
  Notifications                    [toggle]
  Dark Mode                Auto >
  Language                English >

[About]
  Version                     2.1.0
  Terms of Service                >
  Privacy Policy                  >
```

---

## Anti-Patterns

- **Custom back button** — use the system back gesture and button; users expect swipe-from-left
- **Tab bar with more than 5 items** — use "More" tab if needed, but prefer simplifying
- **Non-standard navigation** — hamburger menus on iOS feel foreign; use tab bars
- **Ignoring safe areas** — content behind the notch or home indicator
- **Disabling swipe-to-go-back** — users rely on this gesture
- **Custom pull-to-refresh animation** — stick to the system refresh control

---

## Accessibility Notes

- Support Dynamic Type for all text (test at largest accessibility sizes)
- VoiceOver is the primary screen reader — test with it
- Support Bold Text and Increased Contrast settings
- Minimum tap target: 44x44pt (Apple's explicit recommendation)
- Use system semantic colors for automatic dark mode and accessibility mode support

---

## Related Skills

- [Android Design](android-design.md) — the counterpart platform
- [Mobile UX Patterns](mobile-ux-patterns.md) — cross-platform mobile patterns
- [Cross-Platform](cross-platform.md) — when to follow iOS vs. shared conventions

---

## Checklist

- [ ] Tab bar used for primary navigation (3-5 tabs)
- [ ] Large titles and standard navigation bar
- [ ] SF Symbols used for icons
- [ ] Dynamic Type supported (test at largest sizes)
- [ ] Safe areas respected on all edges
- [ ] Swipe-to-go-back works
- [ ] System colors used for automatic dark mode
- [ ] Haptic feedback on key interactions
- [ ] Tested with VoiceOver
