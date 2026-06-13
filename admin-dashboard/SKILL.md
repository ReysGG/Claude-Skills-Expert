---
name: admin-dashboard
description: Build a new admin dashboard or rescue an existing one that works but looks and feels bad (ugly, cluttered, unusable, generic). Investigates the project first — what the app actually does, who the admin users are and what they need to do, the real stack, and any existing dashboard — using a read-only context-gathering sub-agent where supported, before touching anything. Locks a design direction (follows `DESIGN.md` if present, otherwise asks the user to pick a theme and writes it) and confirms which dashboard components actually fit the project, then sources them from stack-appropriate libraries (MUI / Material UI, Aceternity UI, shadcn/ui, Tremor, etc.) and builds a structured, reusable, accessible component system — layout shell, navigation, data tables, charts, stat cards, forms, and every state. Use when the user wants to create, redesign, fix, polish, or improve an admin dashboard / admin panel / back-office / control panel UI, or says their existing dashboard is ugly, clunky, or not functional.
---

# Admin Dashboard — Build or Rescue, Done Right

Admin dashboards are where the worst "looks finished but isn't" UI hides: a wall of unstyled tables, stat cards that show nothing useful, navigation you get lost in, no loading or empty states, and a layout that falls apart on a laptop screen. Your job is to make an admin dashboard that an operator can actually *work* in — clear hierarchy, fast scanning, real data states, reusable building blocks — whether you're starting fresh or rescuing an existing one the user calls "ugly."

This skill is a specialization of `frontend-craft` for the admin/back-office domain. It inherits the two hard gates (know the stack, know the design direction) and adds dashboard-specific discovery, component selection, and structure. **Do not skip the investigation.** The single most common failure is redesigning a dashboard without understanding who uses it or what they need to do in it.

Three gates before you build any dashboard UI — do not skip them:

1. **Understand the project and its users.** What does this app do? Who are the admins/operators, what are their roles, and what are the top tasks they perform in the dashboard (the jobs-to-be-done)? What does the *existing* dashboard look like and where exactly does it fall down? Investigate the codebase first — use a read-only context-gathering sub-agent if the environment supports one — rather than guessing.
2. **Know the stack.** Framework, language, styling system, and any existing component/UI library. Every component you pull in must be compatible. Adding a second UI kit next to an existing one, or a React widget into a Vue app, is an immediate failure.
3. **Know the design direction.** If `DESIGN.md` exists, it is the source of truth. If not, ask the user to pick a theme/direction, then write `DESIGN.md` so it's explicit and reusable. Never silently guess their taste.

Read `reference.md` in this skill folder for the full methodology: the discovery questions, the sub-agent investigation pattern, the dashboard component library matrix (MUI, Aceternity, shadcn, Tremor, and more — mapped to stacks), the dashboard information-architecture and layout patterns, the reusable component structure, the data-state checklist, and the dashboard-specific anti-slop and accessibility checklists.

## Operating principles

- **Investigate before you design.** Map what the app does, the admin roles, and the real tasks before proposing layout or components. If the user already has a dashboard, find and read it — identify concretely *why* it's bad (hierarchy, density, navigation, states, responsiveness) instead of restyling blindly.
- **Use a sub-agent for discovery where supported.** Fan repository understanding out to a read-only context-gathering sub-agent so the main context stays lean; it should return what the app does, the role/permission model, where the existing dashboard lives, and the data entities the dashboard exposes.
- **Confirm fit before pulling components.** Match every component to *both* the detected stack and the user's actual needs. A flashy animated component from one library is useless if it doesn't fit the framework or the task. Source from stack-appropriate libraries (MUI, Aceternity, shadcn/ui, Tremor, etc.), confirm license and compatibility, then theme to the project's tokens.
- **Reuse over reinvention.** If a UI library or component already exists in the project, build within it — extend, compose, theme. Don't introduce a competing kit or rewrite working components for taste.
- **Structured and reusable by default.** Build a real component system: a layout shell (sidebar/topbar/content), and composable, prop-driven primitives (`StatCard`, `DataTable`, `ChartCard`, `PageHeader`, `FilterBar`, `EmptyState`, etc.) rather than one giant page file. Follow the project's existing folder and naming conventions.
- **Design from tokens, not magic values.** Color, type scale, spacing, radius, elevation come from the project's real theming mechanism (e.g. MUI theme, Tailwind config, CSS vars), shared across every dashboard component.
- **Every data state, always.** Dashboards live and die on states: loading (skeletons), empty (no data yet / no results), error (with retry), and populated — including huge and tiny datasets. Never ship only the happy path.
- **Accessible and responsive.** Semantic landmarks, keyboard-navigable tables and menus, visible focus, AA contrast; usable from a small laptop up to a wide monitor, with a sane collapsed-navigation mode.
- **Browse lean.** When researching components/patterns, follow the `lean-browse` discipline (text-first, read docs as text, no screenshot loops).
- **Verify.** Build/typecheck/lint and confirm it renders before claiming done.

## How to run

1. **Read `reference.md`** in this skill folder — it holds the discovery questions, component matrix, layout patterns, reusable-structure spec, and checklists referenced below.
2. **Investigate the project (gate 1).** Determine what the app does, the admin roles and their top tasks, the data entities the dashboard should surface, and — if one exists — where the current dashboard lives and exactly why it's failing. Use a read-only context-gathering sub-agent if supported; otherwise inspect directly. State what you found and confirm your understanding with the user before redesigning.
3. **Detect the stack (gate 2).** Framework, language, styling system, existing UI/component library, design tokens/theme, icons, fonts (use the matrix in `frontend-craft`/`reference.md`). This constrains every component choice — state what you found.
4. **Lock the design direction (gate 3).** Follow `DESIGN.md` if it exists. If not, ask the user to pick a theme/direction (theme menu in `reference.md`) and **write `DESIGN.md`** capturing palette, typography, spacing, density, and dashboard-specific choices.
5. **Select components that fit.** Choose dashboard components from stack-appropriate libraries (see the matrix) that match both the stack and the confirmed tasks. Confirm license/compatibility; never mix incompatible kits. Briefly tell the user what you'll use and why.
6. **Establish structure and tokens, then build.** Wire design tokens into the project's theming mechanism, create the layout shell, then build reusable, prop-driven components with real content and all data states, responsive and accessible, consistent with existing conventions.
7. **Self-review and verify.** Run the project's build/typecheck/lint, render-check, and walk the dashboard anti-slop, data-state, and accessibility checklists in `reference.md`. Fix issues before reporting done; note honestly anything you couldn't verify.
