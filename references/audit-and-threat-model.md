# Audit and Threat Modeling Guide

Use this reference when performing deep audits, threat models, or bug-hunting analysis that benefit from structured rigor.

## Threat Modeling Workflow

* Break the system down into actors, entry points, data stores, external services, and trust boundaries.
* Map data flows across trust boundaries and note where authentication, authorization, validation, or sanitization happens.
* Apply STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) to find realistic abuse cases rather than theoretical trivia.
* Pay special attention to state transitions, multi-step workflows, race conditions, and cross-tenant or object-level access (IDOR).

## Attack Paths and Chaining

* A finding is strongest when it shows a step‑by‑step attack path: entry point → attacker control → validation/logic gap → impact, documenting each stage explicitly.

* Track standalone weaknesses that are not directly exploitable on their own as primitives, and note what second flaw or condition could chain with them.

* Weight risk by realistic likelihood and impact together so low‑probability edge cases do not drown out high‑impact flaws.

* Map missing external context (e.g., runtime config, deployment topology, ownership, reachability) directly to the appropriate verdict tier: Conditional / Needs External Fact when the exploit depends on unverified deployment details, Primitive when the weakness requires another flaw or condition to achieve impact, and avoid labeling as Confirmed if key facts are unverified.

## Verdict Categories

* **Confirmed:** Verified in the inspected code or config with a clear, end‑to‑end attack path and all required runtime, configuration, or ownership facts verified.

* **Conditional / Needs External Fact:** Plausible path, but depends on unverified runtime config, deployment topology, or external behavior; the finding is only conditional until the missing context is confirmed.

* **Primitive:** A real weakness or capability that needs another flaw, race, or condition to achieve clear impact; if the required external context is missing, the finding should be labeled Primitive rather than Confirmed.

* **Defense-in-Depth Note:** A hardening improvement that reduces blast radius even if no direct exploit path is present.

* **Refuted:** An initially suspected issue that turns out to be mitigated, unreachable, or safe in context.

* **Avoid Confusing Conditional with Confirmed:** A finding labeled Conditional / Needs External Fact must reflect that key runtime, configuration, or ownership/reachability facts are unverified; do not label as Confirmed until those facts are verified in the deployment context.