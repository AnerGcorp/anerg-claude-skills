# Design Rules Reference

Detailed design token and styling rules for Next.js + Tailwind CSS applications. These rules are derived from real-world projects using Material Design 3-inspired token systems with CSS custom properties.

---

## 1. Border Radius

**Standard rule**: Use `rounded-sm` for all interactive UI elements — buttons, inputs, cards, dropdowns, toasts, modals, drawers.

**Exception**: Pill badges and status indicators use `rounded-full`.

**Never use**: `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `rounded-3xl` on interactive elements. These create visual inconsistency and break the sharp/professional aesthetic.

**How to audit**: Grep for `rounded-md\|rounded-lg\|rounded-xl\|rounded-2xl` across all `.tsx` files. Each hit needs manual review — some may be in container/layout elements that are fine.

**The project's DESIGN.md is the source of truth**. If the project specifies a different standard radius, use that. The key principle is consistency, not a specific value.

---

## 2. Surface Hierarchy

Tailwind CSS apps using CSS variables often define a surface hierarchy for background layering. The typical hierarchy from deepest to most elevated:

```
surface-container-lowest  →  deepest layer (input backgrounds)
surface-container-low     →  cards, panels, drawers
surface-container         →  dropdowns, menus, popovers
surface-container-high    →  hover states
surface-container-highest →  active/pressed states
surface                   →  page background
```

### Rules

- **Dropdowns, popovers, menus**: Always use solid `bg-surface-container` with `border border-outline-variant/10`. Never use `glass-panel`, `backdrop-blur`, or semi-transparent backgrounds. The dropdown must be opaque for readability against any content behind it.

- **Glass/blur effects**: Only acceptable for overlay backdrops (the dark layer behind a modal/drawer). Never for the content panel itself.

- **Cards and content sections**: `bg-surface-container-lowest` or `bg-surface-container-low`.

- **Hover states**: `hover:bg-surface-container-high` or similar one-step elevation.

---

## 3. Color Tokens

**Never use hardcoded colors**. No `bg-gray-800`, `text-gray-300`, `bg-white`, `bg-black`, `text-white`. Always use semantic tokens.

### Text Colors
| Token | Usage |
|-------|-------|
| `text-on-surface` | Primary text |
| `text-on-surface-variant` | Secondary text |
| `text-outline` | Tertiary text, placeholders, labels |
| `text-on-primary` | Text on primary-colored backgrounds |
| `text-on-error` | Text on error-colored backgrounds |

### Background Colors
| Token | Usage |
|-------|-------|
| `bg-surface` | Page background |
| `bg-surface-container-*` | Component backgrounds (see hierarchy above) |
| `bg-primary` | Primary action buttons |
| `bg-primary-container` | Primary badges, chips |
| `bg-error` | Error/destructive buttons |
| `bg-error/10` | Error hover/highlight backgrounds |

### Border Colors
| Token | Usage |
|-------|-------|
| `border-outline-variant/10` | Ghost borders (subtle structural) |
| `border-outline-variant/20` | Input field borders |
| `border-primary` | Active/focused element accent |
| `border-error/30` | Error state borders |

---

## 4. Typography

### Font Families
- **Headlines/titles**: `font-headline` (e.g., Space Grotesk, or the project's display font)
- **Body text**: `font-body` (e.g., Inter, or the project's body font) — typically the default, no explicit class needed
- **Machine data** (paths, IDs, hashes, versions, timestamps): `font-mono` (e.g., JetBrains Mono)

### Size & Weight Patterns
| Element | Classes |
|---------|---------|
| Page title | `text-lg font-bold font-headline` |
| Section header | `text-sm font-semibold` |
| Body text | `text-sm` (default) |
| Table headers | `font-mono text-[10px] uppercase tracking-wider text-outline` |
| Labels | `font-mono text-[10px] uppercase tracking-wider text-outline` |
| Badges / tags | `text-[10px] font-bold uppercase tracking-widest` |
| Machine data | `font-mono text-[11px]` or `font-mono text-xs` |

---

## 5. Spacing & Layout

### Search Bars
- Always `w-full` inside a flex container — never fixed widths like `w-64`, `w-80`, `w-96`
- The parent container controls width via `flex-1` or similar
- Remove any `max-w-*` caps that prevent natural expansion

### Tables
- Row height: `h-9` for compact data tables
- No row dividers (borders between rows) — use hover highlight instead: `hover:bg-surface-container-high`
- Header cells: `font-mono text-[10px] uppercase tracking-wider`
- Body cells: `text-sm font-mono` for data, `text-sm` for text

### Section Padding
- Standard sections: `p-6`
- Compact elements (buttons, small inputs): `px-3 py-2`
- Cards: `p-4` or `p-5`

---

## 6. Scrollbar Styling

Custom scrollbars should use CSS variables so a single rule set covers both light and dark themes. No `.dark` prefix needed.

```css
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: var(--surface-container-lowest);
}
::-webkit-scrollbar-thumb {
  background: var(--outline-variant);
  border-radius: 3px;
}
::-webkit-scrollbar-thumb:hover {
  background: var(--outline);
}
```

This works because `--surface-container-lowest` and `--outline-variant` resolve to different values in light vs dark mode automatically.

---

## 7. Form Element Styling

### Standard Input
```
rounded-sm border border-outline-variant/20 bg-surface-container-lowest px-3 py-2.5 text-sm text-on-surface placeholder:text-outline focus:border-primary focus:outline-none focus:ring-1 focus:ring-primary transition-colors
```

### Standard Button (Primary)
```
px-4 py-2 bg-primary text-on-primary text-xs font-bold rounded-sm hover:bg-primary/90 transition-colors
```

### Standard Button (Secondary/Ghost)
```
px-4 py-2 text-on-surface-variant text-xs font-medium rounded-sm hover:bg-surface-container-high transition-colors
```

### Standard Button (Destructive)
```
px-4 py-2 bg-error text-on-error text-xs font-bold rounded-sm hover:bg-error/90 transition-colors
```

### Native `<select>`
Native `<select>` elements should always be replaced with a custom `CustomSelect` component because `<option>` elements cannot be styled — the browser renders them with OS-default colors regardless of CSS, making them look broken in dark mode.

If a quick fix is needed before building CustomSelect, add `appearance: none` with a custom SVG arrow:
```css
select {
  appearance: none;
  -webkit-appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%236F7974' d='M2.5 4.5L6 8l3.5-3.5'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-size: 12px;
  padding-right: 30px;
}
```

But this only fixes the trigger element — the dropdown itself remains unstyled. A full `CustomSelect` component is the proper solution.

---

## 8. Theme Architecture

### CSS Variables Per-Theme
The design system uses CSS custom properties that resolve differently per theme:

```css
:root {
  --surface: #ffffff;
  --on-surface: #1b1b1f;
  /* ... light mode values ... */
}

.dark {
  --surface: #1b1b1f;
  --on-surface: #e3e2e6;
  /* ... dark mode values ... */
}
```

### Key Principle
When Tailwind utilities reference these CSS variables (`bg-surface`, `text-on-surface`, etc.), they automatically adapt to the current theme. Therefore:

- **DO**: Use `bg-surface-container` — works in both themes
- **DON'T**: Use `bg-surface-container dark:bg-surface-container` — redundant
- **DON'T**: Use `bg-gray-800 dark:bg-gray-900` — hardcoded, not semantic

The `dark:` prefix should only be used when you genuinely need a different structural choice between themes (rare). For example, `dark:border-outline-variant/20` when you want a border visible in dark mode but invisible in light mode.

### Scrollbars, Form Resets, and Global Styles
All global styles that reference CSS variables work in both themes from a single rule set. Don't duplicate rules under `.dark` — just reference the variables and they resolve correctly.
