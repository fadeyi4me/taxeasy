# shared/utils/taxRates/

All Nigerian tax rate tables — the single source of truth for every tax calculation.

**Never hard-code tax rates in service code. Always import from here.**

| File | Contents |
|------|----------|
| `vat.ts` | VAT rate (7.5%) and exempt/zero-rated supply lists |
| `wht.ts` | WHT rates by transaction category (per FIRS schedule) |
| `paye.ts` | PAYE graduated tax bands and personal allowances |
| `cit.ts` | Company Income Tax rates by turnover band |
| `stampDuty.ts` | Stamp duty rates by instrument type |
| `pension.ts` | Pension contribution rates (employee 8%, employer 10%) |
| `index.ts` | Re-export all rate tables |

## Updating Rates

When FIRS publishes new rates (e.g. following a Finance Act amendment):
1. Update the relevant file in this directory
2. Add a comment with the source and effective date
3. Update `tests/compliance/` test cases to reflect the new rates
4. The change will propagate to all services automatically
