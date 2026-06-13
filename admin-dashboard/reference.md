# Admin Dashboard — Full Methodology & Reference

The full playbook behind `SKILL.md`. This is a domain specialization of `frontend-craft` for admin panels, back-office tools, and control panels. The one rule everything serves: **a dashboard should help a specific operator do specific jobs quickly — clear hierarchy, real data states, reusable parts — not look like a stock template with charts dropped in.**

Order matters. Investigate the project and its users (§1–2) and lock the design direction (§3) *before* choosing components or writing UI. Then select components (§4), establish structure and tokens (§5–6), build against the checklists (§7–9), and self-review (§10).

## 1. Investigate before you design

You cannot design an admin dashboard you don't understand. Most "ugly dashboard" rescues fail because the redesign restyles pixels without learning who uses the screen or what they need to accomplish. Resolve these first and state what you found:

- **What does the app do?** The domain, the core entities (orders, users, posts, devices, transactions…), and how they relate.
- **Who are the admins?** The role/permission model — super-admin, manager, support, read-only viewer, etc. Different roles need different dashboards; find the actual roles in code (route guards, role enums, middleware, a roles table/seed).
- **What are their top tasks (jobs-to-be-done)?** What does an operator open this dashboard to *do* — monitor KPIs, triage a queue, find and edit a record, approve/reject, export a report? The layout should make the top 3–5 tasks fast.
- **What data must the dashboard surface?** The entities, their key fields, volumes (tens vs millions of rows → table strategy differs), and any real-time needs.
- **Is there an existing dashboard?** If yes, find it, read it, and run it if possible. Diagnose *concretely* why it's bad (see §1.1) instead of "it looks ugly." If no, it's greenfield.

### 1.1 Diagnosing an existing "ugly/unusable" dashboard

When rescuing, name the actual failure modes — they drive the fix:

| Symptom | Likely root cause | Fix direction |
| --- | --- | --- |
| "Looks cluttered / overwhelming" | No visual hierarchy; everything same weight; no spacing rhythm | Hierarchy via size/weight/color/space; group with cards/sections; spacing scale |
| "Can't find anything" | Flat or sprawling navigation; no active state; no grouping | Grouped sidebar nav, clear active state, breadcrumbs, search |
| "Feels broken / slow / janky" | No loading states; layout shift; data renders then jumps | Skeletons, reserved space, optimistic + confirmed states |
| "Tables are unreadable" | Too many columns, no alignment, no sticky header, no pagination | Column priority, numeric right-align, sticky header, pagination/virtualization |
| "Looks generic / default" | Unthemed library default look | Apply project tokens; tune color/radius/spacing/type to the theme |
| "Breaks on my laptop" | Fixed widths, desktop-only assumptions | Responsive grid, collapsible nav, horizontal-scroll-safe tables |
| "Numbers mean nothing" | Stat cards with raw values, no context | Add trend/delta, comparison period, units, sparkline |

### 1.2 Use a context-gathering sub-agent (where supported)

Repository understanding is fan-out work that bloats the main context. Where the environment supports sub-agents, delegate discovery to a **read-only** context-gathering sub-agent and have it return only a distilled brief:

- What the app does and its core domain entities.
- The auth/role model and which roles use the admin area.
- Where the existing dashboard/admin code lives (paths), and its current structure.
- The data layer the dashboard will read from (API endpoints, hooks, queries, types).
- The detected stack signals (so §2 is quick to confirm).

Use it **once** at the start; then work from the brief instead of re-reading everything. If sub-agents aren't available, inspect directly but stay focused on the above. Confirm your understanding with the user before redesigning — a wrong mental model wastes the whole effort.

## 2. Detect the stack

