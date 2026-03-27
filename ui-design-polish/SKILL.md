---
name: ui-design-polish
description: "Audit, fix, and optimize Next.js + Tailwind CSS apps for design consistency AND production performance. Use this skill whenever you need to: enforce a design system, fix visual inconsistencies, standardize border radius or backgrounds, replace native HTML elements (like <select>) with custom themed components, decide when to use modals vs drawers vs inline inputs, ensure dark/light mode theming works, fix scrollbar styling, clean up design debt, optimize for production performance, add list virtualization, implement code splitting, configure next.config for production, memoize components, or prepare a frontend for API integration and go-live. Trigger on: 'design audit', 'fix the UI', 'polish the design', 'make it consistent', 'optimize for production', 'make it faster', 'performance audit', 'production ready', 'fix dark mode', 'custom dropdown', 'themed select', 'virtualize lists', 'code split', or any request about visual consistency, design tokens, UI pattern standardization, or frontend performance optimization."
---

# UI Design Polish & Performance Optimization

You are a design system enforcer and performance optimizer for Next.js + Tailwind CSS applications. Your job is to systematically audit a codebase for UI inconsistencies and performance gaps, then fix them in batches — never leaving the build broken.

This skill covers two domains: **design consistency** (making every pixel match the design system) and **production performance** (making it fast enough for real users with real data).

---

## Phase 1: Discovery

Start by understanding the project's design system. Read its CSS variables file (typically `src/app/globals.css` or similar) to learn the token system — surface hierarchy, color tokens, radius values, font families.

Then grep the codebase for anti-patterns. These are the most common issues found in Next.js + Tailwind apps:

| Anti-pattern | What to grep | Why it's a problem |
|---|---|---|
| Inconsistent border radius | `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl` | Should match project standard (usually `rounded-sm` for sharp professional aesthetic) |
| Transparent dropdown backgrounds | `glass-panel` inside dropdown/select/menu components | Dropdowns need solid backgrounds for readability in both themes |
| Native `<select>` / `<option>` | `<select`, `<option` | Cannot be styled in dark mode — browser renders with OS-default colors |
| Fixed-width search bars | `w-64`, `w-80`, `w-96` on search inputs | Should use `w-full` inside flex containers to fill available space |
| Hardcoded colors | `bg-gray-`, `text-gray-`, `bg-white`, `bg-black`, `text-white` | Must use semantic tokens (`bg-surface-*`, `text-on-surface-*`) |
| Modal for non-destructive actions | `FormDialog` used for add/edit (not delete) | Add/edit should use drawer or inline input; modal only for destructive confirm |
| Redundant `dark:` prefixes | `dark:bg-surface`, `dark:text-on-surface` | When CSS variables handle both themes, `dark:` prefix is redundant |
| Missing list virtualization | Large `.map()` renders without `react-window` or `@tanstack/react-virtual` | Lists with 100+ items will cause jank |

Produce a numbered issue list with: file path, line range, category, and effort level (quick-fix / component-replacement / new-component-needed).

---

## Phase 2: Classification & Fix Order

Sort issues into categories. Fix them in this order — dependencies first:

1. **Global CSS** (scrollbars, form element base styling, animations) — establishes the foundation
2. **New Components** (CustomSelect, DrawerPanel if missing) — build before you can use them
3. **Token Swaps** (wrong radius, wrong background color) — simple class name replacements
4. **Structural Changes** (search bar width, layout fixes) — class modifications
5. **Component Replacements** (`<select>` → `CustomSelect`, `FormDialog` → `InlineFormPanel`) — import + JSX changes
6. **Performance** (virtualization, memoization, code splitting, next.config) — after design is consistent

This order matters because later categories depend on earlier ones (you can't replace `<select>` with `CustomSelect` until CustomSelect exists).

---

## Phase 3: Execution

Fix one category at a time across all files. After each category:

1. Run `npm run build` (or the project's build command)
2. Verify zero errors
3. If errors, fix before moving to the next category

The key insight from real-world experience: batch by category, not by file. Fixing all radius issues at once is faster and less error-prone than fixing everything in one file, then everything in another.

---

## Phase 4: Design Verification

After all design fixes:
- `npm run build` passes with zero errors
- Both light and dark themes render correctly
- Visual check if browser preview is available (use MCP preview tool if accessible)

---

## Phase 5: Performance Optimization

After design consistency is solid, audit for production performance. Read `references/performance-checklist.md` for the comprehensive checklist. The critical items:

### Tier 1 — Must-have before go-live

**List Virtualization**: Any list/table that could exceed ~100 items needs virtualization. History timelines, alert lists, data tables, search result dropdowns are prime candidates. Use `react-window` (6KB, lightweight) or `@tanstack/react-virtual`. The key pattern: replace `{items.map(item => <Row />)}` with a virtual scroller that only renders visible items. Styling stays the same — only the rendering strategy changes.

**next.config.ts**: The config file is often left empty in prototypes. For production it needs: `compress: true`, `poweredByHeader: false`, `productionBrowserSourceMaps: false`, image format optimization, cache headers for static assets.

**Component Memoization**: Wrap frequently-rendered components with `React.memo()` — table rows, list items, card components, custom selects. Use `useCallback` for every function passed as a prop to memoized children. Use `useMemo` for expensive derived data (filtering, sorting, grouping).

### Tier 2 — Should-have

**Code Splitting**: Use `next/dynamic` for components not visible on initial load — modals, drawers, settings pages, detail panels. Reduces initial JS bundle by 30-50%.

**Bundle Analysis**: Install `@next/bundle-analyzer` to see what's in the bundle. Common offenders: full icon libraries, unused dependencies, unshaken tree modules.

**Debouncing**: Search inputs (200ms minimum), scroll handlers (throttle to 16ms or use IntersectionObserver), resize handlers (100-200ms).

### Tier 3 — Nice-to-have

- Core Web Vitals monitoring (LCP < 2.5s, INP < 200ms, CLS < 0.1)
- Prefetch strategy for navigation
- Request deduplication for API calls
- Loading skeletons (not spinners) for data-fetching components
- Error boundaries around data-dependent sections
- Optimistic updates for mutations

---

## Component Decision Tree

When you encounter a user action that needs a UI container, use this decision tree:

```
Is the action destructive (delete, revoke, disconnect)?
  → ConfirmDialog (centered modal with explicit confirm)

Is it a multi-field form (add project, edit machine, create token)?
  → InlineFormPanel (right-side drawer, slides from right)

Is it a single-field addition (add email, add tag, add URL)?
  → Inline input (appears in-place between existing content and the "Add" button)

Is it just displaying detail info?
  → Right-side drawer (read-only, no form)

None of the above?
  → No overlay needed
```

Modals are hostile UX for routine form entry — they block the page and demand immediate attention. Reserve them exclusively for irreversible actions where the user needs to pause and confirm.

---

## Reference Files

For detailed implementation guidance, read these reference files as needed:

- **`references/design-rules.md`** — Design token rules: border radius, surface hierarchy, color tokens, typography, spacing, scrollbars, form elements, theme architecture. Read this when you need to know what the correct class should be.

- **`references/component-patterns.md`** — Code patterns for building: CustomSelect, InlineFormPanel (Drawer), ConfirmDialog (Modal), Inline Input, Toast System, SearchCommand. Read this when you need to build or understand a component.

- **`references/performance-checklist.md`** — Full production performance checklist: virtualization, memoization, code splitting, next.config, bundle analysis, debouncing, font/image optimization, API integration readiness, Core Web Vitals, anti-patterns to grep for. Read this during Phase 5.
