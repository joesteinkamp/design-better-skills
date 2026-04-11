---
name: navigation-patterns
description: Navigation bars, sidebars, tabs, breadcrumbs, command palettes, and pagination patterns for web and mobile.
category: ui
related:
  - skills/ux/information-architecture.md
  - skills/ui/component-patterns.md
  - skills/responsive/responsive-patterns.md
  - skills/mobile/mobile-ux-patterns.md
  - skills/accessibility/keyboard-and-focus.md
platforms: both
---

# Navigation Patterns

> Navigation is wayfinding. Users should always know where they are, where they can go, and how to get back. When navigation is right, users don't think about it. When it's wrong, every task feels harder than it should.

## Principles

1. **Users should always know where they are.** Active state, breadcrumbs, page titles — at least one must be present at all times.
2. **Three clicks max to any destination.** Deep navigation hierarchies lose users. Flatten when possible.
3. **Primary navigation is persistent.** Don't hide the main nav behind a hamburger on desktop. On mobile, bottom tabs beat hamburger menus.
4. **Navigation structure reflects mental models, not org charts.** Group by user tasks, not internal departments.

---

## Patterns

### Top Navigation Bar

```html
<header class="topnav">
  <a href="/" class="topnav-logo" aria-label="Home">
    <svg aria-hidden="true"><!-- Logo --></svg>
    <span>Brand</span>
  </a>
  <nav class="topnav-links" aria-label="Main navigation">
    <a href="/products" class="topnav-link active" aria-current="page">Products</a>
    <a href="/pricing" class="topnav-link">Pricing</a>
    <a href="/docs" class="topnav-link">Docs</a>
  </nav>
  <div class="topnav-actions">
    <button class="btn btn-ghost btn-sm">Log In</button>
    <button class="btn btn-primary btn-sm">Sign Up</button>
  </div>
</header>
```

```css
.topnav {
  display: flex;
  align-items: center;
  gap: var(--space-8);
  padding: 0 var(--space-6);
  height: 64px;
  border-bottom: 1px solid var(--color-border);
  background: var(--color-bg-surface);
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
}
.topnav-logo {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  font-weight: 700;
  color: var(--color-text-primary);
  text-decoration: none;
}
.topnav-links {
  display: flex;
  gap: var(--space-1);
}
.topnav-link {
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--color-text-secondary);
  text-decoration: none;
  border-radius: 0.375rem;
  transition: color 150ms, background 150ms;
}
.topnav-link:hover {
  color: var(--color-text-primary);
  background: var(--color-bg-surface-raised);
}
.topnav-link.active {
  color: var(--color-text-primary);
  background: var(--color-bg-surface-raised);
}
.topnav-actions {
  margin-left: auto;
  display: flex;
  gap: var(--space-2);
}
```

### Sidebar Navigation

```html
<aside class="sidebar" aria-label="App navigation">
  <nav class="sidebar-nav">
    <div class="sidebar-section">
      <span class="sidebar-section-label">Workspace</span>
      <a href="/dashboard" class="sidebar-item active" aria-current="page">
        <svg aria-hidden="true"><use href="#icon-home" /></svg>
        Dashboard
      </a>
      <a href="/projects" class="sidebar-item">
        <svg aria-hidden="true"><use href="#icon-folder" /></svg>
        Projects
        <span class="sidebar-badge">12</span>
      </a>
      <a href="/tasks" class="sidebar-item">
        <svg aria-hidden="true"><use href="#icon-check" /></svg>
        Tasks
      </a>
    </div>
    <div class="sidebar-section">
      <span class="sidebar-section-label">Settings</span>
      <a href="/team" class="sidebar-item">
        <svg aria-hidden="true"><use href="#icon-users" /></svg>
        Team
      </a>
      <a href="/settings" class="sidebar-item">
        <svg aria-hidden="true"><use href="#icon-cog" /></svg>
        Settings
      </a>
    </div>
  </nav>
</aside>
```

