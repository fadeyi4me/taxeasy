# services/wht-service/

Withholding Tax (WHT) management service.

WHT is deducted at source by the payer and remitted to FIRS/relevant tax authority.

Responsibilities:
- Determine applicable WHT rate by transaction category (see `shared/utils/taxRates/wht.ts`)
- Record WHT deducted on payments to vendors/contractors
- Record WHT suffered on payments received
- Generate WHT credit notes
- Produce WHT remittance schedule

Common WHT rates (subject to change — always use the tax rate table):
| Category | Rate |
|----------|------|
| Dividends | 10% |
| Interest | 10% |
| Rent | 10% |
| Royalties | 10% |
| Contracts / Agency | 5% |
| Consultancy / Professional fees | 10% |
| Director fees | 10% |
