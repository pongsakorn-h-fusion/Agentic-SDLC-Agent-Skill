---
name: implementation-tracking
description: Format and rules for specs/<feature>/implementation.md (phase checklist with fixed task IDs) and specs/<feature>/changes.md (per-task log). Use when planning an implementation, implementing tasks from the checklist, or resuming work after an interrupted session.
---
The checklist file is the source of truth for progress. A new session must be able to continue from it without the previous chat.

## Files

| File | Written by | Purpose |
|---|---|---|
| `specs/<feature>/implementation.md` | `planner` creates it, `implementer` ticks it | Phases and tasks with checkboxes |
| `specs/<feature>/changes.md` | `implementer` appends one entry per task | What changed, how it was verified, deviations from the plan |

## implementation.md format

```markdown
# Implementation plan: <feature>

Source: specs/<feature>/spec.md
Status: in progress | done
Current task: P02-T03            <- the implementer updates this line

## How to resume
1. Read this file and changes.md.
2. Run `git log --oneline` and `git status`.
3. The last task in changes.md must have a commit `<task ID>: ...`. If the working tree has changes for an unticked task, finish or revert them before moving on.
4. Continue from the first unticked task.

## P01 <phase name>
Goal: <one line>
- [ ] P01-T01 <task title>
  - Files: <paths it creates or changes>
  - Covers: <AC IDs / FR IDs>
  - Done when: <a command and its expected result, e.g. `node --test test/p01.test.js` passes, or `npm start` boots and `curl -s localhost:3000/api/health` returns ok>
  - Depends on: <task IDs or ->
```

Rules for the plan:
- Task IDs are `Pxx-Tyy`, never renumbered. If a task is added later, append it to the end of its phase with the next number; if one is dropped, mark it `- [~] P02-T04 ... (dropped: reason)` instead of deleting it.
- One task = one commit-sized change, about 15 to 60 minutes of work for a person. Split anything bigger.
- Every task has a "Done when" that someone else can run. "Looks right" is not a check.
- Order the phases so the app boots after the first phase and each later phase keeps `npm test` passing.
- Every in-scope AC appears in at least one "Covers" line. List ACs that no task covers under `## Not covered` with the reason.

## changes.md format

Append, never rewrite earlier entries:

```markdown
## P01-T02 <task title>  (YYYY-MM-DD HH:MM)
- Added: db/schema.sql
- Modified: app.js
- Removed: -
- Validation: `node --test test/schema.test.js` -> 4 passed
- Deviation from plan: none | <what and why>
- Commit: P01-T02: <message>
```

## Rules for the implementer
- One task at a time, in order, unless a dependency forces otherwise.
- Tick `- [x]` only after the "Done when" check passed in this session. If it failed, leave `- [ ]`, write the failure under the task as `  - Blocked: <reason>` and stop.
- After each task: update `Current task`, append the changes.md entry, then commit exactly that task with message `<task ID>: <title>` and no Co-authored-by trailer. One commit per task, never `git push`.
- Do not change task IDs, task text or "Done when" lines. If the plan is wrong, add a note under the task (`  - Note: ...`) and record the deviation in changes.md.
- When every task is ticked: run `npm test`, set `Status: done`, and write a final changes.md entry `## Done` with the test result.
