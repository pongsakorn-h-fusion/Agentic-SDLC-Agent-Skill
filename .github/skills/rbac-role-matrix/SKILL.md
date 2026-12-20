---
name: rbac-role-matrix
description: Server-side permission checks for the 5 RCSA roles and department scoping, driven by the BRD role matrix. Use when writing middleware, endpoints or permission tests.
---
- `references/role-matrix.csv` is a SAMPLE role matrix (example values, not taken from any real BRD), one row per capability, one column per role. Values: Y (allowed), N (denied), OWN_DEPT (own department only), OWN_RECORD (only records the user created), OWN_DEPT_NOT_SELF (own department, not items the user submitted), Y_REMARK (allowed with mandatory Remark), OWN_RECORD_DRAFT (only Drafts the user created). Replace it with the role table from your own BRD before use; keep the same columns and value codes.
- Load the CSV at startup into one `can(user, capability, risk)` function. Endpoints call `can()`; no role names inside handlers.
- Department scoping (FR-ACC-04): DepartmentHead, RiskChampion, RiskOwner only see and act on risks where risk.department = user's X-Dept. Listing endpoints filter on the server.
- Unknown role or missing headers: 401. Known role without permission: 403. Risk of another department: 404 for read (do not reveal it exists), 403 for write.
- Tests are generated from the CSV so a change in the matrix changes the tests.
