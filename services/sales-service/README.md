# services/sales-service/

Records and manages all sales transactions for an SME.

Responsibilities:
- Create, read, update, delete sales records
- Attach VAT to eligible sales (delegates calculation to `vat-engine`)
- Generate invoices and receipts
- Track receivables (paid vs. outstanding)
- Emit `sale.created` events consumed by `vat-engine`, `profit-engine`, and `reporting-service`

All amounts stored in **kobo** (integer). TIN of the buyer is recorded for WHT-eligible transactions.