Same hard requirement as `frontend-craft`: never propose a component before you know what the project is built with. Determine and state: **framework** (React/Next, Vue/Nuxt, Svelte, Angular, Astro, plain), **language** (TS/JS), **styling system** (Tailwind, CSS-in-JS, CSS modules, Sass, MUI's styling, etc.), **existing UI/component library**, **design tokens/theme**, **icons**, **fonts**, and **conventions** (folder structure, how existing components are written). See the detection matrix in `frontend-craft/reference.md` §1.

Hard rules: use only components compatible with the framework and styling system; if a UI library already exists, build within it; match existing conventions; for greenfield, pick a stack-appropriate option and say why.

## 3. Lock the design direction

Follow `frontend-craft/reference.md` §2–3. In short: if `DESIGN.md` exists, follow it; if not, offer the theme menu (Minimal/Clean, Professional/Corporate, Friendly/Playful, Editorial, Bold, Dark-first, Custom), ask the short questions (light/dark, brand colors, density, personality, reference products, audience), and **write `DESIGN.md`** to persist the decision.

Dashboard-specific additions to capture in `DESIGN.md`:

- **Density:** dashboards usually lean *compact/data-dense* over airy — confirm with the user.
- **Primary mode:** many ops tools are used all day; dark-first or both is common — ask.
- **Data-viz palette:** a categorical/sequential chart palette that's distinct from the UI palette and still passes contrast and color-blind-safe checks.
- **Semantic status colors:** success/warning/danger/info/neutral for badges, statuses, and alerts — used consistently across tables, cards, and charts.

## 4. Select dashboard components that fit

Pick components that match **both the detected stack and the confirmed tasks**, then theme them to the project's tokens. Confirm license and maintenance before adopting; **never mix incompatible kits** or add a second UI library when one already exists. Prefer the project's existing library first.

### 4.1 Component-source matrix (by stack)

| Stack | Good sources for dashboard components |
| --- | --- |
| **React / Next (Tailwind)** | **shadcn/ui** (tables, cards, dialogs, forms — copy-in, fully themeable), **Tremor** (charts, KPI cards, dashboard blocks), **Aceternity UI** (polished animated/marketing-grade pieces — use sparingly for hero/landing-style admin, not dense data screens), **TanStack Table** (headless table logic), **Recharts / visx / Nivo** (charts), **Radix/Headless UI** (accessible primitives), Tailwind UI patterns (layout ideas) |
| **React (already using MUI / Material UI)** | **MUI** components + **MUI X** (DataGrid, Charts, Date pickers) — use MUI's theme system; don't bolt Tailwind/shadcn on top |
| **React (Chakra / Mantine / Ant)** | Use that kit's own dashboard components and theme API (Mantine and Ant both have strong tables/charts); don't introduce a second kit |
| **Vue / Nuxt** | **PrimeVue**, **Vuetify**, **Naive UI**, **Element Plus** (all have data tables + layout); Reka UI/Radix Vue for headless; ECharts/Chart.js for viz |
| **Svelte / SvelteKit** | **Skeleton**, Bits UI/Melt UI for headless; Layerchart/Chart.js for viz |
| **Angular** | **Angular Material** + CDK (table, sidenav), or PrimeNG; ngx-charts/ECharts for viz |
| **Plain HTML / Astro** | Semantic HTML + a headless layer + Chart.js; keep dependencies minimal |

**On Aceternity / heavy animated libraries:** great for marketing-flavored or "wow" surfaces (login, landing, a single highlight panel). For dense operational screens (tables, queues, settings), prefer calm, fast, accessible components — motion that fights scanning is anti-slop. Use animation purposefully, respect `prefers-reduced-motion`.

**On MUI specifically:** if the project already uses MUI, build the dashboard with MUI + MUI X (DataGrid for big tables, X Charts for viz) and theme via `createTheme`. Pull layout/component references from `https://mui.com/material-ui/all-components/`. Don't pair it with a Tailwind component kit.

### 4.2 What to research per component

For each component you need (table, chart, KPI card, nav, dialog, form), research the **accessible structure and behavior** (keyboard, focus, ARIA), an **API that fits the stack**, and **how it themes via tokens** — then restyle to the project's tokens rather than pasting in a foreign design. Browse text-first per `lean-browse`.

## 5. Dashboard information architecture & layout

A dashboard's usability is mostly its structure. Standard, proven shell:

- **App shell:** persistent left **sidebar** (primary nav, grouped by area, with clear active state and a collapsed/icon-only mode), a **topbar** (search, environment/tenant switcher, notifications, user menu, breadcrumbs), and a **content region** with a consistent `PageHeader` (title, description, primary actions).
- **Navigation:** group related destinations; show the active item; support keyboard nav; collapse to icons or a drawer on narrow screens. Avoid both a flat 20-item list and deeply nested mystery menus.
- **Overview vs detail:** an overview/landing screen with KPIs + a few key tables/charts, then drill-down detail screens. Don't cram everything onto one page.
- **Layout grid:** a responsive grid for cards/widgets; consistent gutters from the spacing scale; cards align to the grid (no ragged heights where avoidable).
- **Scanning order:** most-important top-left, following reading order; primary action top-right of the page header; destructive actions guarded.
- **Density:** compact but breathable — tighter than a marketing site, but with enough spacing to group and separate. Use the spacing scale, not ad-hoc values.

## 6. Reusable component structure (structured, not one big file)

Build a small system of composable, prop-driven components, following the project's existing folder/naming conventions. Typical set (names adapt to the framework):

- **Layout:** `DashboardLayout` / `AppShell`, `Sidebar`, `SidebarNavItem`, `Topbar`, `PageHeader`, `PageContainer`.
- **Data display:** `StatCard` (label, value, delta/trend, optional sparkline, icon), `DataTable` (columns config, sorting, pagination, row selection, row actions — wrap the chosen table lib), `ChartCard` (title + chart + legend + states), `Badge`/`StatusPill`, `DescriptionList` for detail views.
- **Interaction:** `FilterBar` / `Toolbar`, `SearchInput`, `DateRangePicker`, `ConfirmDialog`, `FormField` wrappers, `Drawer`/`Modal` for create/edit.
- **Feedback:** `EmptyState`, `ErrorState` (with retry), `LoadingSkeleton` variants, `Toast`/notifications.

Structure rules:

- **Composition over duplication.** Each screen composes primitives; primitives don't hardcode page-specific data.
- **Props/slots, not copy-paste.** A second table reuses `DataTable` with a different column config — it isn't a forked copy.
- **Tokens, not literals.** Components read color/spacing/radius from the theme.
- **Co-locate by feature** if the project does, or by component type if it does — match what's there.
- **Type the contracts** (TS): explicit prop types/interfaces for every reusable component.

## 7. Dashboard anti-slop checklist

Walk this before claiming done — admin-specific tells on top of `frontend-craft` §6:

| Slop tell | Craft instead |
| --- | --- |
| Default/unthemed library look (stock MUI/shadcn) | Apply project tokens; tune to the theme |
| KPI cards showing a bare number with no context | Add label, unit, trend/delta, comparison period; sparkline where useful |
| Tables with every column, no alignment, no pagination | Column priority, right-aligned numerics, sticky header, pagination/virtualization, row actions |
| Random chart colors / rainbow everything | A defined, contrast- and color-blind-safe chart palette; color carries meaning |
| Animation everywhere (cards flying in) | Purposeful, fast motion; respect reduced-motion; calm on dense screens |
| Everything on one endless page | Overview + drill-down; sensible grouping |
| No active state / lost in navigation | Clear active nav, breadcrumbs, page titles |
| Gratuitous gradients / emoji headings | Tokenized color, real icon set, text headings |
| Only the populated state designed | All data states (§8) |
| Fixed-width layout that breaks on a laptop | Responsive grid + collapsible nav + scroll-safe tables |

## 8. Data-state checklist (dashboards live here)

For every widget, table, chart, and screen, design the full lifecycle — not just populated data:

- **Loading** — skeletons that match the final layout (no layout shift); per-widget, so one slow query doesn't blank the page.
- **Empty (first run)** — "no data yet" with a clear next action (e.g. "No users yet — invite your first").
- **Empty (filtered/no results)** — distinct from first-run; offer to clear filters.
- **Error** — human-readable message + retry; per-widget where possible so one failure doesn't kill the screen; never a raw stack trace.
- **Partial / paginating / loading-more** — pagination, infinite scroll, or "load more" handled; large datasets virtualized.
- **Populated edge content** — very long strings (truncate/wrap), huge and tiny counts, missing avatars/images, negative/zero values, stale-data indicators if real-time.
- **Permission-aware** — hide or clearly disable actions a role can't perform (and enforce server-side — UI gating is not security).
- **Interactive states** — hover/focus/active/selected/invalid on rows, controls, and nav.

## 9. Accessibility checklist

Follow `frontend-craft/reference.md` §7, plus dashboard specifics:

- **Landmarks:** `<nav>` for the sidebar, `<main>` for content, `<header>` for the topbar; headings in order per screen.
- **Tables:** real `<table>`/`<th scope>` semantics (or the lib's accessible table); sortable headers expose sort state; row actions are real buttons with labels; keyboard navigable.
- **Navigation & menus:** keyboard operable, visible focus, Esc closes menus/drawers, focus managed/trapped in modals.
- **Charts:** don't rely on color alone — provide labels/legends/tooltips and, where feasible, a text/table alternative for the underlying data.
- **Status by more than color:** badges/statuses include text or an icon, not just a colored dot.
- **Contrast:** text ≥ 4.5:1 (≥ 3:1 large), UI/chart boundaries ≥ 3:1; verify the chart palette too.
- **Motion:** respect `prefers-reduced-motion`.

## 10. Self-review before done

- **Gates:** did I investigate the app, roles, and top tasks (and diagnose the existing dashboard concretely)? Detect the stack and use only compatible components? Follow/write `DESIGN.md`?
- **Fit:** do the chosen components match both the stack and the real tasks, themed to the project's tokens — no second UI kit, no mismatched framework?
- **Structure:** is it a reusable, prop-driven component system (layout shell + primitives), not one giant page? Typed contracts? Matches existing conventions?
- **System:** color/type/spacing/radius driven by tokens, including a defined chart palette — no scattered magic values?
- **Slop:** passes §7 — no default-template look, KPIs have context, tables are readable, motion is purposeful?
- **States:** loading/empty(first + filtered)/error/partial/permission-aware and interactive states all handled (§8)?
- **A11y:** landmarks, accessible tables/menus/charts, contrast, focus, keyboard, status-not-by-color-alone (§9)?
- **Responsive:** holds up from a small laptop to a wide monitor; nav collapses; tables don't overflow the viewport?
- **Verify:** build/typecheck/lint passed and the dashboard actually rendered? State honestly anything you couldn't verify.

If any answer is "no," fix it before reporting done.
