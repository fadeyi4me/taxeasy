# services/reconciliation/src/

Source for the reconciliation service.

Suggested structure:
- `index.ts`
- `reconciliation.controller.ts`
- `reconciliation.service.ts` — matching algorithm, gap detection
- `reconciliation.repository.ts`
- `parsers/csv.ts` — parse Nigerian bank CSV exports
- `parsers/ofx.ts` — parse OFX/QFX bank statement files
- `reconciliation.schema.ts`
