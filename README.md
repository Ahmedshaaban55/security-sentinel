# ============================================================
# FILE: README.md
# ============================================================
# Security Sentinel

An offensive-and-defensive security skill for auditing, hardening, and reviewing web applications—built with Node.js and Express in mind, and calibrated for vibe-coded MVPs where speed usually outruns boundaries.

## What It Does

* **Read-only approval gate:** Audits first, proposes exact diffs, and stops before editing files or running mutating commands—with side-effect tiering (`Low-risk` vs. `High-risk`) and secret/PII redaction.
* **Calibrated verdicts & attack chains:** Enforces one primary verdict (`Confirmed`, `Conditional / Needs External Fact`, `Primitive`, `Defense-in-Depth Note`, `Refuted`), `SEC-XX` IDs, severity separate from certainty, and `entry -> control -> gap/bypass -> impact` paths.
* **Entry-gate & vibe-code coverage:** Flags single-line backdoors, auth/ownership gaps, mass assignment, SSRF, webhook/payment trust bugs, lockfile drift, and AI/MCP boundary flaws.
* **Lazy-loaded references:** Keeps `SKILL.md` lean on tokens while pulling `references/audit-and-threat-model.md` and `references/hardening-and-vibe-checks.md` on demand.

## Repository Structure

```text
security-sentinel/
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── references/
    ├── audit-and-threat-model.md
    └── hardening-and-vibe-checks.md
Setup
Clone or copy this folder into your agent's skills directory (for example, Claude Code's skills path).
Confirm SKILL.md and references/ sit together with exact filenames.
Set required runtime secrets in your environment when testing sample servers (never commit .env files or fallback keys).
Usage
Audit a diff or app: Ask your agent to run a security review with security-sentinel; approve specific SEC-XX IDs before any edits are applied.
Sample fixtures: Inspect sample_server.js (intentional flaws) and sample_server_fixed.js (remediated reference) if you keep local test fixtures—exclude scratch outputs like temp_test_files/, analysis_report.md, and test_analysis.md from commits.
Contributing: See CONTRIBUTING.md for verdict rules, PR expectations, and testing guidelines.
License

MIT License — see LICENSE.

============================================================
FILE: SKILL.md
============================================================
name: security-sentinel
description: >
End-to-end offensive + defensive security review (Node.js/Express and web stacks).
Finds entry-point backdoors, exploit chains, bypasses, and fixable defenses with
calibrated verdicts, strict read-only approval gates, safe file writes, and
redaction; skip for unrelated UI/copy tasks.
Security Sentinel
Operating Rules & Permission Boundaries
Default load: Read this file only. Load references/audit-and-threat-model.md for deep threat models, chaining, and SEC-XX verdict examples; load references/hardening-and-vibe-checks.md for MVP/AI-code fixes and hardening patterns.
Host overrides prose: CLI/host permission flags and sandboxes override skill instructions. Prefer read-only/plan mode during inspection; never fight auto-mode limits.
Approval gate (hard stop): Do not edit, overwrite, create, or delete any file—or run mutating commands—until the user explicitly approves. Present findings, exact proposed diffs, and target paths first.
Side-effect tiering: Classify proposed changes before asking for approval:
Low-risk: Docs, comments, non-functional cleanup, or adding isolated tests.
High-risk (require explicit line-item approval): Auth/middleware rewrites, access-control changes, DB migrations, dependency bumps, or secret/key rotation.
Secret & PII redaction: Never print or write real tokens, API keys, passwords, .env values, session cookies, private keys, or PII. Mask to placeholders (e.g., <REDACTED_SECRET>).
Anti-fabrication rule: Never invent or guess CVE IDs, advisory numbers, package versions, npm audit findings, or test/command outputs. Only cite identifiers and results actually observed in tool output or inspected files; otherwise state Not verified.
Bounded scope & output caps: Default to changed files/diffs unless a full audit is requested; otherwise target entry points, auth/middleware, sinks, configs, and manifests. Summarize instead of quoting full files. If findings are numerous, group repeats, detail top items, and state remaining counts.
Attack + Defense Loop (Read-Only Until Approved)
Surface & Boundaries: Map routes/inputs, trust zones, auth/session guards, sinks (DB, exec, fs, net, crypto, AI/MCP), env/config, and lockfiles. Check manifest vs. lockfile mismatches, unpinned git/tarball URLs, and risky postinstall scripts.
Entry-Gate Scan: Flag any single line that lets attackers in—auth bypasses, debug/backdoor routes, hardcoded tokens/keys, rejectUnauthorized: false, wildcard CORS with credentials, or exposed admin/internal listeners—and draft its removal/gate.
Offensive Pass (Break It): Trace source -> transforms/guards -> sink across single and cross-file contracts:
Injection (SQL, cmd, template, path/archive traversal, SSRF), IDOR/BOLA, mass assignment, deserialization, race/TOCTOU, prompt/tool injection.
Auth/session/crypto: timing-safe comparisons, JWT alg/claims/expiry, rate-limiting/lockout on auth routes, HttpOnly/Secure/SameSite cookie flags.
Boundaries: client vs. server field/type mismatches, reverse-proxy spoofing (X-Forwarded-For, X-Original-URL), webhook signature verification order.
False-Positive & Reachability Guards: Exclude/downgrade client-only checks vs. server guards, tests/mocks/dead routes, build-time vs. runtime envs, and framework auto-escaping/ORM parameterization. Deduplicate overlaps and link secondary causes.
Verdict, ID & Severity: Assign a stable ID (SEC-01, SEC-02, ...), one primary verdict (certainty), and one severity (Critical | High | Medium | Low | Info). Never claim Confirmed without code/config proof; mark blind layers Not verified. On re-runs, skip already-remediated IDs unless regressions appear.
Defensive Plan (Awaiting Approval): Draft the smallest complete fix—remove/gate backdoors, apply vibe-code fixes (fail-closed server auth/ownership, explicit field allowlists instead of raw req.body, server-side price/total lookup, parameterized queries/execFile/path checks, raw-body webhook verification, no hardcoded secrets/fallbacks or client-exposed keys, safe cookies/CORS, stripped debug routes, pinned deps), plus a negative/regression test and check command.
Residual Boundary: Separate what can be patched now from what requires external facts, infra/runtime changes, or architectural redesign.
Verdicts (One Primary per Finding)
Confirmed | Conditional / Needs External Fact | Primitive | Defense-in-Depth Note | Refuted
Finding Format
[SEC-XX] Title — [Severity] | Verdict: <exact> | Evidence: file:line (brief redacted proof)
Attack: entry -> control -> gap/bypass -> impact
Missing Fact: Verification that <X> would <upgrade/downgrade> to <verdict>. (or None)
Proposed Defense: [Low-risk | High-risk] Exact code/config change + regression test + verification command.
Residual: Remaining risk or None.
Clean-Pass Format (When Zero Actionable Findings Exist)
Result: No actionable findings in inspected scope.
Scope Inspected: List files/diffs checked and any Not verified blind spots (runtime config, network egress, unrun tests).
Refuted / Notes: Briefly list any checked suspicions cleared as Refuted (or None).
Confirmation Prompt & Compaction Handoff (End Every Audit With This)
Ask which finding IDs to apply (all, specific SEC-XX IDs, or none) and confirm exact target paths before making any edits (calling out any High-risk items explicitly).
Compaction handoff (for long sessions): End with a 1-line state summary carrying forward open SEC-XX IDs, approved target paths, and uninspected files so context survives auto-compact.
Execution & Write Hygiene (Post-Approval Only)
Preflight paths & report safety: Before writing any file or saved report (e.g., analysis_report.md), confirm the exact filename/extension with the user, verify the parent directory exists and is a directory (not a colliding file), and avoid overwriting existing files or temp-file collisions.
Fail fast: Stop immediately on write/permission/path errors instead of retrying in a loop; report the exact error and ask how to proceed.
Exit criteria & rollback: Consider a fix complete only after scoped tests/lint/typecheck pass and git diff confirms minimal unintended changes. Summarize edits and include a concise revert/rollback command.
Maintenance, Testing & Repo Hygiene
Smoke tests: Validate the skill against at least one vulnerable fixture, one fixed fixture, and one safe/false-positive fixture to confirm it emits Refuted when mitigated.
Runner compatibility: Keep SKILL.md concise and self-contained; push heavy examples/checklists into references/. Confirm YAML frontmatter keys match your target agent runner.
Upload hygiene: Keep scratch/test output (temp_test_files/, analysis_report.md, test_analysis.md) out of production commits unless explicitly intended as test fixtures.
============================================================
FILE: references/audit-and-threat-model.md
============================================================
Audit and Threat Modeling Guide

Use this reference when performing deep audits, threat models, or bug-hunting analysis that benefit from structured rigor.

Threat Modeling Workflow
Break the system down into actors, entry points, data stores, external services, and trust boundaries.
Map data flows across trust boundaries and note where authentication, authorization, validation, or sanitization happens.
Apply STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) to find realistic abuse cases rather than theoretical trivia.
Pay special attention to state transitions, multi-step workflows, race conditions, and cross-tenant or object-level access (IDOR).
Attack Paths and Chaining
A finding is strongest when it shows a step-by-step attack path: entry point -> attacker control -> validation/logic gap -> impact, documenting each stage explicitly.
Track standalone weaknesses that are not directly exploitable on their own as primitives, and note what second flaw or condition could chain with them.
Weight risk by realistic likelihood and impact together so low-probability edge cases do not drown out high-impact flaws.
Map missing external context (e.g., runtime config, deployment topology, ownership, reachability) directly to the appropriate verdict tier: Conditional / Needs External Fact when the exploit depends on unverified deployment details, Primitive when the weakness requires another flaw or condition to achieve impact, and avoid labeling as Confirmed if key facts are unverified.
Verdict Categories
Confirmed: Verified in the inspected code or config with a clear, end-to-end attack path and all required runtime, configuration, or ownership facts verified.
Conditional / Needs External Fact: Plausible path, but depends on unverified runtime config, deployment topology, or external behavior; the finding is only conditional until the missing context is confirmed.
Primitive: A real weakness or capability that needs another flaw, race, or condition to achieve clear impact; if the required external context is missing, the finding should be labeled Primitive rather than Confirmed.
Defense-in-Depth Note: A hardening improvement that reduces blast radius even if no direct exploit path is present.
Refuted: An initially suspected issue that turns out to be mitigated, unreachable, or safe in context.
Avoid Confusing Conditional with Confirmed: A finding labeled Conditional / Needs External Fact must reflect that key runtime, configuration, or ownership/reachability facts are unverified; do not label as Confirmed until those facts are verified in the deployment context.
Severity Matrix (Separate From Verdict Certainty)
Critical: Unauthenticated RCE, auth bypass, full DB/secret compromise, or broad cross-tenant takeover.
High: Authenticated privilege escalation, IDOR on sensitive data, SSRF to internal metadata/services, or stored XSS with account impact.
Medium: Limited information disclosure, missing CSRF/CORS controls with realistic conditions, or weak rate limiting on auth routes.
Low: Minor info leaks (stack/version hints), non-critical misconfigurations, or narrow edge-case bugs.
Info: Hardening opportunities (Defense-in-Depth Note) with no direct exploit path.
Few-Shot SEC-XX Examples (Good vs. Bad)
Good: Confirmed
[SEC-01] Hardcoded Secret Exposed in API Response — [Critical] | Verdict: Confirmed | Evidence: sample_server.js:8,31 (SECRET_KEY = '<REDACTED_SECRET>' returned in apiKey)
Attack: GET /api/user/1 -> unauthenticated caller -> hardcoded key returned in JSON -> full secret disclosure
Missing Fact: None
Proposed Defense: Load SECRET_KEY from process.env.SECRET_KEY (fail startup if missing; no fallback) and strip apiKey from API responses. Regression test: request /api/user/:id and assert apiKey is absent.
Residual: Rotate any previously exposed key in deployment secrets.
Good: Conditional / Needs External Fact
[SEC-02] Outbound Fetch Allows Arbitrary URL (SSRF) — [High] | Verdict: Conditional / Needs External Fact | Evidence: sample_server.js:19-20 (fetch(req.query.url))
Attack: GET /api/user/1?url=http://169.254.169.254/... -> attacker controls url -> no hostname allowlist -> server fetches internal target
Missing Fact: Verification that egress firewalling blocks private/link-local IPs would downgrade impact; confirming internal reachability upgrades to Confirmed.
Proposed Defense: Parse URL with new URL(), allow only https: and explicit allowedDomains, and block private IP ranges after DNS resolution.
Residual: DNS rebinding risk remains if egress isn't also restricted at the network layer.
Good: Refuted (Avoid Crying Wolf)
[SEC-03] Suspected SQL Injection on User Lookup — [Info] | Verdict: Refuted | Evidence: db/users.js:14 (db.query('SELECT id, name FROM users WHERE id = $1', [userId]))
Attack: GET /api/user/:id -> attacker controls userId -> parameterized placeholder $1 prevents SQL syntax injection -> no injection impact
Missing Fact: None
Proposed Defense: No code change required. Keep parameterized queries enforced via lint rules.
Residual: None
Bad (Do Not Write This)
"This might be vulnerable to SSRF or maybe confirmed depending on your setup." (Violates single primary verdict, omits file:line, hedges instead of naming the missing fact.)
"const SECRET_KEY = process.env.SECRET_KEY || 'fallback_key';" (Introduces a hardcoded fallback secret.)
============================================================
FILE: references/hardening-and-vibe-checks.md
============================================================
Hardening and Vibe-Check Patterns

Use this reference for practical defensive hardening and fast checks on MVP or AI-generated code.

Vibe-Code Vulnerability Fixes (Exact Remediation Patterns)
Broken Access Control / IDOR / BOLA: Derive the acting user from verified server session/JWT (req.user.id), never from req.params/req.body. Enforce ownership or tenant checks in every read, update, and delete query.
Client-Only Auth & Role Checks: Treat UI hiding and frontend role checks as UX only. Re-verify authentication and role/permission middleware on every protected backend route; fail closed.
Hardcoded Secrets & Fallback Defaults: Remove hardcoded keys and process.env.X || 'fallback' defaults. Fail startup if required secrets are missing, and keep server-only keys out of client bundles.
Mass Assignment & Unvalidated Inputs: Validate req.body, req.query, and req.params with strict schemas and explicitly pick allowed fields before ORM writes—never spread raw req.body.
Injection & Unsafe Sinks: Use parameterized queries, execFile/spawn with argument arrays (avoid exec string interpolation and eval/new Function), and canonicalize file paths against an allowed base directory.
SSRF & Open Redirects: Parse URLs with new URL(), enforce https: and explicit allowlists, validate resolved addresses against private/metadata ranges, and restrict redirects to safe internal/allowlisted targets.
Weak Auth, Sessions & CORS: Add rate limiting/lockout on auth endpoints, use timing-safe comparisons for secrets/HMACs, verify JWT algorithm/claims/expiry, set HttpOnly/Secure/SameSite cookie flags, and avoid wildcard CORS with credentials.
Payment, Order & Webhook Trust Bugs: Recalculate prices and totals from server/DB state, and verify webhook signatures on the raw body (with timing-safe checks and replay protection) before mutating state.
Exposed Debug/Admin Surfaces & Stack Traces: Remove or strictly gate /debug, /seed, and admin routes in production; return generic error responses and redact secrets/PII in logs.
Supply-Chain & AI/Tool Boundaries: Pin dependencies, resolve lockfile drift, review install scripts, and treat prompts, retrieved docs, and MCP/tool outputs as untrusted inputs.
Auth, Session & Crypto Quick Checks
Timing-safe comparisons: Use crypto.timingSafeEqual for comparing tokens, signatures, or secret digests.
JWT safety: Reject alg: none, pin allowed algorithms, verify exp/aud/iss, and never fall back to a default secret.
Session cookies: Set HttpOnly, Secure (in production), and SameSite=Lax or Strict.
Rate limiting & lockout: Enforce rate limits on login, password reset, OTP, and token-issuance endpoints.
Proxy, Webhook & Boundary Checks
Reverse-proxy headers: Do not trust forwarding headers unless proxy trust is explicitly configured for known hops.
Webhook signatures: Verify signatures against the raw request body before mutating state, with timing-safe comparison and timestamp checks.
Cross-file contracts: Keep client and server schemas aligned; never trust client-supplied role, isAdmin, price, or userId over server session state.
Node.js Supply-Chain & Manifest Hygiene
Lockfile drift: Check manifest vs. lockfile mismatches.
Unpinned sources: Flag git/tarball URLs or wildcard version ranges.
Install scripts: Review third-party preinstall/postinstall scripts before enabling automatic installs.
Core Hardening Practices
Enforce authentication and fail-closed authorization on every protected route and action.
Validate and canonicalize inputs at trust boundaries; avoid string-built queries, commands, and unvalidated file paths.
Apply least privilege to service accounts, API tokens, database roles, and filesystem or network access.
Minimize sensitive data collection and retention, redact secrets from logs and error responses, and keep dependencies patched.
Pair every security patch with a negative/regression test and confirm minimal unintended edits via git diff.
============================================================
FILE: LICENSE
============================================================

MIT License

Copyright (c) 2026 Ahmed Mahmoud

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of this software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of this software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

============================================================
