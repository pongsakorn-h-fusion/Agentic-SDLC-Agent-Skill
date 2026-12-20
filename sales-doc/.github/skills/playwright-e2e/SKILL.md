---
name: playwright-e2e
description: Write and run browser end-to-end tests with @playwright/test for UI acceptance criteria (modals, row selection, tabs, role-based buttons). Use when acceptance criteria need a real browser.
---
Setup (dev dependency only, use the installed Google Chrome, do not download browsers):
- `npm install --save-dev @playwright/test`
- `playwright.config.js`: `testDir: 'e2e'`, `use: { channel: 'chrome', baseURL: 'http://127.0.0.1:3101', headless: true }`, `webServer: { command: 'node server.js', url: 'http://127.0.0.1:3101', env: { PORT: '3101', DB_PATH: <fresh temp sqlite path per run> }, reuseExistingServer: false }`, `workers: 1`.
- Add script `"test:e2e": "playwright test"`. Keep `npm test` (node:test) unchanged and make sure `node --test` does not pick up files in `e2e/`.

Writing tests:
- One test per acceptance criterion or tight group; put the AC IDs in the test title, e.g. `AC-04.1 toggle status requires a selected row`.
- Log in through the real pilot login modal (user name + role select), not by setting storage directly.
- Prefer `getByRole`, `getByLabel`, `getByText` with the Thai labels from the UI.
- Cover at least: login as each role, Viewer sees no write actions and API rejects them, add/edit plan through the modal, no-selection alert, plan status toggle, document sub-modal add/delete with history row, document type tab, history tab search.
- Each test must be independent (create its own data with unique codes).

Run `npx playwright test --reporter=list` and report pass/fail per AC.
