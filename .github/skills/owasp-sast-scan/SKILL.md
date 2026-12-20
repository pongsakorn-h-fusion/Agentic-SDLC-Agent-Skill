---
name: owasp-sast-scan
description: Run local SAST (Semgrep OWASP rulesets, ESLint security plugin, npm audit) on a Node.js app, triage every finding against the code, map it to OWASP Top 10 2025 and OWASP ASVS v5.0.0, and run the ASVS L1/L2 checklist. Use for OWASP, ASVS or SAST security scans.
---
Run these from the repository root. Do not install anything globally.

1. Semgrep (runs through uvx, no global install, no account needed):
   `uvx semgrep scan --metrics=off --config p/owasp-top-ten --config p/javascript --config p/nodejsscan --json --output reports/semgrep.json app.js server.js db public`
2. ESLint with eslint-plugin-security (dev dependencies only):
   `npm install --save-dev eslint @eslint/js eslint-plugin-security globals`, then create `eslint.config.mjs` that applies `security.configs.recommended` to `**/*.js` (browser globals for `public/`, node globals elsewhere, ignore `node_modules/` and `test/`) and run `npx eslint -f json -o reports/eslint.json .` (a non-zero exit code is fine).
3. Dependencies: `npm audit --json > reports/npm-audit.json` (a non-zero exit code is fine).

Triage every finding by reading the code at file:line:
- TRUE POSITIVE: exploitable or a real weakness here. FALSE POSITIVE: explain why in one line (e.g. value is a generated UUID, input is already validated at file:line).
- Map each finding to OWASP Top 10 2025 (A01 Broken Access Control ... A10 Mishandling of Exceptional Conditions). Use references/security-and-owasp.md for categories and anti-pattern IDs (e.g. AP3, H1).
- Map each finding to the closest ASVS v5.0.0 requirement from references/asvs-v5-checklist.md, written as `v5.0.0-x.y.z`.
- Severity: High / Medium / Low.

Also check the anti-patterns that scanners miss, using references/security-and-owasp.md: security headers (H1-H7), `X-Powered-By` and helmet (EX1), request body size (AP6), rate limiting (AP1), error responses (S6), security events not logged (L1), log content (L2), log injection (L4), mass assignment (AZ4), prototype pollution (FE4), CSRF (FE7).

Then go through every row of references/asvs-v5-checklist.md. Check response headers with `curl -i` against a running instance (`/`, one API route, one error) instead of only reading code. Use `N/A-stub` for authentication, session and TLS rows that depend on the header auth stub; do not mark them pass.

Write `reports/owasp-sast-report.md`:
1. Tool table: tool, ruleset/version, number of raw findings.
2. Findings table: ID, tool, OWASP 2025 category, ASVS ID, file:line, severity, TRUE/FALSE POSITIVE, reason, fix.
3. Manual anti-pattern checks table: anti-pattern ID, result (pass/fail), evidence file:line.
4. ASVS v5.0.0 checks table: ASVS ID, level, result (pass / fail / partial / N/A-stub / N/A), evidence file:line or HTTP response. Every row of the checklist appears once.
5. ASVS documentation gaps: the rows from the documentation section that are not met, as open items for the customer.
6. Summary line: count of L1 and L2 rows by result. Do not write that the app "passes ASVS"; the target level is decided by the customer.
7. Verdict line: PASS (no true-positive High) or FAIL.
