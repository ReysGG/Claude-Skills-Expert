# Security Review — Full Methodology & Reference

The full playbook behind `SKILL.md`. This is a **defensive** review: find, explain, prioritize, and remediate real weaknesses. Never produce working exploits or weaponized proof-of-concept (see §6).

The one rule everything serves: **spend your attention where an attacker would get the most leverage** — where untrusted input reaches a sensitive operation, and where access decisions are made. Audit there first; don't grade every file equally.

## 1. The risk model — why this order

A detailed review is risk-based, ordered by *impact × exposure*, not alphabetically or feature-by-feature. The sequence:

0. **Map the attack surface & trust boundaries.** You cannot prioritize what you haven't located. Find every place untrusted input enters and every boundary it crosses (§2).
1. **Authentication** — can an attacker become a user / stay authenticated improperly?
2. **Authorization / access control** — can an authenticated user reach data or actions that aren't theirs? *Broken Access Control is OWASP A01 — the most common high-impact class; IDOR/BOLA lives here.* This is the security-critical "core logic."
3. **Untrusted-input data flows (injection family)** — does attacker-controlled data reach a dangerous sink (DB, shell, filesystem, outbound request, HTML, deserializer)?
4. **Secrets & sensitive data** — are credentials, keys, and PII exposed, weakly protected, or leaked?
5. **Configuration & dependencies** — insecure defaults, missing headers, and known-vulnerable libraries.

**Where business logic fits:** audit core/business logic at the points where it *enforces a security invariant* — money movement, balance/quota checks, permission and ownership checks, tenant isolation, state machines that gate privileged actions, idempotency of sensitive operations. A feature with no security invariant is lower priority than a small auth check.

**Mindset:** *assume breach* and check **defense in depth** — server-side enforcement, not client/UI gating; least privilege; fail-closed. A control that only exists in the frontend is effectively absent.

## 2. Attack surface & trust boundaries (do this first)

Enumerate and write down the surface before auditing. State coverage at the top of the report.

**Entry points (where untrusted input arrives):**
- HTTP routes / API endpoints (REST/GraphQL/RPC), including admin and internal ones
- Forms and query/path params; request headers and cookies
- Webhooks and third-party callbacks
- File uploads / imports / parsers
- Message-queue / event consumers, cron/job inputs
- CLI args, environment variables, config files
- WebSockets / SSE / long-poll channels

**Trust boundaries (where data crosses privilege levels):**
- Client → server; service → service; tenant → tenant
- Unauthenticated → authenticated → privileged/admin
- Application → database / OS / filesystem / outbound network

**Sensitive sinks (where bad input does damage):**
- DB queries (SQL/NoSQL/ORM raw), `exec`/`spawn`/shell, `eval`/dynamic code/templates
- Filesystem paths, outbound HTTP (SSRF), HTML render / `innerHTML`, redirects
- Serialization/deserialization, command to external systems

**Also map:** the authn/authz model (sessions/tokens, roles/permissions, middleware/guards), where secrets live, third-party integrations, the framework + its security defaults, and the dependency manifest + lockfile.

Output of this step is a short surface map — feed it to the per-area sub-agents (§4) so each knows exactly what to inspect.


## 3. Severity classes

Grade every finding by **impact × exploitability** and explain the reasoning — the label alone is not enough. Consider: how bad is the outcome (RCE, full data breach, account takeover vs. minor info leak), how reachable is it (unauthenticated & remote vs. needs admin + local + a race), how many users/records are affected, and whether compensating controls exist.

| Class | Meaning | Typical examples |
| --- | --- | --- |
| **Critical** | Trivially/remotely exploitable with severe impact; fix now. | Unauthenticated RCE, SQLi giving full DB access, auth bypass, hardcoded prod credentials/keys in the repo, mass PII exposure via an open endpoint. |
| **High** | Serious impact, realistically exploitable, often pre-auth or low-priv. | IDOR/BOLA exposing other users' data, privilege escalation, stored XSS, SSRF to internal services, broken access control on a sensitive action, weak password/session handling enabling takeover. |
| **Medium** | Real risk but gated (needs auth, specific conditions) or moderate impact. | Reflected XSS, CSRF on a state-changing action, missing rate limiting on auth, verbose errors leaking internals, weak crypto for non-critical data, missing authz on a low-sensitivity resource. |
| **Low** | Minor impact or hard to exploit; defense-in-depth gap. | Missing security headers, overly broad CORS without a proven exploit, minor info disclosure, verbose version banners. |
| **Informational** | No direct vulnerability; hardening, hygiene, or best-practice note. | Dependency slightly behind, missing `SameSite` where impact is low, suggestions to add logging/monitoring. |