```css
.sidebar {
  width: 240px;
  height: 100vh;
  position: sticky;
  top: 0;
  border-right: 1px solid var(--color-border);
  background: var(--color-bg-surface);
  padding: var(--space-4);
  overflow-y: auto;
  flex-shrink: 0;
}
.sidebar-section + .sidebar-section {
  margin-top: var(--space-6);
}
.sidebar-section-label {
  display: block;
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--color-text-tertiary);
  padding: var(--space-2) var(--space-3);
}
.sidebar-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  text-decoration: none;
  border-radius: 0.375rem;
  transition: background 150ms, color 150ms;
}
.sidebar-item:hover {
  background: var(--color-bg-surface-raised);
  color: var(--color-text-primary);
}
.sidebar-item.active {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
  font-weight: 500;
}
.sidebar-item svg {
  width: 1.125rem;
  height: 1.125rem;
  flex-shrink: 0;
}
.sidebar-badge {
  margin-left: auto;
  font-size: var(--text-xs);
  font-weight: 500;
  color: var(--color-text-tertiary);
  background: var(--color-bg-surface-raised);
  padding: 0.0625rem 0.375rem;
  border-radius: 9999px;
}
```

### Tabs

```html
<div class="tabs" role="tablist" aria-label="Account settings">
  <button role="tab" class="tab active" aria-selected="true" aria-controls="panel-general" id="tab-general">
    General
  </button>
  <button role="tab" class="tab" aria-selected="false" aria-controls="panel-security" id="tab-security">
    Security
  </button>
  <button role="tab" class="tab" aria-selected="false" aria-controls="panel-billing" id="tab-billing">
    Billing
  </button>
</div>
<div role="tabpanel" id="panel-general" aria-labelledby="tab-general">
  <!-- Tab content -->
</div>
```

```css
.tabs {
  display: flex;
  border-bottom: 1px solid var(--color-border);
  gap: 0;
}
.tab {
  padding: var(--space-3) var(--space-4);
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--color-text-secondary);
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  cursor: pointer;
  transition: color 150ms, border-color 150ms;
  margin-bottom: -1px;
}
.tab:hover {
  color: var(--color-text-primary);
}
.tab.active,
.tab[aria-selected="true"] {
  color: var(--color-accent);
  border-bottom-color: var(--color-accent);
}
.tab:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: -2px;
  border-radius: 0.25rem 0.25rem 0 0;
}
```

### Breadcrumbs

```html
<nav aria-label="Breadcrumb">
  <ol class="breadcrumbs">
    <li><a href="/">Home</a></li>
    <li><a href="/products">Products</a></li>
    <li><a href="/products/widgets">Widgets</a></li>
    <li aria-current="page">Blue Widget Pro</li>
  </ol>
</nav>
```

```css
.breadcrumbs {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-1);
  list-style: none;
  padding: 0;
  font-size: var(--text-sm);
}
.breadcrumbs li {
  display: flex;
  align-items: center;
}
.breadcrumbs li + li::before {
  content: '/';
  margin-right: var(--space-1);
  color: var(--color-text-tertiary);
}
.breadcrumbs a {
  color: var(--color-text-secondary);
  text-decoration: none;
}
.breadcrumbs a:hover {
  color: var(--color-accent);
  text-decoration: underline;
}
.breadcrumbs [aria-current="page"] {
  color: var(--color-text-primary);
  font-weight: 500;
}
```

### Command Palette

```html
<dialog class="command-palette" id="command-palette" aria-label="Command palette">
  <div class="command-palette-search">
    <svg aria-hidden="true" class="command-palette-icon"><use href="#icon-search" /></svg>
    <input type="text" placeholder="Type a command or search..."
           aria-autocomplete="list" aria-controls="command-list" autofocus>
    <kbd class="command-palette-kbd">Esc</kbd>
  </div>
  <ul id="command-list" class="command-palette-results" role="listbox">
    <li class="command-palette-group-label" role="presentation">Pages</li>
    <li role="option" class="command-palette-item selected">
      <svg aria-hidden="true"><use href="#icon-file" /></svg>
      <span>Dashboard</span>
      <kbd>G D</kbd>
    </li>
    <li role="option" class="command-palette-item">
      <svg aria-hidden="true"><use href="#icon-file" /></svg>
      <span>Settings</span>
      <kbd>G S</kbd>
    </li>
  </ul>
</dialog>
```

