# Hardening and Vibe-Check Patterns

Use this reference for practical defensive hardening and fast checks on MVP or AI-generated code.

## High-Frequency AI and MVP Pitfalls

* **Missing server-side authorization:** Relying on UI hiding, client roles, or missing ownership or tenant checks on read, update, and delete routes.
* **Secret and config leaks:** Hardcoding credentials or API keys, logging tokens or secrets, or exposing server-only secrets in client bundles or public env vars.
* **Insecure defaults:** Wildcard CORS with credentials, permissive auth or session settings, debug modes left on, or overly broad IAM or file permissions.
* **Unvalidated inputs and injection:** Passing raw user input into SQL, shell commands, HTML or templates, file paths, or SSRF-prone outbound requests.
* **Untrusted AI and tool boundaries:** Treating prompt content, retrieved documents, MCP tool responses, or model outputs as trusted commands or bypassing permission checks for agents.

## Core Hardening Practices

* Enforce authentication and fail-closed authorization on every protected route and action.
* Validate and canonicalize inputs at trust boundaries; avoid string-built queries, commands, and unvalidated file paths.
* Apply least privilege to service accounts, API tokens, database roles, and filesystem or network access.
* Minimize sensitive data collection and retention, redact secrets from logs and error responses, and keep dependencies patched.
