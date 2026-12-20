---
name: brd-to-user-story
description: Convert a BRD into user stories with IDs (US-xx), acceptance criteria (AC-xx.y) and MoSCoW priority, keeping the BRD requirement IDs. Use when writing a spec from requirements.
---
Output format for each story:

### US-xx <title>
- As a <role>, I want <capability>, so that <benefit>
- Source: BRD requirement IDs (e.g. FR-REG-03) and section/field table (e.g. 6.2.2 field 6)
- Priority: copy the MoSCoW value from the BRD (M / S / C / W)
- Acceptance criteria: numbered AC-xx.1, AC-xx.2 ... each one testable (input, action, expected result)

Rules:
- Only cover the scope the user gives. List out-of-scope requirement IDs in a section "Out of scope" so nothing disappears silently.
- Every in-scope FR ID must appear in at least one story. Add a traceability table at the end: FR ID -> US IDs.
- Required fields, validation, status values and Thai labels must match the BRD field tables exactly.
- Roles and permissions come from the Role Matrix table in 6.1; copy it, do not summarise it.
- The BRD refers to Business Rules (BR-xxx) that are not in the repo. When an AC depends on one, cite the BR ID and add an open question instead of guessing the rule.
- Add a section "Non-functional" with the rules from section 7 of the BRD and from copilot-instructions.md.
- Add a section "Open questions" for every gap (risk matrix levels, criteria text, ID sequence rules, overdue rules) instead of guessing.
