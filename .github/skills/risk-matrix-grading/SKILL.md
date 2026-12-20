---
name: risk-matrix-grading
description: Calculate RCSA risk grade and level from likelihood (A-E) and impact (1-5) using the 5x5 risk matrix. Use for inherent/residual assessment, heat maps and any code that shows grade or level.
---
Rules from the BRD (FR-REG-03, 6.2.2):
- Likelihood type QT1 (count/frequency) or QT2 (ratio/percent), level A-E. A is the most likely (example criterion: QT1-A > 24 times per year).
- Impact type 1.1, 1.2, 2, 3, 4.1, 4.2, level 1-5. 5 is the most severe (example: 1.1-5 > 10,000,000 baht).
- Grade = likelihood letter + impact number, e.g. C4. Read-only, calculated on the server.
- Level = High / Significant / Medium / Low, looked up from the 5x5 matrix. Unacceptable = High + Significant (FR-DSH-03).

Implementation:
- Store the matrix as 25 rows in a `risk_matrix` table (likelihood, impact, level) seeded from `docs/brd/risk-matrix.csv`. Never hard-code level logic in if/else.
- The real matrix is defined in BR-ASM-01..06, which is not in the repo. If `docs/brd/risk-matrix.csv` is missing, stop and raise an open question. If the file is marked PLACEHOLDER, use it and show the word "placeholder" in docs/brd-mapping.md.
- Same function for Inherent (Tab 2) and Residual (Tab 4).
- Tests: one assertion per cell (25), plus invalid values (F, 0, 6) return 400. An empty level is allowed while the risk is Draft or Returned (FR-REG-02) and leaves grade and level empty; Submit and Admin Override with an empty level return 400.
