---
name: android-design
description: Material Design 3 principles, dynamic color, Android navigation, and platform conventions.
category: mobile
related:
  - skills/mobile/ios-design.md
  - skills/mobile/mobile-ux-patterns.md
  - skills/mobile/cross-platform.md
platforms: mobile
---

# Android Design

> Android's Material Design 3 provides a comprehensive, opinionated design system. Material You introduces dynamic color derived from the user's wallpaper, making every device feel personal. Android users expect customization, back-button reliability, and consistent Material components.

## Principles

1. **Material is adaptive.** Design for phones, tablets, foldables, Chromebooks, and wearables from a single foundation.
2. **Dynamic Color is personal.** Material You generates a color scheme from the user's wallpaper. Design with semantic color roles, not fixed colors.
3. **Predictive back and gestures.** Android's back gesture (swipe from edge) must always work and feel predictable.

---

## Patterns

### Navigation Paradigms

**Bottom Navigation Bar:**
- 3-5 destinations
- Always visible on primary screens
- Material 3: pill-shaped active indicator with filled icon
- Labels always visible (don't hide labels to save space)
- Height: 80dp

**Navigation Drawer:**
- For apps with 5+ primary destinations
- Slide from left edge (standard) or as a permanent sidebar (tablets)
- Modal drawer overlays content on phones
- Standard drawer pushes content on tablets

**Top App Bar:**
- Center-aligned (Material 3 default) or small/medium/large
- Large top app bar collapses on scroll (like iOS large titles)
- Contains navigation icon (menu/back), title, and action icons

### Material Design Metrics

```
Top app bar:        64dp (standard), 152dp (large, expanded)
Bottom nav:         80dp
FAB:               56dp (standard), 96dp (large), 40dp (small)
Minimum tap target: 48dp (Material), 44dp on edge
Margin:            16dp standard
Grid:              4dp base grid, 8dp layout grid
Corner radius:     12dp (medium), 16dp (large), 28dp (extra-large/FAB)
```

### Dynamic Color (Material You)

Design with semantic color roles that map to user-generated palettes:

```
Color Roles:
Primary          — Key actions, active states, high emphasis
On Primary       — Text/icons on primary color
Primary Container — Less prominent than primary (selected states)
Secondary        — Less prominent actions
Tertiary         — Accent, complement to primary
Surface          — Backgrounds
Surface Container — Cards, sheets, dialogs
Outline          — Borders, dividers
Error            — Error states
```

Implementation: define your brand colors; Material 3's tonal palette system generates the full scheme.

### Material Components

**FAB (Floating Action Button):**
- One primary FAB per screen (the most important action)
- Bottom-right corner, 16dp from edges
- Disappears on scroll down, reappears on scroll up
- Extended FAB adds a text label

**Chips:**
- Assist chips, filter chips, input chips, suggestion chips
- Height: 32dp
- Used for filters, tags, selections, actions in context

**Bottom Sheet:**
- Standard: non-modal, persistent, draggable
- Modal: overlays content with scrim (like iOS modal sheets)
- Three detent positions: collapsed (peek), half, expanded

**Snackbar:**
- Bottom of screen, above FAB and bottom nav
- Auto-dismiss after 4-10 seconds
- Optional action button (Undo, Retry)
- Max one snackbar at a time

### Android-Specific Patterns

**Predictive Back:** System gesture that shows a preview of the previous screen. All activities and fragments should support this.

**Edge-to-Edge:** Content extends behind system bars (status bar, navigation bar). Use `WindowInsets` to handle padding.

**Adaptive Layouts (WindowSizeClass):**
```
Compact:  < 600dp width (phones)
Medium:   600-840dp (small tablets, foldables)
Expanded: > 840dp (large tablets, desktop)
```

---

## Anti-Patterns

- **iOS-style tab bar on Android** — use Material 3 navigation bar or navigation drawer
- **Ignoring predictive back** — the system back gesture must always work
- **Hard-coded colors** — use Material 3 color roles for dynamic color support
- **Custom action overflow** — use the standard 3-dot overflow menu
- **iOS-style navigation patterns** — no swipe-from-left-to-go-back on Android; use the back gesture
- **Ignoring foldable/tablet layouts** — use `WindowSizeClass` for adaptive UI

---

## Accessibility Notes

- TalkBack is the primary screen reader — test with it
- Support font scaling via `sp` units (scale-independent pixels)
- Content descriptions (`contentDescription`) on all non-text UI elements
- Touch targets: 48dp minimum (Material Design recommendation)
- Support "Extra-dim" and "High contrast text" Android settings
- Use `dp` for all layout dimensions (scales with screen density)

---

## Related Skills

- [iOS Design](ios-design.md) — the counterpart platform
- [Mobile UX Patterns](mobile-ux-patterns.md) — cross-platform mobile patterns
- [Cross-Platform](cross-platform.md) — when to follow Android vs. shared conventions

---

## Checklist

- [ ] Bottom navigation bar or navigation drawer for primary nav
- [ ] Material 3 color roles used (not hard-coded colors)
- [ ] Predictive back gesture supported
- [ ] Edge-to-edge layout with proper WindowInsets
- [ ] `sp` for text sizes, `dp` for dimensions
- [ ] Adaptive layout for different WindowSizeClasses
- [ ] FAB for primary action (if applicable)
- [ ] Touch targets 48dp minimum
- [ ] Tested with TalkBack
