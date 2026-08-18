---
name: security-audit
description: Audit a repository, pull request, or local diff for plausible security vulnerabilities, secrets, unsafe dependencies, authorization flaws, injection paths, data exposure, and risky configuration. Use for pre-release security checks, incident-driven audits, or security review of code changes.
---

# Security Audit

Perform a scoped security review and separate confirmed evidence from hypotheses. Follow the repository's security policy and never access systems outside the requested scope.

## Workflow

1. Define scope and threat model: assets, trust boundaries, entry points, sensitive data, deployment environment, attacker capability, and excluded paths.
2. Read local security guidance and inspect authentication, authorization, input handling, serialization, file/network access, secrets configuration, logging, and dependency manifests.
3. Review the diff or relevant modules. Trace untrusted data to dangerous sinks such as SQL, shell, templates, HTML, redirects, deserializers, and outbound requests.
4. Check common failure modes: broken access control, injection, SSRF, path traversal, unsafe file upload, insecure defaults, credential leakage, weak cryptography, replay, race conditions, and missing rate limits.
5. Audit dependency and configuration changes. Use available lockfiles and scanners; distinguish scanner output from manually validated findings.
6. Validate high-confidence findings with a minimal non-destructive reproduction when safe. Do not exploit production or exfiltrate data.

## Safety Rules

- Do not print, copy, or commit secret values. Redact tokens and personal data in all output.
- Do not run destructive payloads, privilege escalation, persistence, or denial-of-service tests.
- Do not downgrade severity because a scanner is noisy; explain exploitability and evidence.
- If a required scanner or dependency database is unavailable, state that limitation instead of inferring a clean result.

## Output

Return:

1. Scope and threat model.
2. Findings ordered by severity (`critical`, `high`, `medium`, `low`, `informational`), each with location, attack path, evidence, impact, and remediation.
3. Checks and commands run, including tool versions when relevant.
4. Residual risk and prioritized hardening plan.
