# tests/compliance/

FIRS tax calculation accuracy tests.

These tests verify that TaxEasy's tax engines produce results that exactly
match FIRS regulations. They are the most critical tests in the project.

**All compliance tests must pass before any change to a tax engine is merged.**

## Structure

```
compliance/
  vat/
    vat-basic.test.ts          — 7.5% VAT on standard supplies
    vat-exempt.test.ts         — Zero-rated and exempt supplies
    vat-input-credit.test.ts   — Input VAT credit offset
  paye/
    paye-bands.test.ts         — Graduated tax band calculations
    paye-allowances.test.ts    — Personal allowances and CRA
    paye-pension.test.ts       — Pension deduction interaction
  wht/
    wht-categories.test.ts     — WHT rate by transaction category
  cit/
    cit-rates.test.ts          — 0%/20%/30% turnover-based rates
    cit-deductions.test.ts     — Allowable deductions
```

## Test Case Format

Each test case should include:
- The legal reference (Finance Act year, section)
- Input values
- Expected output with the manual calculation shown in a comment
