# Performance Checklist Reference

Production performance optimization techniques and best practices for Next.js + Tailwind CSS applications. Use this checklist during Phase 5 of the UI Design Polish workflow, after design consistency issues are resolved.

---

## 1. List Virtualization

### When to Virtualize
Any scrollable list, table, or timeline that could exceed ~100 items in production. Common candidates:
- History/activity timelines
- Alert/notification lists
- Data tables (machines, projects, users)
- Search result dropdowns with large datasets
- Log viewers

### Libraries
- **`react-window`** (6KB gzipped) — Lightweight, battle-tested. Best for fixed-size or variable-size lists.
- **`@tanstack/react-virtual`** (3KB) — Framework-agnostic, supports horizontal/grid layouts.

### Implementation Pattern
```tsx
import { FixedSizeList as List } from "react-window";

// Before (renders all 5000 items):
{items.map(item => <AlertCard key={item.id} alert={item} />)}

// After (renders only visible ~15 items):
<List
  height={600}
  itemCount={items.length}
  itemSize={72}
  width="100%"
>
  {({ index, style }) => (
    <div style={style}>
      <AlertCard alert={items[index]} />
    </div>
  )}
</List>
```

### Gotchas
- Virtualized lists need explicit height — use `height: 100%` with a parent that has defined height, or calculate from viewport (`window.innerHeight - headerHeight`)
- Keep the same component styling — only the rendering strategy changes
- For variable-height items, use `VariableSizeList` with a `getItemSize` function
- Sticky headers (like date groups in timelines) need special handling — use `react-window`'s `overscanCount` or implement custom sticky logic

---

## 2. Component Memoization

### `React.memo()`
Wrap components that re-render frequently due to parent re-renders but receive the same props:

```tsx
// Table row that gets the same data but parent re-renders on sort
const TableRow = React.memo(function TableRow({ item, onClick }: Props) {
  return <tr>...</tr>;
});
```

**Best candidates**: Table rows, list items, card components, CustomSelect, FilterBar chips.

**When NOT to memoize**: Components that genuinely need to re-render every time (rare), trivial components where memo overhead exceeds re-render cost, components that always receive new props.

### `useCallback()`
Every function passed as a prop to a `React.memo()` child must be wrapped:

```tsx
// Parent component
const handleClick = useCallback((id: string) => {
  setSelected(id);
}, []);  // stable reference

// If you skip useCallback, the child re-renders because handleClick
// is a new function reference every render, defeating React.memo()
```

### `useMemo()`
For expensive derived computations:

```tsx
// Filtering, sorting, and grouping 10,000 history entries
const groupedEntries = useMemo(() => {
  return entries
    .filter(e => typeFilter === "All" || e.type === typeFilter)
    .sort((a, b) => new Date(b.date).getTime() - new Date(a.date).getTime())
    .reduce((groups, entry) => {
      const dateKey = entry.date.split("T")[0];
      (groups[dateKey] ??= []).push(entry);
      return groups;
    }, {} as Record<string, Entry[]>);
}, [entries, typeFilter]);  // only recompute when inputs change
```

---

## 3. Code Splitting with `next/dynamic`

### When to Split
Components not visible on initial page load:
- Modals and dialogs (only appear on user action)
- Drawers and side panels
- Settings pages (users visit infrequently)
- Detail/edit views
- Chart/visualization components

### Pattern
```tsx
import dynamic from "next/dynamic";

// Named export pattern (most components use named exports)
const InlineFormPanel = dynamic(
  () => import("@/components/ui/inline-form-panel")
    .then(m => ({ default: m.InlineFormPanel })),
  { ssr: false }
);

const ConfirmDialog = dynamic(
  () => import("@/components/ui/confirm-dialog")
    .then(m => ({ default: m.ConfirmDialog })),
  { ssr: false }
);
```

### Impact
- 30-50% reduction in initial JS bundle for pages with heavy overlays
- Faster First Contentful Paint (FCP) and Time to Interactive (TTI)
- Components load on-demand when triggered

