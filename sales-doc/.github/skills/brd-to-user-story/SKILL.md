---
name: brd-to-user-story
description: Convert a BRD or UI prototype into user stories with IDs (US-xx), acceptance criteria (AC-xx.y) and MoSCoW priority, keeping source references. Use when writing a spec from requirements.
---
Output format for each story:

### US-xx <title>
- As a <role>, I want <capability>, so that <benefit>
- Source: <BRD requirement ID, or prototype screen/function name>
- Priority: M / S / C / W
- Acceptance criteria: numbered AC-xx.1, AC-xx.2 ... each one testable (input, action, expected result)

Rules:
- Keep the source reference on every story. For a prototype, cite the screen and JS function (e.g. `savePlan()`).
- Required fields, validation and status values must match the source exactly.
- Add a section "Non-functional" for security, audit and performance rules from copilot-instructions.md.
- Add a section "Open questions" for every gap (roles, retention, file limits, numbering rules) instead of guessing.
