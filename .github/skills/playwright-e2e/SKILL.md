---
name: playwright-e2e
description: Write and run browser end-to-end tests with @playwright/test for UI acceptance criteria (tabs, modals, row selection, status badges, role-based buttons). Use when acceptance criteria need a real browser.
---
Setup (dev dependency only, use the installed Google Chrome, do not download browsers):
- `npm install --save-dev @playwright/test`
- `playwright.config.js`: `testDir: 'e2e'`, `use: { channel: 'chrome', baseURL: 'http://127.0.0.1:3101', headless: true }`, `webServer: { command: 'node server.js', url: 'http://127.0.0.1:3101', env: { PORT: '3101', DB_PATH: <fresh temp sqlite path per run> }, reuseExistingServer: false }`, `workers: 1`.
- Add script `"test:e2e": "playwright test"`. Keep `npm test` (node:test) unchanged and make sure `node --test` does not pick up files in `e2e/`.

Writing tests:
- One test per acceptance criterion or tight group; put the AC IDs in the test title, e.g. `AC-04.1 toggle status requires a selected row`.
- Log in through the real sign-in screen or login modal of the pilot (user name, role, and department if the project has one), not by setting storage directly.
- Prefer `getByRole`, `getByLabel`, `getByText` with the Thai labels from the UI.
- Cover at least: sign-in as each role, a role without write permission sees no write actions and the API rejects them, create and edit through the main form or modal, required-field errors, the history screen shows each action.
- Also cover what the project has, for example: approval flow (approve, return with reason, approved record is read-only, override requires Remark), calculated values shown after input (grade/level), department-level user cannot see another department's record, upload and delete of an attachment, search and status toggle.
- Each test must be independent (create its own data with unique codes).

Run `npx playwright test --reporter=list` and report pass/fail per AC.
