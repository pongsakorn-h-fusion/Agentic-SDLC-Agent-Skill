<!-- Source: OWASP ASVS v5.0.0 (tag v5.0.0_release, 2025-05-30), https://github.com/OWASP/ASVS, CC BY-SA 4.0. Requirement text shortened; IDs and levels unchanged. Selected for a Node.js + Express + SQLite web app with a header auth stub. -->

# ASVS v5.0.0 checklist for agent pilots

Cite every result as `v5.0.0-<chapter>.<section>.<req>`, for example `v5.0.0-8.2.2`. Target level is decided by the customer; check L1 and L2, and L3 only where listed.

Result values: `pass`, `fail`, `partial`, `N/A-stub` (depends on real SSO/session that the pilot replaces with the `X-User` / `X-Role` stub; must be re-checked after SSO), `N/A` (feature not present; say why).

Read the code for every row. Give evidence as `file:line` or the HTTP response you saw (`curl -i`).

## Code checks

| ASVS ID | L | Check | How to verify here |
|---|---|---|---|
| 1.2.1 | 1 | Output encoded for its context (HTML, attribute, JS) | `public/`: no `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write` with server or user data; use `textContent` |
| 1.2.3 | 1 | JSON / JS built without string concatenation | responses use `res.json()`; no JSON built by template strings |
| 1.2.4 | 1 | Parameterized queries | every `prepare()` uses `?` placeholders; identifiers come from fixed lists only |
| 1.2.5 | 1 | No OS command injection | no `child_process` with request data |
| 1.3.2 | 1 | No `eval()` / `new Function()` / string `setTimeout` | grep server and `public/` |
| 1.3.6 | 2 | No SSRF | server makes no outbound request from user input, or uses an allowlist |
| 2.2.1 | 1 | Input validated against allowlists, patterns and ranges | every body/query field has type, length and allowed values checked on the server |
| 2.2.2 | 1 | Validation at the server, not only in the UI | send an invalid request with `curl`, expect 400 |
| 2.3.1 | 1 | Business flow steps in order, none skipped | status changes follow the state table; a skipped transition returns 409 |
| 2.3.3 | 2 | Business operation is one transaction | change and its history row commit or roll back together |
| 2.4.1 | 2 | Anti-automation / rate limit on functions | limiter on API routes, stricter on writes and uploads |
| 3.2.1 | 1 | Responses cannot be rendered in the wrong context | API returns `application/json`; downloads send `Content-Disposition: attachment` and `nosniff` |
| 3.2.2 | 1 | Text rendered as text | `textContent` / `createTextNode` for API values |
| 3.4.1 | 1 | `Strict-Transport-Security` max-age >= 1 year | if TLS ends at a proxy outside the repo, mark `partial` and say where it must be set |
| 3.4.2 | 1 | CORS `Access-Control-Allow-Origin` fixed or allowlisted | no `*` with credentials; no reflected Origin |
| 3.4.3 | 2 | `Content-Security-Policy` present | at least `default-src 'self'`, `object-src 'none'`, `base-uri 'none'` |
| 3.4.4 | 2 | `X-Content-Type-Options: nosniff` on all responses | `curl -i` on `/`, an API route and a download |
| 3.4.5 | 2 | `Referrer-Policy` set | e.g. `strict-origin-when-cross-origin` or `no-referrer` |
| 3.4.6 | 2 | CSP `frame-ancestors` set | `frame-ancestors 'none'` or `'self'` |
| 3.5.1 | 1 | Cross-origin requests to sensitive functions rejected | with custom auth headers the browser preflights; check no permissive CORS; after SSO with cookies, need CSRF token or Origin check |
| 3.5.3 | 1 | Sensitive actions do not use GET | no state change on GET routes |
| 3.6.1 | 3 | External JS/CSS only with SRI or self-hosted | CDN `<script>` / `<link>` without `integrity` is a finding |
| 4.1.1 | 1 | `Content-Type` matches body and has `charset` | `curl -i`: `application/json; charset=utf-8`, `text/html; charset=utf-8` |
| 5.2.1 | 1 | Upload size limited | multer / body limit (only where upload exists) |
| 5.2.2 | 1 | Upload extension and content checked | extension allowlist + magic bytes |
| 5.3.1 | 1 | Uploaded files not executable, not under `public/` | storage path outside static root |
| 5.3.2 | 1 | File paths built from generated names, not user filenames | UUID names + path containment check |
| 5.4.1 | 2 | Download sets `Content-Disposition` with a safe filename | |
| 6.x | 1-2 | Authentication (SSO / LDAPS, FR-ACC-01) | `N/A-stub`; list as open item for go-live |
| 7.2.1 | 1 | Session/identity verified by a trusted backend | the header stub fails this by design: report once as `N/A-stub`, severity High if the app is reachable by others |
| 7.3.1 | 2 | Inactivity timeout (BRD NFR-SEC-03: 5 minutes) | `N/A-stub` until sessions exist |
| 7.4.1 | 1 | Logout invalidates the session | `N/A-stub` until sessions exist |
| 8.2.1 | 1 | Function-level access checked on the server | every write route passes through the permission check |
| 8.2.2 | 1 | Record-level access (IDOR) checked | another department's record: 404 read / 403 write |
| 8.2.3 | 2 | Field-level access checked | fields a role may not change (grade, level, status, owner, department, locked fields after approval) are ignored or rejected |
| 8.3.1 | 1 | Authorization at a trusted layer | the UI hiding a button is not the control; API rejects |
| 12.2.1 | 1 | TLS 1.2+ for all client connections (NFR-SEC-01) | local pilot uses HTTP: `N/A-stub`, list for deployment |
| 13.4.1 | 1 | No `.git` or source metadata served | static root does not include repo root |
| 13.4.2 | 2 | Debug mode off | no stack traces, `NODE_ENV=production` path exists |
| 13.4.5 | 2 | No internal docs or monitoring endpoints exposed | no open `/debug`, `/admin` without check, API docs |
| 13.4.6 | 3 | No backend version disclosure | `X-Powered-By: Express` present is a finding (`app.disable('x-powered-by')`) |
| 14.2.1 | 1 | No sensitive data in URL or query string | identity, tokens, personal data not in query params |
| 14.3.2 | 2 | `Cache-Control: no-store` on responses with personal or business data | API responses |
| 15.2.1 | 1 | No dependency past its fix deadline | `npm audit`; report High/Critical as fail |
| 15.3.1 | 1 | API returns only the fields the caller needs | no `SELECT *` sent straight to the client; no internal columns |
| 15.3.3 | 2 | Mass assignment blocked | each route copies only allowlisted fields from `req.body` |
| 15.3.5 | 2 | Strict types and equality | `===`; numbers parsed and checked; arrays/objects rejected where a string is expected |
| 15.3.6 | 2 | No prototype pollution | no merge of `req.body` into objects; reject `__proto__`, `constructor` keys |
| 15.3.7 | 2 | HTTP parameter pollution handled | repeated query params (`?a=1&a=2`) do not bypass checks |
| 16.2.1 | 2 | Log entries have when, where, who, what | history rows: timestamp, action, record ID, user |
| 16.2.2 | 2 | Timestamps UTC or with offset | `toISOString()` (Z) or explicit offset |
| 16.2.5 | 2 | Sensitive data logged per protection level (PDPA) | no free text or personal data beyond user name unless the BRD allows it |
| 16.3.2 | 2 | Failed authorization logged | 401/403 produce a security log entry (without personal data) |
| 16.3.3 | 2 | Bypass attempts logged | rejected validation / business-rule violations logged |
| 16.4.1 | 2 | Log injection prevented | control characters / newlines stripped or encoded |
| 16.4.2 | 2 | Logs cannot be changed | triggers block UPDATE and DELETE on history |
| 16.5.1 | 2 | Generic error message to the client | no stack trace, SQL or path in error body |
| 16.5.3 | 2 | Fails closed | exception in validation or permission check never continues the write |

## Documentation checks (report as open items, not code findings)

| ASVS ID | L | Needs | Where it lives |
|---|---|---|---|
| 2.1.1 | 1 | Input validation rules per field | BRD field tables / spec |
| 5.1.1 | 2 | Allowed file types and sizes per upload | spec |
| 8.1.1 | 1 | Function and data access rules | `role-matrix.csv` (RCSA) / spec roles (sales-doc) |
| 14.1.1 | 2 | Sensitive data identified and classified | BRD NFR-PDP-01 covers only name and email |
| 15.1.1 | 1 | Remediation time frames for vulnerable components | not defined; ask the customer |
| 15.1.2 | 2 | SBOM / component inventory | `package-lock.json` only |
| 16.1.1 | 2 | Log inventory (what, where, who can read) | not defined |
