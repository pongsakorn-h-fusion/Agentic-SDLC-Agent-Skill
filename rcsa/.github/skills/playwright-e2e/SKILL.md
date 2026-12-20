---
name: playwright-e2e
description: Write and run browser end-to-end tests with @playwright/test for UI acceptance criteria (tabs, modals, status badges, role-based buttons). Use when acceptance criteria need a real browser.
---
Setup (dev dependency only, use the installed Google Chrome, do not download browsers):
- `npm install --save-dev @playwright/test`
- `playwright.config.js`: `testDir: 'e2e'`, `use: { channel: 'chrome', baseURL: 'http://127.0.0.1:3101', headless: true }`, `webServer: { command: 'node server.js', url: 'http://127.0.0.1:3101', env: { PORT: '3101', DB_PATH: <fresh temp sqlite path per run> }, reuseExistingServer: false }`, `workers: 1`.
- Add script `"test:e2e": "playwright test"`. Keep `npm test` (node:test) unchanged and make sure `node --test` does not pick up files in `e2e/`.

Writing tests:
- One test per acceptance criterion or tight group; put the AC IDs in the test title, e.g. `AC-04.1 toggle status requires a selected row`.
- Log in through the real pilot sign-in screen (user name, role, department), not by setting storage directly.
- Prefer `getByRole`, `getByLabel`, `getByText` with the Thai labels from the UI.
- Cover at least: sign-in as each role, create a Draft and see the generated Risk ID, grade/level shown after choosing likelihood and impact, submit with missing fields shows the tab with errors, DepartmentHead approves and returns (reason required), approved risk is read-only, Administrator override requires Remark, Tab 7 change history shows each action, department-level user cannot see another department's risk.
- Each test must be independent (create its own data).

Run `npx playwright test --reporter=list` and report pass/fail per AC.
