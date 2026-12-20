---
name: brd-to-user-story
description: Convert a BRD or UI prototype into user stories with IDs (US-xx), acceptance criteria (AC-xx.y) and MoSCoW priority, keeping source references. Use when writing a spec from requirements.
---
Output format for each story:

### US-xx <title>
- As a <role>, I want <capability>, so that <benefit>
- Source: BRD requirement IDs (e.g. FR-REG-03) and section/field table (e.g. 6.2.2 field 6), or for a prototype the screen and JS function (e.g. `savePlan()`)
- Priority: copy the MoSCoW value from the BRD (M / S / C / W); for a prototype, propose one and mark it as proposed
- Acceptance criteria: numbered AC-xx.1, AC-xx.2 ... each one testable (input, action, expected result)

Rules:
- Only cover the scope the user gives. List out-of-scope requirement IDs or screens in a section "Out of scope" so nothing disappears silently.
- From a BRD: every in-scope FR ID must appear in at least one story. Add a traceability table at the end: FR ID -> US IDs.
- Required fields, validation, status values and Thai labels must match the source (BRD field tables or prototype) exactly.
- Roles and permissions come from the BRD role table; copy it, do not summarise it. A prototype rarely defines roles: list them as open questions.
- When the BRD refers to documents that are not in the repo (e.g. Business Rules BR-xxx) and an AC depends on one, cite the ID and add an open question instead of guessing the rule.
- Add a section "Non-functional" with the BRD non-functional requirements and the rules in copilot-instructions.md (security, audit, performance).
- Add a section "Open questions" for every gap (roles, matrix levels, criteria text, numbering rules, retention, file limits, overdue rules) instead of guessing.
