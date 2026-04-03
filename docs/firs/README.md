# docs/firs/

FIRS (Federal Inland Revenue Service) compliance reference documents.

Store official FIRS materials here for developer reference. These documents
inform the tax calculation logic in `services/vat-engine/`, `services/tax-engine/`,
`services/wht-service/`, and `shared/utils/taxRates/`.

Suggested documents to add:
- `Finance_Act_2019.pdf` — VAT amendment to 7.5%, SME CIT rates
- `Finance_Act_2020.pdf` — Subsequent amendments
- `Finance_Act_2021.pdf`
- `VAT_Form_002.pdf` — Official monthly VAT return form
- `CIT_Self_Assessment.pdf` — Companies Income Tax self-assessment form
- `WHT_Rates_Schedule.pdf` — Current WHT rates by transaction type
- `PAYE_Rates_2024.pdf` — Current PAYE graduated bands
- `filing_deadlines.md` — Summary of all filing deadlines

These documents are for reference only — always implement calculations from
`shared/utils/taxRates/`, not directly from PDFs.
