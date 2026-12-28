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
