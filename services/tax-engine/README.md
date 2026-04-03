# services/tax-engine/

Consolidated tax liability engine — Company Income Tax (CIT), stamp duty,
and overall tax position.

Responsibilities:
- Calculate CIT based on annual taxable profit
  - 0% for turnover < ₦25M (small companies)
  - 20% for turnover ₦25M–₦100M (medium companies)
  - 30% for turnover > ₦100M (large companies)
- Calculate stamp duty on eligible instruments
- Aggregate all tax liabilities (VAT, WHT, PAYE, CIT) into a single dashboard
- Model projected annual tax liability from year-to-date figures
- Track tax payment history and outstanding balances

CIT returns are due within **6 months** of the end of the accounting year.
Tax rates sourced from `shared/utils/taxRates/cit.ts`.
