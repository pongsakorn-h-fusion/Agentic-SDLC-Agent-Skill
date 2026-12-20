---
name: maker-checker-workflow
description: Approval state machine for RCSA risks (Draft, Pending, Approved, Returned), reopen and admin override with Maker-Checker. Use when coding or testing status changes.
---
States and transitions (FR-WF-01, FR-WF-02, FR-REG-07, FR-OVR-01..02):

| From | Action | To | Who |
|---|---|---|---|
| (new) | save draft | Draft | any role, own department for department-level roles |
| Draft, Returned | edit | same | see role matrix "แก้ไข Draft / Returned" |
| Draft, Returned | submit (passes completeness check) | Pending | any role allowed to edit it |
| Pending | approve (optional note) | Approved | DepartmentHead of the department, Administrator |
| Pending | return (reason required) | Returned | DepartmentHead of the department, Administrator |
| Pending, Approved | reopen | Draft | DepartmentHead of the department, Administrator |
| Pending, Approved | admin override (Remark required, at least one field changed) | unchanged | Administrator only |

- Maker-Checker: the user who submitted cannot approve or return the same submission, except Administrator.
- Approved risks are locked: normal edit returns 409. Only admin override changes content.
- Pending for more than 14 days shows "Approval overdue" (FR-WF-03), calculated, not stored.
- Every transition writes change_history: action, risk ID, from/to status, user, ISO timestamp, and for override the changed field names and the Remark.
- Reject every transition not in the table with 409 and a Thai message.
