# Agentic-SDLC-Agent-Skill

Custom agents and skills for GitHub Copilot that take a back-office system from a BRD or an HTML prototype to a working app with tests, E2E and a security report. Everything runs on the developer's machine with the Copilot CLI or VS Code agent mode on a Copilot Business license. No cloud agent or GitHub Actions is needed.

All agents and skills live in one `.github/` folder and work for projects that start from a BRD as well as from an HTML prototype. What differs per system goes in `copilot-instructions.md`; `examples/` has two of them.

| Path | Contents |
|---|---|
| `.github/agents/` | 6 custom agents |
| `.github/skills/` | 10 skills: 6 for any project, 4 for domains with approvals and a risk matrix |
| `examples/rcsa/copilot-instructions.md` | Example from a BRD: Risk Register and RCSA with 5 roles, department scoping, a 5x5 risk matrix, Maker-Checker, admin override and an append-only change history |
| `examples/sales-doc/copilot-instructions.md` | Example from an HTML prototype: a sales document system with master data, file upload, role-based permissions and a history log |

There is no `.github/copilot-instructions.md` at the root on purpose, so Copilot does not load an example system's instructions while you edit this repo.

## How it works

Each agent handles one phase and reads the skills it needs. A person decides at two gates and makes every commit; agents are not allowed to run `git commit` or `git push`.

| Step | Agent | Skills | Output |
|---|---|---|---|
| 1. Spec | `brd-analyst` | `brd-to-user-story` | `specs/<feature>/spec.md`: user stories, numbered ACs, traceability back to FR IDs, open questions |
| Gate 1 | Person | | Answer the open questions and check the Out of scope section for anything that slipped out |
| 2a. Plan | `planner` | `implementation-tracking` | `specs/<feature>/implementation.md`: phases, tasks with fixed IDs, a runnable "Done when" per task |
| 2b. Implement | `implementer` (or the default agent) | `implementation-tracking`, `brd-to-production` or `prototype-to-production` + domain skills | API, SQLite + triggers, UI, one commit per task, `changes.md` |
| 3. Test | `test-engineer` | `playwright-e2e` for ACs that need a browser | Tests named by AC ID, `reports/test-report.md` |
| 4. Review | `security-reviewer` (read-only) | `audit-log-pdpa-check` | Finding table with ASVS IDs and a PASS / FAIL verdict |
| Gate 2 | Person | | Triage each finding and compare it with the BRD, not with the skill |
| 5. Fix | default agent | | Fix the confirmed findings |
| 6. E2E | `test-engineer` | `playwright-e2e` | E2E result per AC |
| 7. SAST | `owasp-sast` | `owasp-sast-scan` | `reports/owasp-sast-report.md`: scanner results, triage, OWASP Top 10 2025, ASVS v5.0.0 table |

## Agents and skills

