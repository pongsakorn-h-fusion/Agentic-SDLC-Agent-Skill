# Sales Support Documents (เอกสารประกอบการขาย) - pilot

ระบบจัดการเอกสารประกอบการขาย: master แบบประกัน, master ประเภทเอกสาร, เอกสารของแต่ละแบบประกัน (วันเริ่มต้น/สิ้นสุด, สถานะ, แท็ก, ไฟล์แนบ) และประวัติการทำรายการ

## Stack (fixed for this pilot)
- Node.js 24, Express 5, built-in `node:sqlite` (no ORM), `multer` for upload
- Frontend: static HTML + vanilla JS + Tailwind CDN in `public/`, UI text in Thai, font Sarabun
- Tests: built-in `node:test` + `fetch` against an app instance on a random port. `npm test` must run all tests.
- No other runtime dependencies without a reason written in the PR/summary.

## Non-negotiable rules
- Every permission check happens on the server (Express middleware). The UI may hide buttons, but the API must reject.
- Auth in the pilot is a stub: the user comes from headers `X-User` and `X-Role` (Admin | Editor | Viewer). Keep it in one middleware so it can be replaced by Entra ID later.
- Every create/update/delete/status change writes one row to `history_log` (action, detail, user, timestamp ISO-8601). `history_log` is append-only: block UPDATE and DELETE with SQLite triggers.
- Validate all input on the server. Use parameterized SQL only. Escape output in the UI (no raw `innerHTML` with user data).
- Uploads: allow pdf, png, jpg only, max 10 MB, store with a generated filename outside `public/`.
- Do not log personal data beyond user name.
- The HTML prototype in `docs/prototype/` is the UI reference for layout and fields only. Do not copy its code structure (it keeps all state in JS variables and has no server).
