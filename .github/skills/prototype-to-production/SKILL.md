---
name: prototype-to-production
description: Rebuild a screen from an HTML/Tailwind prototype as production code (API + DB + UI). Use when implementing features whose UI reference is in docs/prototype/.
---
1. Read the prototype and list screens, fields, buttons and validations. Match labels (Thai) and field order.
2. Model data in SQLite tables, not JS arrays. Mock data from the prototype goes to `db/seed.js` only.
3. Every action in the prototype (save, delete, toggle status, search) becomes a REST endpoint with server-side validation and role check.
4. Replace prototype `innerHTML` string building with `textContent` / DOM APIs for user data.
5. Prototype alert/confirm modals stay, but the server is the source of truth for errors (return 400 with a Thai message).
6. Keep a mapping table in `docs/prototype-mapping.md`: prototype function -> endpoint -> UI file.
