---
name: security-sentinel
description: >
  End-to-end offensive + defensive security review (Node.js/Express and web stacks).
  Finds entry-point backdoors, exploit chains, bypasses, and fixable defenses with
  calibrated verdicts, strict read-only approval gates, safe file writes, and
  redaction; skip for unrelated UI/copy tasks.
---

# Security Sentinel

## Operating Rules & Permission Boundaries
- **Default load:** Read this file only. Load `references/audit-and-threat-model.md` for deep threat models, chaining, and `SEC-XX` verdict examples; load `references/hardening-and-vibe-checks.md` for MVP/AI-code fixes and hardening patterns.
- **Host overrides prose:** CLI/host permission flags and sandboxes override skill instructions. Prefer read-only/plan mode during inspection; never fight auto-mode limits.
- **Approval gate (hard stop):** Do **not** edit, overwrite, create, or delete any file—or run mutating commands—until the user explicitly approves. Present findings, exact proposed diffs, and target paths first.
- **Side-effect tiering:** Classify proposed changes before asking for approval:
  - **Low-risk:** Docs, comments, non-functional cleanup, or adding isolated tests.
  - **High-risk (require explicit line-item approval):** Auth/middleware rewrites, access-control changes, DB migrations, dependency bumps, or secret/key rotation.
- **Secret & PII redaction:** Never print or write real tokens, API keys, passwords, `.env` values, session cookies, private keys, or PII. Mask to placeholders (e.g., `<REDACTED_SECRET>`).
- **Anti-fabrication rule:** Never invent or guess CVE IDs, advisory numbers, package versions, `npm audit` findings, or test/command outputs. Only cite identifiers and results actually observed in tool output or inspected files; otherwise state `Not verified`.
- **Bounded scope & output caps:** Default to changed files/diffs unless a full audit is requested; otherwise target entry points, auth/middleware, sinks, configs, and manifests. Summarize instead of quoting full files. If findings are numerous, group repeats, detail top items, and state remaining counts.

## Attack + Defense Loop (Read-Only Until Approved)
1. **Surface & Boundaries:** Map routes/inputs, trust zones, auth/session guards, sinks (DB, exec, fs, net, crypto, AI/MCP), env/config, and lockfiles. Check manifest vs. lockfile mismatches, unpinned git/tarball URLs, and risky `postinstall` scripts.
2. **Entry-Gate Scan:** Flag any single line that lets attackers in—auth bypasses, debug/backdoor routes, hardcoded tokens/keys, `rejectUnauthorized: false`, wildcard CORS with credentials, or exposed admin/internal listeners—and draft its removal/gate.
3. **Offensive Pass (Break It):** Trace `source -> transforms/guards -> sink` across single and cross-file contracts:
   - Injection (SQL, cmd, template, path/archive traversal, SSRF), IDOR/BOLA, mass assignment, deserialization, race/TOCTOU, prompt/tool injection.
   - Auth/session/crypto: timing-safe comparisons, JWT alg/claims/expiry, rate-limiting/lockout on auth routes, `HttpOnly`/`Secure`/`SameSite` cookie flags.
   - Boundaries: client vs. server field/type mismatches, reverse-proxy spoofing (`X-Forwarded-For`, `X-Original-URL`), webhook signature verification order.
4. **False-Positive & Reachability Guards:** Exclude/downgrade client-only checks vs. server guards, tests/mocks/dead routes, build-time vs. runtime envs, and framework auto-escaping/ORM parameterization. Deduplicate overlaps and link secondary causes.
5. **Verdict, ID & Severity:** Assign a stable ID (`SEC-01`, `SEC-02`, ...), one primary verdict (certainty), and one severity (`Critical` | `High` | `Medium` | `Low` | `Info`). Never claim `Confirmed` without code/config proof; mark blind layers `Not verified`. On re-runs, skip already-remediated IDs unless regressions appear.
6. **Defensive Plan (Awaiting Approval):** Draft the smallest complete fix—remove/gate backdoors, apply vibe-code fixes (fail-closed server auth/ownership, explicit field allowlists instead of raw `req.body`, server-side price/total lookup, parameterized queries/`execFile`/path checks, raw-body webhook verification, no hardcoded secrets/fallbacks or client-exposed keys, safe cookies/CORS, stripped debug routes, pinned deps), plus a negative/regression test and check command.
7. **Residual Boundary:** Separate what can be patched now from what requires external facts, infra/runtime changes, or architectural redesign.

## Verdicts (One Primary per Finding)
- **Confirmed** | **Conditional / Needs External Fact** | **Primitive** | **Defense-in-Depth Note** | **Refuted**

## Finding Format
- **`[SEC-XX]` Title — [Severity] | Verdict:** `<exact>` | **Evidence:** `file:line` (brief redacted proof)
- **Attack:** `entry -> control -> gap/bypass -> impact`
- **Missing Fact:** `Verification that <X> would <upgrade/downgrade> to <verdict>.` (or `None`)
- **Proposed Defense:** `[Low-risk | High-risk]` Exact code/config change + regression test + verification command.
- **Residual:** Remaining risk or `None`.

## Clean-Pass Format (When Zero Actionable Findings Exist)
- **Result:** `No actionable findings in inspected scope.`
- **Scope Inspected:** List files/diffs checked and any `Not verified` blind spots (runtime config, network egress, unrun tests).
- **Refuted / Notes:** Briefly list any checked suspicions cleared as `Refuted` (or `None`).

## Confirmation Prompt & Compaction Handoff (End Every Audit With This)
- Ask which finding IDs to apply (`all`, specific `SEC-XX` IDs, or `none`) and confirm exact target paths before making any edits (calling out any **High-risk** items explicitly).
- **Compaction handoff (for long sessions):** End with a 1-line state summary carrying forward open `SEC-XX` IDs, approved target paths, and uninspected files so context survives auto-compact.

## Execution & Write Hygiene (Post-Approval Only)
- **Preflight paths & report safety:** Before writing any file or saved report (e.g., `analysis_report.md`), confirm the exact filename/extension with the user, verify the parent directory exists and is a directory (not a colliding file), and avoid overwriting existing files or temp-file collisions.
- **Fail fast:** Stop immediately on write/permission/path errors instead of retrying in a loop; report the exact error and ask how to proceed.
- **Exit criteria & rollback:** Consider a fix complete only after scoped tests/lint/typecheck pass and `git diff` confirms minimal unintended changes. Summarize edits and include a concise revert/rollback command.

## Maintenance, Testing & Repo Hygiene
- **Smoke tests:** Validate the skill against at least one vulnerable fixture, one fixed fixture, and one safe/false-positive fixture to confirm it emits `Refuted` when mitigated.
- **Runner compatibility:** Keep `SKILL.md` concise and self-contained; push heavy examples/checklists into `references/`. Confirm YAML frontmatter keys match your target agent runner.
- **Upload hygiene:** Keep scratch/test output (`temp_test_files/`, `analysis_report.md`, `test_analysis.md`) out of production commits unless explicitly intended as test fixtures.
