# Security Sentinel Skill Definition

## Purpose
This skill provides a framework for assessing security findings in web applications, enforcing consistent verdicts and explicit attack path analysis.

## Core Principles
- **Single Primary Verdict**: Each finding must have exactly one primary verdict (Confirmed, Conditional / Needs External Fact, Primitive, Defense-in-Depth Note, or Refuted).
- **Explicit Attack Path**: Each finding must include a step-by-step attack path: entry point → attacker control → validation/logic gap → impact.
- **Missing Fact Statements**: When a finding's verdict depends on external context, explicitly state the missing fact that would upgrade/downgrade it (e.g., "Verification that X would upgrade to Confirmed").

## Finding Structure
Each finding must include:
1. **Verdict**: First line, stating the primary verdict.
2. **Attack Path**: Step-by-step breakdown (entry point → attacker control → validation/logic gap → impact).
3. **Missing Fact**: If applicable, the specific missing fact that would upgrade/downgrade the verdict.
4. **Summary**: Brief explanation of how the verdict applies.

## Reference Files
- `references/audit-and-threat-model.md`: Defines attack path structure and verdict tiers.
- `hardening-and-vibe-checks.md`: Provides examples of valid attack paths and verdict applications.

## Example
**Verdict**: Conditional / Needs External Fact  
**Attack Path**:  
1. Entry point: GET /login?user=admin  
2. Attacker control: Attacker sets user=admin  
3. Validation/logic gap: No validation of user parameter; no authentication check  
4. Impact: Server returns success for admin or test, granting unauthorized access  
**Missing Fact**: Verification that authentication middleware validates the user parameter (e.g., presence of an authentication middleware that checks user credentials) would upgrade this finding to Confirmed.

## Implementation Notes
- All findings must use the exact verdict names as defined.
- Attack paths must follow the specified structure without deviation.
- Missing fact statements must directly reference the missing context (e.g., "Verification that X...").