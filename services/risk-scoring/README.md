# services/risk-scoring/

Tax audit risk scoring and financial anomaly detection.

Responsibilities:
- Compute a 0–100 audit risk score for each business based on:
  - Variance between declared income and bank deposits
  - Expense-to-revenue ratios vs. industry benchmarks
  - Missing or incomplete transaction records
  - Late VAT/PAYE filings history
  - Unusual WHT patterns
- Surface actionable warnings: "Your expense ratio is unusually high for retail"
- Track risk score trends over time
- Flag transactions that look inconsistent with declared business type

This service is advisory — it does not file or submit anything to FIRS.
