# anerg-claude-skills

A collection of custom Claude Code skills for systematic development workflows.

## Skills

### ui-design-polish

Audit, fix, and optimize Next.js + Tailwind CSS apps for design consistency and production performance.

**What it does:**
- Scans codebases for UI inconsistencies (wrong border radius, transparent dropdowns, native unstyled elements, hardcoded colors)
- Classifies issues by category and fixes them in dependency order
- Builds custom components when native HTML elements can't be themed (e.g., `CustomSelect` replacing `<select>`)
- Enforces component usage rules (modals only for destructive actions, drawers for forms, inline inputs for single-field additions)
- Optimizes for production: list virtualization, component memoization, code splitting, next.config, bundle analysis, API integration readiness

**Trigger phrases:** `design audit`, `fix the UI`, `polish the design`, `optimize for production`, `make it faster`, `production ready`, `fix dark mode`, `custom dropdown`

**Structure:**
```
ui-design-polish/
├── SKILL.md                        # Main workflow (5 phases)
└── references/
    ├── design-rules.md             # Design tokens, styling rules
    ├── component-patterns.md       # Component implementation patterns
    └── performance-checklist.md    # Production optimization checklist
```

## Installation

Copy any skill folder into `~/.claude/skills/` to make it available in Claude Code:

```bash
cp -r ui-design-polish ~/.claude/skills/
```

## License

MIT