| Name | Type | Use when | What it does |
|---|---|---|---|
| `brd-analyst` | agent | Any project | Writes the spec from a BRD or prototype and can only edit `specs/`. Anything the source does not state goes to Open questions instead of becoming a guessed AC |
| `test-engineer` | agent | Any project | Writes `node:test` tests by AC ID. Reports bugs and never edits product code |
| `security-reviewer` | agent | Any project | Read-only review (tools: read, search) against the checklist |
| `planner` | agent | Any project | Turns the approved spec into a phase checklist. Can only edit `specs/` and writes no code |
| `implementer` | agent | Any project | Works through the checklist one task at a time: ticks a task only after its check passes, logs it in `changes.md`, commits `<task ID>: <title>`. Resumes from the checklist in a new session |
| `owasp-sast` | agent | Any project | Runs local SAST and writes the report. Can only edit `reports/` and the ESLint config |
| `brd-to-user-story` | skill | Any project | US-xx / AC-xx.y format, MoSCoW from the BRD, FR ID to US ID table |
| `brd-to-production` | skill | Starting from a BRD | Builds screens from the BRD field tables; every action is a REST endpoint that checks permissions and writes history in the same transaction |
| `prototype-to-production` | skill | Starting from a prototype | Turns an HTML prototype into API + DB + UI and moves permission checks from the page to the server |
| `rbac-role-matrix` | skill | Permissions by role and department | Loads `references/role-matrix.csv` at start into a single `can()` function, returns 401 / 403 / 404 per case, generates tests from the CSV |
| `risk-matrix-grading` | skill | 5x5 risk matrix (RCSA) | Computes grade and level from a 25-cell lookup table, on the server only |
| `maker-checker-workflow` | skill | Approval workflow | Draft / Pending / Approved / Returned state machine; makers cannot approve their own work; transitions outside the table return 409 |
| `audit-log-pdpa-check` | skill | Any project | Checklist for audit trail, server-side RBAC, PDPA and the ASVS items the reviewer must check |
| `playwright-e2e` | skill | Any project | E2E with `@playwright/test` on the installed Chrome (`channel: 'chrome'`), no browser download |
| `implementation-tracking` | skill | Any project | Format of `implementation.md` and `changes.md`, task ID rules, and the resume steps |
| `owasp-sast-scan` | skill | Any project | Semgrep + ESLint security + npm audit, triages every finding by reading the code, checks anti-patterns scanners miss and walks the ASVS checklist |

### How the security check works

Scanner output is not enough. In the pilots the scanners reported 26 to 28 findings per run and none of them was a real issue after triage; every real finding came from the agent reading the code against a checklist. The skill therefore checks in three layers:

1. Scanners that give the same result every run: Semgrep (`p/owasp-top-ten`, `p/javascript`, `p/nodejsscan`), `eslint-plugin-security` and `npm audit`.
2. Anti-patterns scanners cannot see, from `references/security-and-owasp.md`, such as headers (H1-H7), `X-Powered-By` (EX1), rate limiting (AP1), log injection (L4) and mass assignment (AZ4).
3. The ASVS v5.0.0 checklist in `references/asvs-v5-checklist.md`: 58 rows, mostly L1/L2, each with how to check it in Node/Express. Headers must be checked with `curl -i` against the running server. Rows that depend on SSO, sessions or TLS are marked `N/A-stub`, never pass.

In the pilots, adding the third layer raised real findings from 5 to 14 on the sales document system and from 6 to 10 on RCSA. New catches included `X-Powered-By`, a missing `Cache-Control: no-store`, log injection and an ID sent as an array that passed validation. Step 7 also went from about 2 to 12-15 AI credits: Copilot Fusion picked gpt-6.1-terra instead of gpt-6-luna and the agent made 45 to 59 tool calls.

Agent review is not deterministic. Two pilot runs on the same code gave different severities and OWASP categories for some findings. Use the result to help a reviewer, not to replace VA / pentest before go-live, and do not conclude that an app "passes ASVS" from this report: the system owner has to choose the target level (L1 or L2).

## Usage

1. Copy `.github/` to the root of your project repo (Copilot only reads `.github` at the root). Remove domain skills you do not need; a project without approvals does not need `maker-checker-workflow` or `risk-matrix-grading`.
2. Copy the closest file from `examples/` to `.github/copilot-instructions.md` and change the scope, roles, history table name, stack and BRD or prototype path. `security-reviewer` and `test-engineer` read this file to know which features the project has.
3. Replace the sample files:
   - `.github/skills/rbac-role-matrix/references/role-matrix.csv` is **sample data**. Replace it with the permission table from your BRD, keeping the same columns and value codes (Y, N, OWN_DEPT, OWN_RECORD, OWN_DEPT_NOT_SELF, Y_REMARK, OWN_RECORD_DRAFT).
   - `risk-matrix-grading` reads `docs/brd/risk-matrix.csv`, which is not in this repo. Create it with 25 rows (likelihood, impact, level). If you do not have the real matrix yet, put PLACEHOLDER in the file.
