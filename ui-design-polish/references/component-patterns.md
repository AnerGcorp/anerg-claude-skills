# Component Patterns Reference

Code-level implementation patterns for reusable UI components in Next.js + Tailwind CSS applications. Each pattern includes the props interface, key behaviors, styling approach, and usage context.

---

## 1. CustomSelect

Replaces native `<select>` + `<option>` elements, which cannot be themed in dark mode.

### Props Interface
```tsx
interface SelectOption {
  value: string;
  label: string;
}

interface CustomSelectProps {
  value: string;
  onChange: (value: string) => void;
  options: Array<string | SelectOption>;  // strings auto-normalize to {value: s, label: s}
  placeholder?: string;
  className?: string;
  id?: string;
  required?: boolean;
}
```

### Key Behaviors
- **Toggle**: Click button to open/close dropdown
- **Outside click**: Close on mousedown outside (useRef + document listener, cleaned up in useEffect)
- **Keyboard**: ArrowUp/ArrowDown move highlight, Enter/Space select, Escape closes
- **Scroll**: Highlighted item scrolls into view automatically
- **Wrap around**: Arrow keys wrap from last to first and vice versa

### Styling
- **Trigger button**: `rounded-sm border border-outline-variant/20 bg-surface-container-lowest px-3 py-2 text-sm text-on-surface` + `expand_more`/`expand_less` icon
- **Dropdown**: `absolute left-0 top-full z-50 mt-1 w-full max-h-60 overflow-y-auto rounded-sm border border-outline-variant/10 bg-surface-container shadow-lg`
- **Option (normal)**: `px-3 py-2 text-sm text-on-surface cursor-pointer`
- **Option (selected)**: `bg-primary/10 text-primary font-medium`
- **Option (highlighted)**: `bg-surface-container-high`

### ARIA
- Button: `aria-haspopup="listbox"`, `aria-expanded={open}`
- Dropdown: `role="listbox"`
- Options: `role="option"`, `aria-selected={isSelected}`

### Implementation Pattern
```tsx
// Normalize string options to {value, label} objects
function normalizeOptions(options: Array<string | SelectOption>): SelectOption[] {
  return options.map((opt) =>
    typeof opt === "string" ? { value: opt, label: opt } : opt
  );
}
```

### Replacing Native Selects
When replacing `<select>` with `CustomSelect`:
- Remove `onChange={(e) => handler(e.target.value)}` → use `onChange={handler}` directly
- Remove `<option>` children → pass as `options` prop
- For `<option value="">Select...</option>` placeholder → include in options array or use `placeholder` prop

---

## 2. InlineFormPanel (Right-Side Drawer)

Used for multi-field add/edit forms. Replaces centered modals for non-destructive actions.

### Props Interface
```tsx
interface InlineFormPanelProps {
  open: boolean;
  onClose: () => void;
  onSubmit: (values: Record<string, string>) => void;
  title: string;
  description?: string;
  fields: FormField[];
  submitText?: string;  // default: "Create"
  loading?: boolean;
}

interface FormField {
  name: string;
  label: string;
  type: "text" | "email" | "url" | "select" | "textarea";
  placeholder?: string;
  required?: boolean;
  options?: { value: string; label: string }[];
  defaultValue?: string;
}
```

### Key Behaviors
- **Slide animation**: Panel starts at `translate-x-full`, transitions to `translate-x-0` when open
- **Backdrop**: `fixed inset-0 bg-surface/40 backdrop-blur-sm`, click to close
- **Body scroll lock**: Set `document.body.style.overflow = 'hidden'` when open, restore on close/unmount
- **Escape key**: Close on Escape keydown (document listener)
- **Form validation**: Uses HTML `required` attribute on fields
- **Select fields**: Renders `CustomSelect` (not native `<select>`)

### Styling
- **Overlay**: `fixed inset-0 z-50 transition-opacity duration-300`
- **Panel**: `absolute right-0 top-0 h-full w-full max-w-md bg-surface-container-low border-l border-outline-variant/10 shadow-2xl flex flex-col transition-transform duration-300 ease-in-out`
- **Header**: Sticky top with title, description, close button
- **Form area**: Scrollable `flex-1 overflow-y-auto p-6 space-y-5`
- **Footer**: Sticky bottom with Cancel + Submit buttons

### Usage Pattern
```tsx
<InlineFormPanel
  open={showAddProject}
  onClose={() => setShowAddProject(false)}
  onSubmit={(values) => { /* handle form data */ }}
  title="Add Project"
  description="Register a new project for monitoring"
  fields={[
    { name: "name", label: "Project Name", type: "text", required: true },
    { name: "ecosystem", label: "Ecosystem", type: "select", options: [...] },
  ]}
  submitText="Create Project"
/>
```

---

## 3. ConfirmDialog (Centered Modal)

**ONLY** for destructive/irreversible actions: delete, revoke, disconnect, remove.

### Props Interface
```tsx
interface ConfirmDialogProps {
  open: boolean;
  onClose: () => void;
  onConfirm: () => void;
  title: string;
  description: string;
  confirmText?: string;  // default: "Confirm"
  destructive?: boolean; // default: true
}
```

