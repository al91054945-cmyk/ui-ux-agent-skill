# UI Design Guidelines (Agent Skill)

A structured, ready-to-use `SKILL.md` for designing, reviewing, and auditing user interfaces with AI agents (Cursor, Claude Code, Codex, and other `SKILL.md`-compatible tools).

Contains **134 actionable rules** across **15 domains** and a **15-point Quick Audit Checklist**—focused on concrete decisions (what to do, what to avoid, and why) rather than generic theory.

## What's Inside

1. **Principles and Methodology** — task-first thinking, scenario vs. spatial design, last-mile UX, modes, stability, AI interfaces
2. **Navigation and Information Architecture** — menu states, structure, links, breadcrumbs, tabs, back behavior
3. **Layout, Grid, and Visual Hierarchy** — proximity, alignment, spacing, focal points, density
4. **Controls** — buttons, checkboxes, radio buttons, dropdowns, toggles, drag-and-drop, hover, keyboard shortcuts
5. **Forms, Input, and Validation** — field reduction, inline validation, masks, dates, addresses, defaults
6. **States, Feedback, and Errors** — immediate feedback, progress indicators, empty states, autosave, undo, error recovery
7. **Search, Filters, Tables, Lists, and Data** — comparison tables, numeric alignment, sorting, filtering, charts
8. **UI Copy and Typography** — concise microcopy, action verbs, labels, terminology, readable formatting
9. **Icons, Graphics, Color, and Aesthetics** — icon clarity, labels + icons, visual systems, contrast
10. **Modals, Popups, and Notifications** — when to avoid modality, dialogs, tooltips, toasts
11. **Mobile, Responsive, and Tactile Interfaces** — touch targets, thumb zones, gestures as accelerators
12. **Workflows** — sign-in, onboarding, checkout, communication, settings
13. **Physical and Screenless Interfaces** — natural mapping, hardware/voice feedback
14. **Tools, Process, and Presentation** — presenting linear flows, real data over lorem ipsum
15. **Accessibility** — contrast, keyboard support, target sizes, clear labels

## How to Use

Drop `SKILL.md` into your project or global skills directory (for example, `.cursor/skills/ui-design-guidelines/SKILL.md` or `~/.cursor/skills/ui-design-guidelines/SKILL.md`).

Once installed, invoke it when:
- designing a new screen, flow, or component;
- reviewing a mockup, prototype, or PR for UX issues;
- auditing forms, tables, navigation, or error states;
- writing or tightening interface copy.

### Review Output Format

The skill guides the agent to report findings concisely:
`what is wrong → which rule it breaks → how to fix it`
