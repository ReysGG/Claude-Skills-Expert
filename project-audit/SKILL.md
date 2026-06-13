---
name: project-audit
description: Deep, strict, evidence-based audit of a codebase to find empty/fake/mocked UI, no-op buttons, forms that don't persist, hardcoded data, missing or unconnected API endpoints, dead links, dead code, frontend-only permission checks, and incomplete user flows. Use when the user wants to verify a project actually works end-to-end versus just looking finished, or asks for an audit, QA pass, or production-readiness/MVP check.
---

# Project Audit — Anti Empty UI

Verify that a project genuinely works end-to-end, rather than just looking polished. The core risk you are hunting: UI that appears complete but is actually empty, mocked, hardcoded, not wired to an API, or not persisted to the database.

## Operating principles

- Inspect actual source code. Do not trust README, PRD, comments, or screenshots unless verified in code.
- A feature is not done just because it looks done. Use the status labels (Functional / DB-backed, Partial, UI Only / Empty, Mock Data, Hardcoded, No-op, Broken, Dead Link, Dead Code, Security Risk, Not Verified).
- Every claim must be traceable to `file:line`. Use Grep/Read to trace endpoints from route → controller → service → DB query. If you cannot verify, label it `Not Verified` — never present an assumption as a finding.
- Pattern matches (`setTimeout`, `disabled`, `console.log`, `Math.random`, etc.) are signals to investigate, not findings. Confirm in context first.
- Prioritize: audit auth/session flows first, then anything that writes to the DB, then read-only pages. If the project is too large for a full per-page pass, deeply audit critical flows and explicitly list what you did not reach. State coverage at the top of the report.

## How to run

1. Read `reference.md` in this skill folder — it contains the full audit methodology, status-label definitions, per-area checklists, the Every Page Checklist, Definition of Done, and the complete final-report structure.
2. Build a project map (stack, apps, routes, backend, DB/ORM, auth, tests) before auditing anything.
3. Inventory all routes/pages/screens/endpoints/nav links; flag dead links immediately.
4. Audit in priority order using the checklists in `reference.md`, tracing each finding to evidence.
5. Produce the Markdown report following the structure in `reference.md`, leading with an honest executive summary and coverage statement.

If the user asks you to implement fixes after the audit, follow the Implementation Mode rules at the end of `reference.md`: no UI without real functionality, no hardcoded business data, create missing endpoints/schema, add loading/error/empty/success states, and verify before claiming success.