Rules:
- **Confirm before grading.** A pattern match is a *lead*; verify the data actually reaches the sink and the control is actually missing before assigning a class.
- **Downgrade with evidence, not assumption.** Only lower severity for a compensating control you have *verified* (e.g. an upstream parameterized layer, a real authz middleware that runs first).
- **Report highest-first.** Order the report Critical → Informational so the reader fixes the worst things first.
- **Two grades to note explicitly:** `Needs Verification` (a likely issue you couldn't confirm in the time/scope) and `By Design` (looks risky but is an accepted, justified decision — note it so it isn't re-flagged).

## 4. Token-frugal sub-agents

If the environment supports sub-agents, fan the audit out to **specialized, read-only** agents — one per area — running in parallel. This both separates concerns and protects the main context window: each agent reads a lot of code but returns only a **distilled findings list**, never raw dumps.

**Contract for every sub-agent:**
- Scope: exactly one area + the relevant slice of the §2 surface map.
- **Read-only — must not modify code.**
- Returns a compact list of findings only, each as: `severity | file:line | one-line issue | why it matters | fix`. No pasted source beyond the minimal snippet that proves the finding.
- Defensive: report weaknesses and fixes, not exploits.

**Recommended agents:**

### 1. Attack-Surface Mapping Agent
Enumerate entry points, trust boundaries, sensitive sinks, the authn/authz model, secrets locations, integrations, stack, and dependencies (§2). Output: the surface map the other agents consume. Must not modify code.

### 2. Auth & Session Agent
Audit authentication, session/token issuance and validation, password storage, reset/MFA, and account lifecycle (§5.1). Returns distilled findings. Must not modify code.

### 3. Authorization / Access-Control Agent
Hunt IDOR/BOLA, privilege escalation, missing server-side checks, and tenant isolation across every sensitive route/action (§5.2). The highest-yield agent. Must not modify code.

### 4. Injection / Data-Flow Agent
Trace untrusted input from each entry point to dangerous sinks (SQL/command/code/XSS/SSRF/path/deserialization) (§5.3). Must not modify code.

### 5. Secrets, Config & Dependencies Agent
Find hardcoded/leaked secrets, crypto misuse, sensitive-data exposure, insecure config/headers, and known-vulnerable dependencies — using `lean-browse` for advisory/CVE lookups (§5.4–5.5). Must not modify code.

Merge each agent's distilled list into the single report (§7), de-duplicate, and re-rank by severity. If sub-agents aren't available, run the same areas sequentially yourself, in the §1 order.


## 5. Per-area checklists

Audit in this order. Each item is a question to answer with evidence (`file:line`), not a box to tick blindly.

### 5.1 Authentication

- Passwords hashed with a strong, salted KDF (bcrypt/scrypt/argon2) — never MD5/SHA1/plaintext/reversible.
- Login has brute-force protection (rate limit / lockout / backoff) and no username-enumeration via differing responses/timing.
- Sessions: tokens are high-entropy, rotated on login/privilege change, invalidated on logout; cookies are `HttpOnly`, `Secure`, `SameSite`.
- JWT (if used): algorithm pinned (no `alg: none`/`HS`/`RS` confusion), signature verified, expiry + audience/issuer checked, secret strong and not in the repo.
- Password reset: tokens single-use, expiring, high-entropy, not leaked in logs/URLs/referrer; no account takeover via host-header or response differences.
- MFA (if present) can't be bypassed (e.g. skipping the second step, reusing codes).
- No auth logic enforced **only** on the client.

### 5.2 Authorization / access control *(highest yield)*

- **Every** sensitive route/action checks authorization **server-side**, after authentication — not just hidden in the UI.
- **IDOR/BOLA:** any object referenced by id/slug/path (`/orders/123`, `getDoc(id)`) verifies the current principal *owns or may access that specific object* — not merely that they're logged in.
- **Function-level authz:** admin/privileged endpoints verify role/permission; no privilege escalation by changing a role field, mass-assignment, or hitting an undocumented endpoint.
- **Tenant isolation:** multi-tenant queries are always scoped by tenant; no cross-tenant read/write via id manipulation.
- Default-deny: unknown routes/actions fail closed; new endpoints aren't accidentally public.
- Indirect paths checked too: GraphQL resolvers, batch endpoints, export/report, webhooks, and background jobs enforce the same checks.
- Authorization isn't decided by attacker-controllable input (e.g. a role/`isAdmin` flag read from the request body or a JWT claim that isn't verified server-side).

### 5.3 Untrusted-input data flows (injection family)

Trace each entry point's data to its sink; a sink is only safe if input is parameterized, escaped, or validated **for that context**.

