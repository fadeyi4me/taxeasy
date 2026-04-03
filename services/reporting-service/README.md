# services/reporting-service/

Report generation service — produces PDF and Excel documents.

Responsibilities:
- Generate FIRS-format VAT returns (Form 002)
- Generate annual CIT returns (Companies Income Tax return)
- Profit & Loss statement (monthly, quarterly, annual)
- Balance sheet snapshot
- PAYE remittance schedule for state revenue services
- WHT credit note summary
- Audit trail report

Reports are rendered server-side (PDF via Puppeteer, Excel via ExcelJS)
and stored in S3. Download URLs are returned to the caller.
