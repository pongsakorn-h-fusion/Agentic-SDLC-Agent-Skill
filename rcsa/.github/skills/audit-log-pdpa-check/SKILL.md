---
name: audit-log-pdpa-check
description: Checklist for reviewing audit trail, server-side RBAC and PDPA handling in back-office systems. Use in security or compliance review.
---
- [ ] Role and department check runs on the server before every write handler; no handler trusts a role, department, grade, level or status sent in the body
- [ ] change_history has triggers that RAISE on UPDATE and DELETE
- [ ] Every write handler inserts history in the same transaction as the change
- [ ] Admin override without Remark or without a changed field is rejected and leaves no history row
- [ ] Maker-Checker: the submitter cannot approve their own submission (except Administrator)
- [ ] History rows contain action, risk ID, user, ISO timestamp, changed field names; no free text typed by users except the override Remark, the return reason and the optional approval note (FR-WF-01), no personal data except user name
- [ ] SQL uses placeholders only
- [ ] Every write route copies only allowlisted fields from the body; extra fields are ignored or rejected (ASVS v5.0.0-15.3.3, 8.2.3)
- [ ] API responses return only the fields the screen needs, no internal columns (v5.0.0-15.3.1)
- [ ] History and log timestamps are UTC (`toISOString()`) or carry an offset (v5.0.0-16.2.2)
- [ ] 401 and 403 are written to a security log without personal data; control characters are stripped before logging (v5.0.0-16.3.2, 16.4.1)
- [ ] Responses set `Content-Type` with `charset=utf-8` and API responses send `Cache-Control: no-store` (v5.0.0-4.1.1, 14.3.2)
- [ ] Error responses do not include stack traces
- [ ] UI never puts server data into innerHTML without escaping
