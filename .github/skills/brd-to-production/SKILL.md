---
name: brd-to-production
description: Build API + DB + UI for a BRD module from its field tables and screen mockups. Use when implementing features whose spec comes from docs/brd/.
---
1. Read the spec, then the BRD field tables (No., Field Name, To Be) for each screen. Match Thai labels, field order, required rules and read-only fields.
2. Use the screen images in `docs/brd/media/` only as layout reference (tabs, buttons, badges). The BRD notes the prototype checked permissions on screen only; never copy that.
3. Model data in SQLite tables. Master data (departments, OIC categories, risk sources, likelihood/impact types and criteria) goes into tables seeded by `db/seed.js` with mock values.
4. Every action (save draft, submit, approve, return, reopen, admin override) is a REST endpoint with server-side validation, role check and a change_history row in the same transaction.
5. Return 400/403/409 with a Thai message; the UI shows the server message.
6. Keep `docs/brd-mapping.md`: FR ID -> endpoint -> UI file.