4. Prepare the machine: Node.js 24, Google Chrome and `uv` (`uvx semgrep` runs Semgrep without a global install).
5. Run one step at a time and commit yourself after each step. Step 2b is the exception: `implementer` commits each task itself.

Copilot CLI example:

```bash
# Step 1: spec (can write files, cannot run shell)
copilot -p "Write the spec for the risk register module from docs/brd/ to specs/risk-register/spec.md" \
  --agent brd-analyst --model auto --max-ai-credits 40 \
  --allow-tool write --deny-tool shell --no-ask-user --share logs/step1.md

# Step 7: SAST + ASVS (the agent starts the server for header checks and stops it when done)
copilot -p "Run a local SAST, OWASP Top 10 2025 and OWASP ASVS v5.0.0 review of this application following your agent instructions and the owasp-sast-scan skill, including every row of references/asvs-v5-checklist.md. For the HTTP checks start the app with PORT=3211 and a temporary DB_PATH, and stop it when done. Write reports/owasp-sast-report.md." \
  --agent owasp-sast --model auto --max-ai-credits 40 --allow-all-tools \
  --deny-tool 'shell(git push)' --deny-tool 'shell(git commit)' --no-ask-user --share logs/step7.md
```

`--model auto` uses Copilot Fusion, which picks a model per session based on task complexity, so cost varies between runs. Set `--max-ai-credits` on every command to cap it.

In VS Code, pick the agent from the dropdown in the Chat view and set the model to Auto. Wait for the window to finish loading before sending the prompt: in the pilot, sending too early made VS Code skip the custom agent without any warning. Turn off `chat.tools.autoApprove` so you can see what the agent asks to do.

## Resuming an interrupted implementation

`implementation.md` in the repo holds the progress, not the chat. A new session reads it and `changes.md`, compares them with `git log` and `git status`, and continues from the first unticked task. Tasks that are ticked but have no matching commit get checked again; uncommitted changes for the next task are reviewed and finished.

```bash
# plan (writes only under specs/)
copilot -p "Plan the implementation of specs/<feature>/spec.md following your agent instructions and the implementation-tracking skill." \
  --agent planner --model auto --max-ai-credits 30 --allow-tool write --deny-tool shell --no-ask-user --share logs/plan.md

# implement; run the same command again after an interruption
copilot -p "Implement specs/<feature>/implementation.md following your agent instructions and the implementation-tracking skill." \
  --agent implementer --model auto --max-ai-credits 60 --allow-all-tools \
  --deny-tool 'shell(git push)' --no-ask-user --share logs/implement.md
```

Pilot result on the RCSA example: the planner wrote 9 phases and 23 tasks (0.56 credits). The first implementer run was killed after 7 minutes, with 12 tasks committed and the 13th half done and uncommitted. A second run in a new session found the uncommitted work, finished that task and completed the rest: 23 of 23 ticked, each with its own commit, `npm test` 24/24, 3.69 credits for both runs.

Before you rely on it:

- The implementer runs `git commit` itself, so `--deny-tool 'shell(git commit)'` must not be set. Review the commits before you push.
- The Copilot CLI added a `Co-authored-by: Copilot` trailer to some commits even though the agent asks for none. Check `git log` if your team does not want trailers.
- A tick is only as good as its "Done when". In the pilot, the UI tasks only checked static HTML, so `test-engineer` and `playwright-e2e` are still needed afterwards.
- Ticking is a prompt rule, not something a tool enforces. At Gate 2, compare the ticked tasks with the commits and the test report.

## Using it with GitHub Spec Kit