- **SQL/NoSQL:** parameterized queries / safe ORM usage; no string-concatenated queries; no `$where`/operator injection in NoSQL.
- **Command/code:** no untrusted data in `exec`/`spawn`/shell strings, `eval`, `Function`, dynamic `require`/`import`, or deserialization of attacker data.
- **XSS:** output encoded for its context; `dangerouslySetInnerHTML`/`v-html`/`|safe`/`innerHTML` only on sanitized or trusted content; a CSP as defense in depth.
- **SSRF:** outbound requests built from user input validate scheme/host against an allowlist and block internal/metadata ranges (`169.254.169.254`, `localhost`, RFC-1918).
- **Path traversal / file:** filenames/paths are normalized and confined to an intended directory; uploads validate type/size and aren't served as executable.
- **Template / SSTI / open redirect / header & log injection:** untrusted data isn't interpolated into templates, redirect targets, response headers, or logs unescaped.
- **Validation posture:** prefer allowlist validation at the boundary; treat *all* external data (including from your own DB if it originated from users) as untrusted at the sink.


### 5.4 Secrets & sensitive data

- No hardcoded secrets in source, config, or history (API keys, DB passwords, private keys, tokens). Check committed `.env`, fixtures, and sample files too.
- Secrets come from env/secret manager, are not logged, and aren't echoed in errors or responses.
- **Crypto:** standard, current algorithms (AES-GCM, not ECB; SHA-256+, not MD5/SHA1); strong RNG (`crypto`, not `Math.random`) for tokens/IDs; no homemade crypto; TLS enforced in transit.
- **PII / sensitive data:** minimized, access-controlled, encrypted where appropriate; not exposed in URLs, logs, analytics, or over-broad API responses (mass assignment / over-fetching).
- Error handling fails closed and doesn't leak stack traces, queries, versions, or internal paths to clients.

### 5.5 Configuration, headers & dependencies

- Production config: debug/dev modes off, no exposed admin/debug endpoints, default credentials changed.
- Security headers present where relevant (CSP, HSTS, `X-Content-Type-Options`, frame options); CORS is not `*` with credentials, and origins are allowlisted.
- Cookies/sessions configured securely (see §5.1); CSRF protection on state-changing, cookie-authenticated requests.
- Rate limiting / abuse protection on auth and expensive endpoints.
- **Dependencies:** scan the manifest/lockfile for known-vulnerable versions; use `lean-browse` (text-first) to confirm advisories/CVEs and fixed versions. Flag unmaintained or suspicious/typosquatted packages. Recommend pinned, patched versions.

## 6. Defensive scope & disclosure

- **Allowed:** describe the vulnerability, its root cause, the data flow that reaches it, its impact and severity, and the fix. A short, **non-runnable** illustration of the flaw (e.g. "input `' OR 1=1 --` is concatenated here") is fine to explain *why* it's exploitable.
- **Not allowed:** complete, runnable exploits or weaponized PoCs; attack scripts, payloads tuned to bypass a specific WAF, credential-stuffing/scraping tooling, or anything whose primary use is to attack rather than to understand and fix.
- Handle any real secrets you discover carefully: reference them by name/location, never reproduce the full value in the report. Recommend rotation.
- This skill reviews the **user's own codebase** for defensive purposes. If asked to turn findings into an attack tool, decline and offer the fix instead.

## 7. Report format

Lead with an honest summary and coverage, then findings highest-severity first.

```md
# Security Review

**Scope/coverage:** <areas & paths reviewed; what was NOT reached>
**Method:** <sub-agents used / sequential; stack; dependency scan source>

## Summary
- Posture verdict in 2–3 sentences (honest, not alarmist).
- Counts: Critical / High / Medium / Low / Info.
- Top 3 issues to fix first and why.

## Findings  (ordered Critical → Informational)
### [SEVERITY] <short title>
- **Severity rationale:** <impact × exploitability — why this class>
- **Location:** `path/to/file.ext:line` (+ the data flow: entry → sink)
- **Explanation:** what it is and why it's dangerous / how it's reached.
- **Remediation:** the concrete fix (and the secure pattern to use).
- **Status:** Confirmed | Needs Verification | By Design

## Hardening & informational
<lower-priority defense-in-depth notes>

## Not reviewed / could not verify
<honest gaps — never imply coverage you didn't achieve>
```

Each finding must explain its severity, not just label it — that explanation is the deliverable the user asked for.

## 8. Self-review before done

- Did I **map the surface first** and audit in risk order (auth → authz → injection → secrets → config/deps)?
- Is **every finding confirmed** to `file:line` with a real data flow — not just a pattern match? Are unconfirmed ones labeled `Needs Verification`?
- Does **each finding carry a severity class with reasoning** and a concrete fix?
- Did I focus on **security-enforcing core logic** and state coverage + gaps honestly?
- Did I stay **defensive** — no runnable exploits, secrets referenced not reproduced?
- If I applied fixes: smallest safe change, no control weakened, build/tests verified?