### Gotcha
- Named exports need `.then(m => ({ default: m.ComponentName }))` — `next/dynamic` expects a default export
- Add `{ ssr: false }` for components that use browser APIs (window, document)
- Don't code-split tiny components — the network request overhead outweighs the savings

---

## 4. next.config.ts Production Configuration

A minimal production-ready configuration:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Compression
  compress: true,

  // Security & overhead
  poweredByHeader: false,

  // Don't ship source maps
  productionBrowserSourceMaps: false,

  // Image optimization
  images: {
    formats: ["image/webp", "image/avif"],
  },

  // Cache headers for static assets
  async headers() {
    return [
      {
        source: "/_next/static/:path*",
        headers: [
          {
            key: "Cache-Control",
            value: "public, max-age=31536000, immutable",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

### What Each Option Does
| Option | Effect |
|--------|--------|
| `compress: true` | Gzip compression for responses |
| `poweredByHeader: false` | Remove `X-Powered-By: Next.js` header (security + smaller response) |
| `productionBrowserSourceMaps: false` | Don't expose source code in production |
| `images.formats` | Serve modern image formats (50-80% smaller than JPEG/PNG) |
| Cache headers | Browser caches static assets for 1 year (content-hashed filenames ensure cache busting) |

---

## 5. Bundle Analysis

### Setup
```bash
npm install --save-dev @next/bundle-analyzer
```

Add to `next.config.ts`:
```typescript
import withBundleAnalyzer from "@next/bundle-analyzer";

const config = withBundleAnalyzer({
  enabled: process.env.ANALYZE === "true",
})(nextConfig);

export default config;
```

### Usage
```bash
ANALYZE=true npm run build
```

### Common Issues to Look For
- **Full library imports**: `import _ from 'lodash'` (imports entire 72KB library). Fix: `import debounce from 'lodash/debounce'`
- **Unused dependencies**: Packages in `package.json` that aren't actually imported
- **Icon libraries**: `import * from 'lucide-react'` may import all icons. Use named imports.
- **Duplicate polyfills**: Multiple packages bundling the same polyfill

---

## 6. Debouncing & Throttling

### Search Inputs
200ms debounce minimum. Pattern:
```tsx
const [query, setQuery] = useState("");
const [debouncedQuery, setDebouncedQuery] = useState("");

useEffect(() => {
  const timer = setTimeout(() => setDebouncedQuery(query), 200);
  return () => clearTimeout(timer);
}, [query]);

// Use debouncedQuery for filtering/fetching
```

### Scroll Handlers
Prefer `IntersectionObserver` over scroll listeners when possible:
```tsx
// Instead of window.addEventListener("scroll", handler)
const observer = new IntersectionObserver(([entry]) => {
  if (entry.isIntersecting) loadMore();
}, { threshold: 0.1 });
observer.observe(sentinelRef.current);
```

### Window Event Listeners
Always use `{ passive: true }` for scroll/touch listeners to avoid blocking the main thread:
```tsx
window.addEventListener("scroll", handler, { passive: true });
```

---

## 7. Font Loading Best Practices

### next/font (Recommended)
```tsx
import { Space_Grotesk, Inter, JetBrains_Mono } from "next/font/google";

const headline = Space_Grotesk({
  subsets: ["latin"],
  display: "swap",         // Prevents invisible text during load
  variable: "--font-headline",
});
```

### Rules
- Always use `display: "swap"` — prevents Flash of Invisible Text (FOIT)
- Always use `subsets: ["latin"]` — reduces font file size by ~70%
- `next/font` auto-preloads fonts — no manual `<link rel="preload">` needed
- Limit to 2-3 font families maximum (headline, body, mono)
- Set fonts as CSS custom properties via `variable` prop for use in Tailwind

---

## 8. Image Optimization

### next/image
```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="Dashboard hero"
  width={1200}
  height={630}
  priority          // For above-the-fold images
  placeholder="blur" // Show blur while loading
/>
```

### Rules
- Always set explicit `width` and `height` to prevent Cumulative Layout Shift (CLS)
- Use `priority` for the largest image above the fold
- Use `placeholder="blur"` with `blurDataURL` for better perceived performance
- SVG icons: Import as React components or inline — never as `<img>` tags
- For dynamic images, use `fill` prop with a sized parent container

---

## 9. API Integration Readiness

When the prototype connects to real APIs, these patterns prevent the UI from feeling sluggish:

### Loading Skeletons (Not Spinners)
Skeletons maintain layout structure while data loads, preventing CLS:
```tsx
function TableSkeleton({ rows = 5 }: { rows?: number }) {
  return Array.from({ length: rows }, (_, i) => (
    <tr key={i} className="animate-pulse">
      <td className="py-2"><div className="h-4 bg-surface-container-high rounded-sm w-32" /></td>
      <td className="py-2"><div className="h-4 bg-surface-container-high rounded-sm w-24" /></td>
    </tr>
  ));
}
```

### Error Boundaries
Wrap data-dependent sections so errors don't blank the entire page:
```tsx
<ErrorBoundary fallback={<ErrorCard message="Failed to load alerts" />}>
  <AlertsList />
</ErrorBoundary>
```

### Optimistic Updates
Update UI immediately on mutation, revert on error:
```tsx
const handleDelete = async (id: string) => {
  const previous = items;
  setItems(items.filter(i => i.id !== id));  // Optimistic removal
  try {
    await deleteItem(id);
    addToast("success", "Item deleted");
  } catch {
    setItems(previous);  // Revert on error
    addToast("error", "Failed to delete item");
  }
};
```

### Request Deduplication
If multiple components fetch the same data, deduplicate:
- **SWR**: `useSWR("/api/alerts", fetcher)` — automatically deduplicates concurrent requests to the same key
- **React Query**: `useQuery({ queryKey: ["alerts"], queryFn: fetchAlerts })` — same behavior
- **Next.js fetch**: Server-side `fetch()` is automatically deduplicated per request in App Router

### Stale-While-Revalidate
Show cached data immediately, fetch fresh data in background:
```tsx
// SWR does this by default
const { data, isLoading } = useSWR("/api/alerts", fetcher, {
  revalidateOnFocus: true,
  dedupingInterval: 5000,
});
```

---

## 10. Core Web Vitals Targets

| Metric | Target | What It Measures |
|--------|--------|-----------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | How fast the main content loads |
| **INP** (Interaction to Next Paint) | < 200ms | How fast the UI responds to interactions |
| **CLS** (Cumulative Layout Shift) | < 0.1 | How much the layout jumps during load |

### How to Hit Targets
- **LCP**: Preload critical fonts, optimize images, minimize blocking JS, use `priority` on hero images
- **INP**: Keep main thread free (virtualize lists, debounce inputs, avoid synchronous heavy computation)
- **CLS**: Set explicit image dimensions, use font `display: "swap"`, avoid injecting content above existing content

---

## 11. Performance Anti-Patterns to Grep For

Quick audit — grep for these patterns and fix any hits:

| Pattern | Grep Command | Problem |
|---------|-------------|---------|
| Inline objects in JSX render | `style={{` in `.map()` loops | New object reference each render, breaks memoization |
| Missing list keys | `.map(` without `key=` | React can't diff efficiently, re-renders entire list |
| useEffect without deps | `useEffect(() =>` followed by no `[]` | Runs every render — potential infinite loops or wasted work |
| Full library imports | `import _ from 'lodash'` or `import * as icons` | Imports entire library instead of tree-shakeable named import |
| Heavy computation in render | `.filter().sort().map()` chains not in `useMemo` | Blocks main thread on every render |
| Unthrottled scroll listeners | `addEventListener("scroll"` without `passive: true` | Blocks browser scrolling |
| Console.log in production | `console.log(` in component files | Minor perf hit + information leakage |
| Synchronous localStorage in render | `localStorage.getItem` in component body | Synchronous I/O blocks render |