### Key Behaviors
- **Centered**: `fixed inset-0 flex items-center justify-center`
- **Backdrop click**: Close on overlay click
- **Escape key**: Close on Escape
- **Body scroll lock**: Same pattern as InlineFormPanel
- **Focus trap**: Ideally trap focus within the dialog

### Styling
- **Overlay**: `fixed inset-0 z-50 bg-surface/60 backdrop-blur-sm`
- **Dialog**: `relative z-10 mx-4 w-full max-w-sm bg-surface-container-low rounded-sm p-6 shadow-lg`
- **Cancel button**: Secondary/ghost styling
- **Confirm button**: `bg-error text-on-error` when destructive

### When NOT to Use
- Adding items (use InlineFormPanel drawer)
- Editing items (use InlineFormPanel drawer)
- Single-field additions (use inline input)
- Displaying info (use drawer or inline)

---

## 4. Inline Input Pattern

For single-field additions where a full drawer would be overkill (add email, add tag, add URL).

### State Management
```tsx
const [showInput, setShowInput] = useState(false);
const [inputValue, setInputValue] = useState("");
const [savedItems, setSavedItems] = useState<string[]>([]);
```

### Layout Pattern
The input appears **between** existing content and the "Add" button:

```
┌─ Primary item (always visible) ─────────────────┐
│ 📧 admin@example.com           PRIMARY ADDRESS   │
└──────────────────────────────────────────────────┘

┌─ Saved items (rendered from savedItems array) ───┐
│ 📧 recovery@example.com    RECOVERY  [Remove]    │
└──────────────────────────────────────────────────┘

┌─ Inline input (when showInput is true) ──────────┐
│ 📧 [input field............] [Save] [Cancel]      │
└──────────────────────────────────────────────────┘

┌─ Add button (when showInput is false) ───────────┐
│        + Add recovery email address               │
└──────────────────────────────────────────────────┘
```

### Styling
- **Saved item row**: `flex items-center justify-between p-4 bg-surface-container-low rounded border-l-2 border-outline-variant`
- **Input row**: Same styling as saved item row, with input + Save + Cancel buttons
- **Add button**: `w-full py-3 border-2 border-dashed border-outline-variant/20 rounded-sm text-outline-variant hover:border-primary/50 hover:text-primary`

### Key Behaviors
- Escape key on input: hide input, clear value
- Save: validate, check duplicates, push to array, show toast, hide input
- Remove: filter from array, show info toast
- Cancel: hide input, clear value

---

## 5. Toast System

Non-blocking notifications for user action feedback.

### Architecture
```
ToastProvider (wraps app in layout.tsx)
  └── ToastContext (provides addToast function)
       └── useToast() hook (consumed by any component)
            └── Toast component (renders notification stack)
```

### API
```tsx
const { addToast } = useToast();

addToast("success", "Project created successfully");
addToast("error", "Failed to delete token");
addToast("warning", "API rate limit approaching");
addToast("info", "Recovery email removed");
```

### Types & Colors
| Type | Icon | Background | Text |
|------|------|------------|------|
| success | `check_circle` | `bg-primary/10` | `text-primary` |
| error | `error` | `bg-error/10` | `text-error` |
| warning | `warning` | `bg-warning/10` | `text-warning` |
| info | `info` | `bg-outline/10` | `text-outline` |

### Styling
- Container: `fixed bottom-4 right-4 z-50 flex flex-col-reverse gap-2`
- Toast item: `rounded-sm p-3 shadow-lg animate-in slide-in-from-right` + type-specific classes
- Dismiss button: `rounded-sm hover:bg-surface-container-high`
- Auto-dismiss: 5 seconds default

### Key Rule
**Every user action needs toast feedback.** Create, update, delete, error — all should produce a toast. Silent actions confuse users.

---

## 6. SearchCommand

Global search bar with grouped results dropdown.

### Layout Rule
The search input must be `w-full` inside a flex parent. Never use fixed widths (`w-64`, `w-80`). The parent container controls width via `flex-1` or similar.

### Structure
```tsx
<div className="relative w-full">         {/* Root: must have w-full */}
  <div className="relative">
    <span className="absolute left-3 top-1/2 -translate-y-1/2">🔍</span>
    <input className="w-full rounded-sm bg-surface-container-lowest ..." />
  </div>

  {results && (
    <div className="absolute top-full left-0 mt-2 w-full max-h-[400px] overflow-y-auto bg-surface-container border border-outline-variant/10 rounded-sm shadow-lg z-50 p-2">
      {/* Grouped results */}
    </div>
  )}
</div>
```

### Key Behaviors
- **Debounced search**: 200ms minimum delay before filtering
- **Outside click**: Close results dropdown
- **Escape**: Close dropdown and blur input
- **Keyboard nav**: ArrowUp/Down through results, Enter to select

### Results Display
Group results by entity type. Each group has a header and items:
- **Category header**: `px-3 py-1.5 text-[10px] font-mono uppercase tracking-wider text-outline`
- **Result item**: `flex items-center gap-3 px-3 py-2 rounded-sm hover:bg-surface-container-high`
- Each item shows a category-specific icon (e.g., `dns` for machines, `folder` for projects, `warning` for alerts)
- Text truncated with `truncate` class when space is limited

### Dropdown Styling
- **Always** solid `bg-surface-container` — never `glass-panel`
- **Always** `rounded-sm` — never `rounded-xl`
- **Always** `w-full` matching the input width
