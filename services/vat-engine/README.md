# services/vat-engine/

FIRS-compliant Value Added Tax (VAT) calculation engine.

Current rate: **7.5%** (Finance Act 2019, effective February 2020).

Responsibilities:
- Calculate output VAT on sales (7.5% of taxable supply value)
- Calculate input VAT on eligible purchases (claimable credit)
- Compute net VAT payable (output VAT − input VAT credit)
- Track VAT by filing period (monthly)
- Generate VAT return data for FIRS eTax submission
- Handle VAT-exempt and zero-rated supplies correctly

VAT returns are due on the **21st of the month following** the reporting period.
Penalties: 10% of unpaid VAT + 5% per annum interest on late payment.

Tax rates must always be read from `shared/utils/taxRates/vat.ts`.
