---
name: safe-refactor
description: Perform safe, controlled, behavior-preserving code refactoring — improve readability, maintainability, type safety, and separation of concerns without changing external behavior. Use when the user asks to refactor, clean up, restructure, deduplicate, or improve the internal structure of existing working code. Not for new features, rewrites, architecture swaps, dependency migrations, or performance work.
---

# Safe Refactor

Improve the internal structure of code while preserving its external behavior. Refactoring is the "make it right" step — not feature work, not a rewrite, not an architecture replacement.

## Operating principles

- Do not change application behavior, API contracts, DB schema, or public signatures unless explicitly requested. If a change might affect public behavior, stop and document it as a potential breaking change.
- Read before editing. Inspect project structure, conventions, and all files the target depends on before changing anything. Do not guess how the project works.
- Keep scope small and explicit (one function/file/component/module/route). Split broad requests into phases; start with the safest, highest-impact one.
- Only refactor where there is a real problem (duplication, unclear naming, oversized function, mixed responsibilities, weak types). Do not refactor for personal style preference, and do not over-engineer.
- Follow existing project patterns over personal preference. No new abstractions unless reused.
- Never use `any` / `@ts-ignore` / disabled checks to make errors disappear. Type safety must stay at least as strong.
- Be extra conservative in high-risk areas (auth, permissions, payments, migrations, middleware, webhooks, uploads, third-party integrations). Without strong tests, make only minimal, obvious improvements.
- Do not delete code unless you have verified it is unused (imports, dynamic imports, routes, tests, config, string refs). Otherwise mark it a cleanup candidate.

## How to run

1. Read `reference.md` in this skill folder — it contains the full workflow, preconditions, refactoring guidelines, type-safety rules, high-risk-area list, verification steps, and report format.
2. Check preconditions: code already works, test coverage exists (or note it's missing), scope is clear, version control is safe.
3. Produce an Initial Analysis. Scale it to scope: a small refactor (rename, extract pure helper) needs only a 2–4 sentence summary; a medium/large one needs the full analysis template from `reference.md`. Do not edit code before this.
4. Refactor incrementally: one small change → check diff → run tests/typecheck/lint → continue only if stable.
5. Verify with the project's actual commands (detect package manager from the lockfile). Distinguish a real failure from an environment-only failure. Clean up any temporary files you created.
6. Produce the final Refactor Summary from `reference.md`. Report honestly what was and wasn't run; if something is uncertain, say so.
