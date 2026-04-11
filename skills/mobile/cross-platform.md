---
name: cross-platform
description: Shared patterns across iOS and Android, platform divergence decisions, and when to adapt vs. unify.
category: mobile
related:
  - skills/mobile/ios-design.md
  - skills/mobile/android-design.md
  - skills/mobile/mobile-ux-patterns.md
  - skills/responsive/responsive-strategy.md
platforms: both
---

# Cross-Platform Design

> Building for both iOS and Android means making constant decisions about where to converge (shared brand, consistent features) and where to diverge (platform navigation, system fonts, native controls). Get this wrong and your app feels foreign on one platform. Get it right and it feels native everywhere while maintaining brand identity.

## Principles

1. **Feature parity, not pixel parity.** Both platforms should offer the same capabilities, but the implementation should respect platform conventions.
2. **Converge on content and brand, diverge on interaction.** Your brand colors, typography, and content are consistent. Navigation patterns, gestures, and system integrations follow the platform.
3. **When in doubt, follow the platform.** Users spend 90% of their time in other apps. Following platform conventions reduces learning cost.

---

## Patterns

### What to Share (Converge)

- **Brand identity:** logo, brand colors, tone of voice, illustration style
- **Content and data:** same information, same features, same business logic
- **Typography (partially):** brand display font for headings; system font for body text
- **Color palette:** same semantic tokens, platform-specific adjustments for dark mode
- **Information architecture:** same content structure and hierarchy
- **Feature set:** all features available on both platforms (no iOS-exclusive features)

### What to Adapt (Diverge)

| Element | iOS | Android |
|---------|-----|---------|
| **Primary nav** | Bottom tab bar (3-5 items) | Bottom navigation bar or navigation drawer |
| **Back navigation** | Swipe from left edge, back button top-left | System back gesture (swipe from either edge) |
| **Page titles** | Large title in navigation bar | Top app bar (center or left aligned) |
| **System font** | San Francisco (SF Pro) | Roboto |
| **Action placement** | Top-right of navigation bar | FAB or top app bar |
| **Alerts** | Centered alert dialog | Material dialog |
| **Selection** | Switches are green when on | Material switches with thumb track |
| **Search** | Search bar that expands from nav | Search in top app bar |
| **Menus** | Context menu (long press preview) | Overflow menu (3 dots), popup menu |
| **Sheets** | iOS sheet with detents | Material bottom sheet with detents |
| **Dates** | iOS date picker (wheel or inline) | Material date picker (calendar) |

### Typography Mapping

```
Shared approach:
- Display/headings: Brand font (same across platforms)
- Body/UI text: System font (SF Pro on iOS, Roboto on Android)
- Mono: Platform mono (SF Mono on iOS, Roboto Mono on Android)

Size mapping (approximate):
iOS         Android       Semantic
34pt        34sp          Display / Large Title
28pt        28sp          Title 1
22pt        22sp          Title 2
17pt        16sp          Body
15pt        14sp          Subheadline
13pt        12sp          Footnote / Caption
```

### Navigation Architecture Mapping

```
iOS Pattern              →    Android Equivalent
──────────────────────────────────────────────────
Tab Bar                  →    Bottom Navigation Bar
Navigation Controller    →    Fragment back stack
Modal Sheet              →    Bottom Sheet (modal)
Action Sheet             →    Bottom Sheet (standard)
Page Sheet               →    Full-screen dialog
Alert                    →    AlertDialog
Search Bar               →    SearchView in TopAppBar
```

### Responsive Web as Cross-Platform

For web apps that serve both mobile and desktop:
- Use responsive CSS for a single codebase
- Detect iOS vs Android via user agent for minor platform-specific adjustments
- Use `@supports` and feature detection over platform detection
- PWA (Progressive Web App) bridges the gap between web and native

---

## Anti-Patterns

- **Identical UI on both platforms** — looks foreign on at least one platform
- **iOS design on Android** — tab bars with iOS styling, no Material components
- **Android design on iOS** — FAB on iOS, hamburger menu instead of tab bar
- **Platform-exclusive features** — users switch platforms and expect feature parity
- **Ignoring platform gestures** — disabling swipe-to-go-back on iOS, or back gesture on Android

---

## Accessibility Notes

- Both platforms have screen readers (VoiceOver / TalkBack) — test on both
- Dynamic Type (iOS) and font scaling (Android) must be supported
- System accessibility settings (bold text, high contrast, reduce motion) vary by platform
- Touch target minimums: 44pt (iOS), 48dp (Android)

---

## Related Skills

- [iOS Design](ios-design.md) — iOS-specific patterns
- [Android Design](android-design.md) — Android/Material patterns
- [Mobile UX Patterns](mobile-ux-patterns.md) — shared mobile interaction patterns
- [Responsive Strategy](../responsive/responsive-strategy.md) — web-based cross-platform approach

---

## Checklist

- [ ] Feature parity across platforms
- [ ] Navigation follows platform convention (tab bar vs. bottom nav)
- [ ] System fonts used for body text
- [ ] Back navigation works per platform (swipe-left iOS, system gesture Android)
- [ ] Platform-specific controls used (pickers, switches, alerts)
- [ ] Tested on both platforms with native screen readers
- [ ] Brand identity is consistent across platforms
- [ ] Accessibility settings respected on each platform
