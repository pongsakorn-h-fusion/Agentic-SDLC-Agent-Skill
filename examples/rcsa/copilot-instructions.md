# Risk Register & RCSA (pilot)

ระบบทะเบียนความเสี่ยงและ RCSA ตาม BRD ใน `docs/brd/RCSA_Risk_Register_BRD_v0.1.md` (ภาพหน้าจออยู่ใน `docs/brd/media/`)

## Pilot scope (module Risk Register + approval)
- In scope: 6.1 roles and department scoping (sign-in is a stub), 6.2 Tab 1 Risk details, Tab 2 Inherent and Tab 4 Residual assessment with grade/level, 6.4 risk approval (FR-WF-01..03), Admin Override (FR-OVR-01..02), Change history (FR-AUD-01..02, change history part only).
- Out of scope: real SSO/LDAPS, user management UI, Tab 3 controls, Tab 5 response, Tab 6 KRI, cycle review, dashboard, reports, import/export. Submit validation covers only the in-scope tabs.

## Stack (fixed for this pilot)
- Node.js 24, Express 5, built-in `node:sqlite` (no ORM)
- Frontend: static HTML + vanilla JS + Tailwind CDN in `public/`, UI text in Thai, font Sarabun
- Tests: built-in `node:test` + `fetch` against an app instance on a random port. `npm test` must run all tests.
- No other runtime dependencies without a reason written in the summary.

## Non-negotiable rules
- Every permission check happens on the server (FR-ACC-07). The UI may hide buttons, but the API must reject. Use the `rbac-role-matrix` skill.
- Auth is a stub: headers `X-User`, `X-Role` (Administrator | RiskManager | DepartmentHead | RiskChampion | RiskOwner) and `X-Dept` (department code). Keep it in one middleware so it can be replaced by SSO later.
- Department-level roles see and change only risks of their own department; Administrator and Risk Manager see all (FR-ACC-04).
- Every create, update, submit, approve, return, reopen and admin override writes one row to `change_history`. It is append-only: block UPDATE and DELETE with SQLite triggers (FR-AUD-02).
- Grade and level are calculated on the server only, from a lookup table, never trusted from the client. Use the `risk-matrix-grading` skill.
- Status changes follow the `maker-checker-workflow` skill.
- Validate all input on the server. Parameterized SQL only. No raw `innerHTML` with user data.
- Seed data is mock only (no real staff names or risks). Do not log personal data beyond user name.
- Business rule documents BR-xxx are not in the repo. Never invent a BR rule: write it as an open question or follow the decisions recorded in the spec.
