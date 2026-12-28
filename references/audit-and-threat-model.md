# Audit and Threat Modeling Guide

Use this reference when performing deep audits, threat models, or bug-hunting analysis that benefit from structured rigor.

## Threat Modeling Workflow

* Break the system down into actors, entry points, data stores, external services, and trust boundaries.
* Map data flows across trust boundaries and note where authentication, authorization, validation, or sanitization happens.
* Apply STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) to find realistic abuse cases rather than theoretical trivia.
* Pay special attention to state transitions, multi-step workflows, race conditions, and cross-tenant or object-level access (IDOR).

## Attack Paths and Chaining

* A finding is strongest when it shows a step-by-step attack path: entry point -> attacker control -> validation/logic gap -> impact, documenting each stage explicitly.
* Track standalone weaknesses that are not directly exploitable on their own as primitives, and note what second flaw or condition could chain with them.
* Weight risk by realistic likelihood and impact together so low-probability edge cases do not drown out high-impact flaws.
* Map missing external context (e.g., runtime config, deployment topology, ownership, reachability) directly to the appropriate verdict tier: `Conditional / Needs External Fact` when the exploit depends on unverified deployment details, `Primitive` when the weakness requires another flaw or condition to achieve impact, and avoid labeling as `Confirmed` if key facts are unverified.

## Verdict Categories

* **Confirmed:** Verified in the inspected code or config with a clear, end-to-end attack path and all required runtime, configuration, or ownership facts verified.
* **Conditional / Needs External Fact:** Plausible path, but depends on unverified runtime config, deployment topology, or external behavior; the finding is only conditional until the missing context is confirmed.
* **Primitive:** A real weakness or capability that needs another flaw, race, or condition to achieve clear impact; if the required external context is missing, the finding should be labeled `Primitive` rather than `Confirmed`.
* **Defense-in-Depth Note:** A hardening improvement that reduces blast radius even if no direct exploit path is present.
* **Refuted:** An initially suspected issue that turns out to be mitigated, unreachable, or safe in context.
* **Avoid Confusing Conditional with Confirmed:** A finding labeled `Conditional / Needs External Fact` must reflect that key runtime, configuration, or ownership/reachability facts are unverified; do not label as `Confirmed` until those facts are verified in the deployment context.

## Severity Matrix (Separate From Verdict Certainty)

* **Critical:** Unauthenticated RCE, auth bypass, full DB/secret compromise, or broad cross-tenant takeover.
* **High:** Authenticated privilege escalation, IDOR on sensitive data, SSRF to internal metadata/services, or stored XSS with account impact.
* **Medium:** Limited information disclosure, missing CSRF/CORS controls with realistic conditions, or weak rate limiting on auth routes.
* **Low:** Minor info leaks (stack/version hints), non-critical misconfigurations, or narrow edge-case bugs.
* **Info:** Hardening opportunities (`Defense-in-Depth Note`) with no direct exploit path.

## Few-Shot `SEC-XX` Examples (Good vs. Bad)

### Good: `Confirmed`
* **`[SEC-01]` Hardcoded Secret Exposed in API Response — [Critical] | Verdict:** `Confirmed` | **Evidence:** `sample_server.js:8,31` (`SECRET_KEY = '<REDACTED_SECRET>'` returned in `apiKey`)
* **Attack:** `GET /api/user/1 -> unauthenticated caller -> hardcoded key returned in JSON -> full secret disclosure`
* **Missing Fact:** `None`
* **Proposed Defense:** Load `SECRET_KEY` from `process.env.SECRET_KEY` (fail startup if missing; no fallback) and strip `apiKey` from API responses. Regression test: request `/api/user/:id` and assert `apiKey` is absent.
* **Residual:** Rotate any previously exposed key in deployment secrets.

### Good: `Conditional / Needs External Fact`
* **`[SEC-02]` Outbound Fetch Allows Arbitrary URL (SSRF) — [High] | Verdict:** `Conditional / Needs External Fact` | **Evidence:** `sample_server.js:19-20` (`fetch(req.query.url)`)
* **Attack:** `GET /api/user/1?url=http://169.254.169.254/... -> attacker controls url -> no hostname allowlist -> server fetches internal target`
* **Missing Fact:** `Verification that egress firewalling blocks private/link-local IPs would downgrade impact; confirming internal reachability upgrades to Confirmed.`
* **Proposed Defense:** Parse URL with `new URL()`, allow only `https:` and explicit `allowedDomains`, and block private IP ranges after DNS resolution.
* **Residual:** DNS rebinding risk remains if egress isn't also restricted at the network layer.

### Good: `Refuted` (Avoid Crying Wolf)
* **`[SEC-03]` Suspected SQL Injection on User Lookup — [Info] | Verdict:** `Refuted` | **Evidence:** `db/users.js:14` (`db.query('SELECT id, name FROM users WHERE id = $1', [userId])`)
* **Attack:** `GET /api/user/:id -> attacker controls userId -> parameterized placeholder $1 prevents SQL syntax injection -> no injection impact`
* **Missing Fact:** `None`
* **Proposed Defense:** No code change required. Keep parameterized queries enforced via lint rules.
* **Residual:** `None`

### Bad (Do Not Write This)
* *"This might be vulnerable to SSRF or maybe confirmed depending on your setup."* (Violates single primary verdict, omits `file:line`, hedges instead of naming the missing fact.)
* *"`const SECRET_KEY = process.env.SECRET_KEY || 'fallback_key';`"* (Introduces a hardcoded fallback secret.)
