---
name: security-review
description: Defensive, risk-based security review of a codebase — find, explain, and prioritize real vulnerabilities so they can be fixed, classified by severity. Maps the attack surface and trust boundaries first, then audits in priority order: authentication, then authorization/access control (IDOR/BOLA, privilege escalation, tenant isolation), then untrusted-input data flows (injection: SQLi, command, XSS, SSRF, deserialization, path traversal), then secrets and sensitive-data/crypto handling, then configuration, security headers, and vulnerable dependencies. Focuses on the core security-enforcing logic, fans work out to token-frugal specialized read-only sub-agents that return only distilled findings, and traces every finding to `file:line` with a severity class, an explanation of impact and exploitability, and concrete remediation. Defensive only — it reports and (when asked) fixes; it does not write exploits or weaponized proof-of-concept. Use when the user wants a security review/audit, a vulnerability or threat/risk assessment, or asks "is this code secure" / "where are the security holes".

---

# Security Review — Risk-Based, Defensive

Find, explain, and prioritize the real security weaknesses in this codebase so they can be fixed. This is a **defensive** review: you identify vulnerabilities, explain *why* they're dangerous and *how* they'd be reached, rate their severity, and propose concrete fixes. You do **not** build working exploits or weaponized proof-of-concept.

The review is **risk-based**, not exhaustive-by-file. The highest-severity, most-exploitable issues cluster where **untrusted input meets a sensitive operation** and where **access is decided** — so you start there, not at arbitrary "features." Order: **map the attack surface → authentication → authorization → injection/data-flow → secrets → config/dependencies.** "Core logic" matters most where it *enforces a security invariant* (money movement, permission checks, resource ownership, tenant isolation), not features in general.

Read `reference.md` in this skill folder for the full methodology: the risk-prioritization model and rationale, the attack-surface/trust-boundary map, the severity-class definitions and criteria, the per-area checklists, the token-frugal sub-agent pattern, the defensive-scope rules, and the report/finding format.

## Operating principles

- **Defensive only.** Identify, explain, prioritize, and (when asked) fix. Never produce a working exploit, weaponized PoC, or attack tooling. A minimal, non-runnable illustration of *why* something is vulnerable is fine; a ready-to-run attack is not.
- **Risk-based, focused on the core.** Map the attack surface first, then audit in the order above. Don't boil the ocean — concentrate on the security-enforcing paths and the highest-exposure surface. State coverage and what you didn't reach.
- **Evidence over speculation.** Trace untrusted data from entry point to sink; tie every finding to `file:line`. A pattern match (`eval`, `dangerouslySetInnerHTML`, string-built SQL, `md5`, etc.) is a *lead* to confirm in context, not a finding. If you can't verify, label it `Needs Verification` — never present a guess as a confirmed vulnerability.
- **Classify every finding by severity** (Critical / High / Medium / Low / Informational) using **impact × exploitability**, and explain the reasoning, not just the label.
- **Token-frugal sub-agents.** Where the environment supports them, fan out specialized **read-only** sub-agents (attack-surface map, auth/authz, injection/data-flow, secrets/config/deps). Each returns a *distilled* findings list (severity + `file:line` + explanation + fix), not raw code dumps — keeping the main context lean. Sub-agents must not modify code.
- **Browse lean.** For CVE/advisory/dependency lookups, follow the `lean-browse` discipline (text-first, no screenshot loops).
- **Assume breach.** Check defense in depth (server-side enforcement, not just client/UI gating), not only the perimeter.
- **Report first, fix carefully.** Don't silently rewrite security code. Apply fixes only when asked, with the smallest change that closes the issue, and never weaken another control to do it. Be especially conservative with auth, crypto, sessions, and payments.

## How to run

1. **Read `reference.md`** — it holds the risk model, the attack-surface map, the severity-class definitions, the per-area checklists, the sub-agent pattern, and the report format referenced below.
2. **Map the attack surface and trust boundaries first.** Enumerate entry points (routes/APIs, forms, webhooks, file uploads, queue/message consumers, CLI, env-driven config), where untrusted input enters, the authn/authz model, the sensitive sinks (DB, shell/`eval`, filesystem, outbound requests, HTML render, serialization), where secrets live, third-party integrations, and the stack + dependency manifest. State coverage up front.
3. **Audit in priority order**, fanning out to token-frugal read-only sub-agents per area, each returning only distilled findings:
   1. **Authentication** — login, session/token issuance & validation, password reset, MFA, account lifecycle.
   2. **Authorization / access control** — per-object checks (IDOR/BOLA), privilege escalation, missing server-side enforcement, multi-tenant isolation.
   3. **Untrusted-input data flows** — the injection family (SQL/NoSQL, command/code, XSS, SSRF, path traversal, deserialization, template injection).
   4. **Secrets & sensitive data** — hardcoded secrets, weak or misused crypto, PII at rest/in transit, leaky logs/errors.
   5. **Configuration & dependencies** — insecure defaults, missing security headers/CORS, debug endpoints, and known-vulnerable dependencies (look up advisories via `lean-browse`).
4. **For each finding:** assign a **severity class with reasoning** (impact × exploitability), trace it to `file:line`, explain the impact and how it's reached, and give a **concrete remediation**. Confirm in context before reporting.
5. **Produce the report** following `reference.md`: an honest executive summary + coverage statement, then findings grouped **highest severity first**, each with explanation, evidence (`file:line`), and fix — and an explicit list of what you could not reach or verify. Stay defensive throughout.
6. **If asked to fix afterward:** apply remediations conservatively (smallest change that closes the issue, no weakening of other controls), verify the build/tests, and re-check the fixed path. Report what was and wasn't verified.