```css
.command-palette {
  max-width: 560px;
  width: calc(100% - var(--space-8));
  border: 1px solid var(--color-border);
  border-radius: 0.75rem;
  padding: 0;
  background: var(--color-bg-surface);
  box-shadow: 0 16px 48px rgba(0,0,0,0.2);
  overflow: hidden;
  margin-top: 20vh;
}
.command-palette::backdrop {
  background: rgba(0,0,0,0.4);
  backdrop-filter: blur(4px);
}
.command-palette-search {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}
.command-palette-search input {
  flex: 1;
  border: none;
  outline: none;
  font-size: var(--text-md);
  background: transparent;
  color: var(--color-text-primary);
}
.command-palette-icon {
  width: 1.25rem;
  height: 1.25rem;
  color: var(--color-text-tertiary);
}
.command-palette-kbd {
  font-size: var(--text-xs);
  padding: 0.125rem 0.375rem;
  background: var(--color-bg-surface-raised);
  border: 1px solid var(--color-border);
  border-radius: 0.25rem;
  color: var(--color-text-tertiary);
  font-family: var(--font-mono);
}
.command-palette-results {
  max-height: 320px;
  overflow-y: auto;
  padding: var(--space-2);
  list-style: none;
}
.command-palette-group-label {
  font-size: var(--text-xs);
  font-weight: 600;
  color: var(--color-text-tertiary);
  padding: var(--space-2) var(--space-3);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.command-palette-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: 0.375rem;
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  cursor: pointer;
}
.command-palette-item:hover,
.command-palette-item.selected {
  background: var(--color-accent-subtle);
  color: var(--color-accent);
}
.command-palette-item kbd {
  margin-left: auto;
}
```

### Pagination

```html
<nav aria-label="Pagination">
  <ul class="pagination">
    <li><a href="?page=1" class="page-link" aria-label="Previous page">&laquo;</a></li>
    <li><a href="?page=1" class="page-link">1</a></li>
    <li><a href="?page=2" class="page-link active" aria-current="page">2</a></li>
    <li><a href="?page=3" class="page-link">3</a></li>
    <li><span class="page-ellipsis">&hellip;</span></li>
    <li><a href="?page=12" class="page-link">12</a></li>
    <li><a href="?page=3" class="page-link" aria-label="Next page">&raquo;</a></li>
  </ul>
</nav>
```

```css
.pagination {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  list-style: none;
  padding: 0;
}
.page-link {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 36px;
  height: 36px;
  padding: 0 var(--space-2);
  font-size: var(--text-sm);
  color: var(--color-text-secondary);
  text-decoration: none;
  border-radius: 0.375rem;
  transition: background 150ms, color 150ms;
}
.page-link:hover { background: var(--color-bg-surface-raised); }
.page-link.active {
  background: var(--color-accent);
  color: white;
  font-weight: 600;
}
.page-ellipsis {
  padding: 0 var(--space-1);
  color: var(--color-text-tertiary);
}
```

---

## Anti-Patterns

- **Hamburger menu on desktop** — hides primary navigation, reduces discoverability
- **More than 7 top-level nav items** — overloads working memory; consolidate or use grouped navigation
- **No active state** — users can't tell where they are
- **Navigation deeper than 3 levels** — flatten the IA or add search
- **Inconsistent navigation placement** — nav should be in the same location on every page

---

## Accessibility Notes

- Use `<nav>` with distinct `aria-label` for each navigation region
- Active page needs `aria-current="page"`
- Tab panels need `role="tablist"`, `role="tab"`, `role="tabpanel"` with proper `aria-controls`/`aria-labelledby`
- Keyboard: arrow keys navigate within tabs/menus, Tab moves between navigation regions
- Command palette needs `role="combobox"` with `aria-autocomplete="list"`
- Breadcrumbs use an `<ol>` inside `<nav aria-label="Breadcrumb">`

---

## Related Skills

- [Information Architecture](../ux/information-architecture.md) — structuring navigation hierarchy
- [Responsive Patterns](../responsive/responsive-patterns.md) — responsive navigation transformations
- [Mobile UX Patterns](../mobile/mobile-ux-patterns.md) — bottom navigation, drawer patterns
- [Keyboard & Focus](../accessibility/keyboard-and-focus.md) — focus management in navigation

---

## Checklist

- [ ] Active page/section is clearly indicated
- [ ] Navigation is consistent across all pages
- [ ] Mobile navigation is accessible (not just a hamburger)
- [ ] Keyboard navigation works (arrow keys within menus, Tab between sections)
- [ ] `aria-current="page"` on active nav items
- [ ] Navigation regions have distinct `aria-label` attributes
- [ ] Command palette is accessible with Cmd/Ctrl+K shortcut
