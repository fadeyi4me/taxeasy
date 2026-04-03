# tests/e2e/

End-to-end tests — full user journeys from API request to database.

These tests spin up all services via `docker-compose` and exercise complete
user scenarios:

Expected test suites:
- `onboarding.e2e.ts` — Register business, verify TIN, set up profile
- `record-sale.e2e.ts` — Record sale, verify VAT computed, check VAT period
- `record-expense.e2e.ts` — Record expense, verify WHT deducted
- `run-payroll.e2e.ts` — Process monthly payroll, verify PAYE deductions
- `file-vat-return.e2e.ts` — Close VAT period, generate return, mark as filed
- `generate-report.e2e.ts` — Request P&L report, verify PDF download URL

E2E tests are slow — run them pre-release, not on every PR.
