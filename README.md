# Claude Code Skills

A collection of [Claude Code](https://claude.com/claude-code) skills for auditing, refactoring, security review, playtesting, and crafting frontend UI for software projects — plus a low-context browsing discipline that composes with the others.

Each skill is a folder with a `SKILL.md` (concise frontmatter + workflow) and, where needed, a `reference.md` with the full methodology. Skills trigger automatically from natural language, or you can invoke them explicitly with a slash command (see [Usage](#usage)).

## At a glance

| Skill | Use it to… |
| --- | --- |
| [`project-audit`](#project-audit) | Prove an app actually works end-to-end — expose UI that only *looks* finished. |
| [`security-review`](#security-review) | Find, explain, and prioritize vulnerabilities by severity (defensive). |
| [`user-playtest`](#user-playtest) | Drive a running app like a real user and get a reproducible bug report. |
| [`safe-refactor`](#safe-refactor) | Improve internal code structure without changing external behavior. |
| [`frontend-craft`](#frontend-craft) | Build or refine intentional UI (not AI slop) on a real design system. |
| [`admin-dashboard`](#admin-dashboard) | Build or rescue an admin dashboard that's ugly or unusable — investigate, theme, and ship a reusable component system. |
| [`lean-browse`](#lean-browse) | Browse text-first to slash context cost — a discipline the others compose with. |

## Skills

### `project-audit`
Deep, strict, evidence-based audit of a codebase to expose UI that looks finished but isn't — empty/fake/mocked screens, no-op buttons, forms that don't persist, hardcoded data, missing or unconnected API endpoints, dead links, dead code, and frontend-only permission checks. Every finding is traced to `file:line`; unverifiable items are labeled `Not Verified` rather than guessed. Produces a structured production-readiness report.

### `security-review`
Defensive, risk-based security audit of a codebase. Maps the attack surface and trust boundaries first, then reviews in priority order — authentication, authorization/access control (IDOR/BOLA, privilege escalation, tenant isolation), untrusted-input data flows (injection: SQLi, command, XSS, SSRF, path traversal, deserialization), secrets and crypto handling, then configuration, headers, and vulnerable dependencies. Fans the work out to token-frugal read-only sub-agents that return only distilled findings, classifies every issue by severity (Critical → Informational) with an explanation of impact and exploitability, and traces each to `file:line` with concrete remediation. Defensive only — it reports and (when asked) fixes, never weaponizes; composes with `lean-browse` for CVE/advisory lookups.

### `user-playtest`
Role-plays as a naive, non-technical user and exercises a running web app through the browser. Auto-detects a browser driver (Playwright MCP, falling back to a Playwright script), discovers the app's roles, then clicks through every page, runs full CRUD, submits forms with good and bad input, pushes edge cases, and watches the console/network for silent failures. Produces a reproducible bug report with steps, screenshots, severity, and root-cause + suggested fix per issue. Reports only; it does not edit code unless asked.

### `safe-refactor`
Safe, controlled, behavior-preserving refactoring. Improves readability, maintainability, type safety, and separation of concerns without changing external behavior. Works in small, verified increments, follows existing project patterns, stays conservative in high-risk areas (auth, payments, migrations), and never weakens type safety to silence errors.

### `frontend-craft`
Builds or refines frontend UI that looks intentionally designed rather than generic AI slop. Detects the project's actual stack first (framework, language, styling system, existing component library, design tokens) so it never proposes a mismatched component, then locks a design direction — follows `DESIGN.md` if present, otherwise asks the user to pick a theme and writes `DESIGN.md` to persist it. Researches stack-appropriate components/patterns independently (text-first, composing with `lean-browse`), then builds on a real design-token system with all UI states, responsiveness, and accessibility. Ships with an anti-slop checklist, an a11y checklist, and a `DESIGN.md` template.

### `admin-dashboard`
Builds a new admin dashboard or rescues an existing one that works but looks and feels bad (ugly, cluttered, unusable, generic). A domain specialization of `frontend-craft` for admin panels and back-office tools. Investigates the project first — what the app does, who the admin roles are and their top jobs-to-be-done, the real data entities, and exactly why the current dashboard fails — using a read-only context-gathering sub-agent where supported, before touching anything. Locks a design direction (follows `DESIGN.md` or writes one, with dashboard-specific density, dark-mode, chart-palette, and status-color choices), confirms which components actually fit the stack and the tasks, then sources them from stack-appropriate libraries (MUI/MUI X, Aceternity UI, shadcn/ui, Tremor, TanStack Table, and more — mapped per framework) and builds a structured, reusable, prop-driven component system: app shell, grouped navigation, data tables, charts, KPI cards, forms, and every data state (loading/empty/error/permission-aware). Ships with a dashboard anti-slop checklist, a data-state checklist, and a dashboard a11y checklist; composes with `lean-browse` for component research.

### `lean-browse`
Text-first, low-context browsing discipline. Cuts the context bloat caused by screenshots and stale page snapshots by defaulting to text accessibility/DOM snapshots, interacting via element refs instead of pixel coordinates, and auto-detecting the lightest available driver (plain HTTP fetch → text-first browser MCP → text-first CLI → screenshot driver as a last resort). Screenshots are reserved for genuine visual checks, kept scoped and downscaled, and never re-analyzed in a loop. Governs *how* to browse, so it composes with task skills like `user-playtest`.

> **How they compose:** `lean-browse` governs *how* to browse, so the browser-using skills lean on it to stay context-cheap — `user-playtest` while driving the app, `frontend-craft` and `admin-dashboard` while researching components, and `security-review` while looking up CVEs/advisories. `admin-dashboard` is a domain specialization of `frontend-craft` (it inherits the stack + design-direction gates and adds dashboard-specific discovery, components, and structure).

## Install

Copy the skill folders into your Claude Code skills directory.

**User-level** (available in every project):

```bash
# macOS / Linux
cp -r project-audit safe-refactor user-playtest lean-browse frontend-craft security-review admin-dashboard ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
Copy-Item -Recurse project-audit,safe-refactor,user-playtest,lean-browse,frontend-craft,security-review,admin-dashboard "$env:USERPROFILE\.claude\skills\"
```

**Project-level** (only for one repo): copy them into that repo's `.claude/skills/` instead.

Restart your Claude Code session so the new skills are picked up.

## Usage

Invoke explicitly with a slash command:

```
/project-audit
/security-review
/user-playtest
/safe-refactor
/frontend-craft
/admin-dashboard
/lean-browse
```

Or just describe the task in natural language — each skill's `description` is written so Claude triggers it automatically (e.g. "audit this project for fake UI", "review this code for security holes", "refactor this module safely", "test my app like a real user").
