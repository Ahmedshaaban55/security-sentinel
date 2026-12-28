# Hardening and Vibe-Check Patterns

Use this reference for practical defensive hardening and fast checks on MVP or AI-generated code.

## Vibe-Code Vulnerability Fixes (Exact Remediation Patterns)

* **Broken Access Control / IDOR / BOLA:** Derive the acting user from verified server session/JWT (`req.user.id`), never from `req.params`/`req.body`. Enforce ownership or tenant checks in every read, update, and delete query.
* **Client-Only Auth & Role Checks:** Treat UI hiding and frontend role checks as UX only. Re-verify authentication and role/permission middleware on every protected backend route; fail closed.
* **Hardcoded Secrets & Fallback Defaults:** Remove hardcoded keys and `process.env.X || 'fallback'` defaults. Fail startup if required secrets are missing, and keep server-only keys out of client bundles.
* **Mass Assignment & Unvalidated Inputs:** Validate `req.body`, `req.query`, and `req.params` with strict schemas and explicitly pick allowed fields before ORM writes—never spread raw `req.body`.
* **Injection & Unsafe Sinks:** Use parameterized queries, `execFile`/`spawn` with argument arrays (avoid `exec` string interpolation and `eval`/`new Function`), and canonicalize file paths against an allowed base directory.
* **SSRF & Open Redirects:** Parse URLs with `new URL()`, enforce `https:` and explicit allowlists, validate resolved addresses against private/metadata ranges, and restrict redirects to safe internal/allowlisted targets.
* **Weak Auth, Sessions & CORS:** Add rate limiting/lockout on auth endpoints, use timing-safe comparisons for secrets/HMACs, verify JWT algorithm/claims/expiry, set `HttpOnly`/`Secure`/`SameSite` cookie flags, and avoid wildcard CORS with credentials.
* **Payment, Order & Webhook Trust Bugs:** Recalculate prices and totals from server/DB state, and verify webhook signatures on the raw body (with timing-safe checks and replay protection) before mutating state.
* **Exposed Debug/Admin Surfaces & Stack Traces:** Remove or strictly gate `/debug`, `/seed`, and admin routes in production; return generic error responses and redact secrets/PII in logs.
* **Supply-Chain & AI/Tool Boundaries:** Pin dependencies, resolve lockfile drift, review install scripts, and treat prompts, retrieved docs, and MCP/tool outputs as untrusted inputs.

## Auth, Session & Crypto Quick Checks

* **Timing-safe comparisons:** Use `crypto.timingSafeEqual` for comparing tokens, signatures, or secret digests.
* **JWT safety:** Reject `alg: none`, pin allowed algorithms, verify `exp`/`aud`/`iss`, and never fall back to a default secret.
* **Session cookies:** Set `HttpOnly`, `Secure` (in production), and `SameSite=Lax` or `Strict`.
* **Rate limiting & lockout:** Enforce rate limits on login, password reset, OTP, and token-issuance endpoints.

## Proxy, Webhook & Boundary Checks

* **Reverse-proxy headers:** Do not trust forwarding headers unless proxy trust is explicitly configured for known hops.
* **Webhook signatures:** Verify signatures against the raw request body before mutating state, with timing-safe comparison and timestamp checks.
* **Cross-file contracts:** Keep client and server schemas aligned; never trust client-supplied `role`, `isAdmin`, `price`, or `userId` over server session state.

## Node.js Supply-Chain & Manifest Hygiene

* **Lockfile drift:** Check manifest vs. lockfile mismatches.
* **Unpinned sources:** Flag git/tarball URLs or wildcard version ranges.
* **Install scripts:** Review third-party `preinstall`/`postinstall` scripts before enabling automatic installs.

## Core Hardening Practices

* Enforce authentication and fail-closed authorization on every protected route and action.
* Validate and canonicalize inputs at trust boundaries; avoid string-built queries, commands, and unvalidated file paths.
* Apply least privilege to service accounts, API tokens, database roles, and filesystem or network access.
* Minimize sensitive data collection and retention, redact secrets from logs and error responses, and keep dependencies patched.
* Pair every security patch with a negative/regression test and confirm minimal unintended edits via `git diff`.
