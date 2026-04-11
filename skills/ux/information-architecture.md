---
name: information-architecture
description: Content structure, hierarchy, wayfinding, and organizational patterns for web and mobile interfaces.
category: ux
related:
  - skills/ui/navigation-patterns.md
  - skills/ux/user-flows.md
  - skills/data-viz/dashboard-design.md
platforms: both
---

# Information Architecture

> Information architecture is the structural design of shared information environments. It determines what goes where, what's grouped with what, and how users find things. Bad IA makes simple tasks feel complex. Good IA makes complex systems feel intuitive.

## Principles

1. **Organize by user mental models, not internal org structure.** Users don't care about your departments. Group by tasks, topics, or workflows.
2. **Flat over deep.** 5 top-level categories with 4 sub-items each beats 2 categories with 10 nested levels. Every level of depth loses users.
3. **Labels should be unambiguous.** If a user hesitates between two nav items, the labels have failed. Test labels with card sorting.
4. **Search complements browse, never replaces it.** Users who know what they want search. Users exploring need clear browsable structure.

---

## Patterns

### IA Models

**Hierarchical (tree):** Most common. Top-level categories branch into subcategories.
- Best for: documentation, e-commerce, content sites
- Risk: too-deep nesting, ambiguous categorization

**Flat (hub and spoke):** All sections are peers accessible from a central hub.
- Best for: dashboards, settings pages, simple apps
- Risk: overwhelm if too many peers

**Sequential (linear):** Ordered steps from start to finish.
- Best for: onboarding, checkout, tutorials, wizards
- Risk: inflexible for users who want to jump ahead

**Matrix (faceted):** Content accessible through multiple dimensions (category, date, author, tag).
- Best for: product catalogs, search results, content libraries
- Risk: complexity if too many facets

### Content Grouping

**Dashboard layout — overview first, then details:**
```
Dashboard (overview)
├── KPI cards (key metrics at a glance)
├── Charts (trends, breakdowns)
├── Recent activity (latest actions)
└── Quick actions (common tasks)
    ↓ Click any card
    Detail View (drill-down)
    ├── Full dataset
    ├── Filters and controls
    └── Export / actions
```

**Settings page — grouped by concern:**
```
Settings
├── Profile (name, avatar, bio)
├── Account (email, password, 2FA)
├── Notifications (email, push, digest frequency)
├── Appearance (theme, language, density)
├── Integrations (connected apps, API keys)
├── Team (members, roles, invitations)
└── Billing (plan, payment method, invoices)
```

**Not like this (organized by implementation):**
```
Settings
├── User Settings        ← what's in here vs Account?
├── Account Settings     ← confusing overlap
├── System Settings      ← too vague
└── Advanced             ← catch-all graveyard
```

### URL Structure

URLs should mirror IA — predictable, readable, hackable:
```
/                           → Dashboard
/projects                   → Project list
/projects/acme-redesign     → Specific project
/projects/acme-redesign/tasks → Project tasks
/settings                   → Settings hub
/settings/profile           → Profile settings
```

Avoid:
```
/app/modules/project/view?id=12847  ← unreadable
/page/3                              ← meaningless
/settings#section-notifications      ← not bookmarkable
```

### Search vs. Browse

| Users who... | Need... |
|---|---|
| Know exactly what they want | Search with autocomplete |
| Are exploring or comparing | Browse with filters and facets |
| Know the category but not the item | Category pages with sorting |
| Want to refine progressively | Faceted filters (price, date, type) |

Provide both. Search is faster for experts; browse is better for discovery.

---

## Anti-Patterns

- **Organizing by org chart** — "Marketing," "Engineering," "Sales" as top-level nav when users think in tasks
- **Catch-all categories** — "Other," "Miscellaneous," "Advanced" are IA failures; redistribute the items
- **Duplicate paths** — same content reachable through different nav paths confuses users
- **Deep nesting** — more than 3 levels requires re-thinking the structure
- **Label ambiguity** — "Resources" vs. "Help" vs. "Support" — which one has the API docs?

---

## Accessibility Notes

- Use landmark regions (`<nav>`, `<main>`, `<aside>`) to expose IA to screen readers
- Heading hierarchy (h1 → h2 → h3) must reflect IA structure
- Breadcrumbs help all users understand their position in the hierarchy
- Search must be keyboard-accessible and announce results to screen readers

---

## Related Skills

- [Navigation Patterns](../ui/navigation-patterns.md) — implementing IA as navigation UI
- [User Flows](user-flows.md) — sequential flows within the IA structure
- [Dashboard Design](../data-viz/dashboard-design.md) — overview-to-detail IA for data

---

## Checklist

- [ ] IA organized by user mental models (not internal structure)
- [ ] No more than 3 levels of navigation depth
- [ ] Top-level categories are mutually exclusive (no ambiguity)
- [ ] URL structure mirrors IA hierarchy
- [ ] Both search and browse are available for content-heavy sections
- [ ] Labels tested for clarity (no ambiguous terms)
- [ ] Heading hierarchy matches IA structure