These agents work alongside [Spec Kit](https://github.com/github/spec-kit). `specify init` adds 9 `speckit-*` skills and a `.specify/` folder without changing existing files in `.github/` (tested with v1.5.1 on a repo that already had these agents and skills). You can use `/speckit-specify` instead of `brd-analyst` and `/speckit-tasks` + `/speckit-implement` (which tick `tasks.md`) instead of `planner` + `implementer`, and put the BRD's NFRs in `.specify/memory/constitution.md` so every plan is checked against the same list. The domain skills (`rbac-role-matrix`, `maker-checker-workflow`, `risk-matrix-grading`) are still used during implementation.

macOS (tested):

```bash
brew install uv                    # or: curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install specify-cli==1.5.1
specify version
cd <project>
specify init --here --force --integration copilot
copilot skill list | grep speckit  # should list 9 skills
```

Windows (from the Spec Kit and uv docs, not yet tested on a Windows machine):

```powershell
winget install --id=astral-sh.uv -e
winget install --id Microsoft.PowerShell --source winget   # Spec Kit scripts need PowerShell 7+
# open a new terminal (pwsh)
uv tool install specify-cli==1.5.1
specify version
cd <project>
specify init --here --force --integration copilot --script ps
copilot skill list | Select-String speckit
```

`--force` is needed because the folder is not empty. If PowerShell 7 cannot be installed, use `--script py`. If Python 3.11+ is missing, uv downloads it during install, but the machine must be able to reach PyPI. After `init`, commit `.github/skills/speckit-*` and `.specify/` so the whole team uses the same commands.

## Caveats

- In VS Code, agent permissions can only be set through `tools` in the agent profile; there is no equivalent of the CLI's `--deny-tool`.
- An org-level agent with the same name (for example `security-reviewer`) causes a name clash. Add a prefix to project agent names.
- If a skill is wrong, the agent follows it. In the pilot, both findings at Gate 2 came from skills that contradicted the BRD, not from the code. Review skills the way you review code.
- Prompts and the code the agent reads are sent to Copilot for processing. Use mock data only.

## References

GitHub Copilot

- [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [Agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Creating custom agents](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents)
- [Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [About GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli)
- [Using GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
- [About GitHub Copilot auto model selection (Copilot Fusion)](https://docs.github.com/en/copilot/concepts/auto-model-selection)
- [VS Code: Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- [VS Code: Custom agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
- [VS Code: Agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [Agent Skills specification](https://agentskills.io/specification)

Spec Kit

- [github/spec-kit](https://github.com/github/spec-kit) and the [Installation guide](https://github.github.io/spec-kit/installation.html)
- [specify-cli on PyPI](https://pypi.org/project/specify-cli/)
- [uv: Installation](https://docs.astral.sh/uv/getting-started/installation/)
- [Installing PowerShell on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows)

Security

- [OWASP ASVS v5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/en) and the [OWASP ASVS project page](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [github/awesome-copilot: security-and-owasp.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/security-and-owasp.instructions.md) (source of `references/security-and-owasp.md`)
- Semgrep rulesets: [p/owasp-top-ten](https://semgrep.dev/p/owasp-top-ten), [p/javascript](https://semgrep.dev/p/javascript), [p/nodejsscan](https://semgrep.dev/p/nodejsscan)
- [eslint-plugin-security](https://github.com/eslint-community/eslint-plugin-security)
- [npm audit](https://docs.npmjs.com/cli/commands/npm-audit)
- [Helmet](https://helmetjs.github.io/)
- [Thailand Personal Data Protection Committee (PDPC)](https://www.pdpc.or.th/)

Runtime and testing

- [Node.js `node:sqlite`](https://nodejs.org/api/sqlite.html)
- [Node.js `node:test`](https://nodejs.org/api/test.html)
- [SQLite CREATE TRIGGER](https://www.sqlite.org/lang_createtrigger.html)
- [Playwright: Getting started](https://playwright.dev/docs/intro) and [Web server](https://playwright.dev/docs/test-webserver)
- [uv: Using tools (uvx)](https://docs.astral.sh/uv/guides/tools/)
- [MoSCoW method](https://en.wikipedia.org/wiki/MoSCoW_method)

## Licenses of reused files

- `references/security-and-owasp.md` comes from github/awesome-copilot under the MIT License.
- `references/asvs-v5-checklist.md` is condensed from OWASP ASVS v5.0.0 under CC BY-SA 4.0. Requirement IDs and levels follow the original; the wording is shortened.
