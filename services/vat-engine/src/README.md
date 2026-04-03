# services/vat-engine/src/

Source for the VAT calculation engine.

Suggested structure:
- `index.ts`
- `vat.controller.ts`
- `vat.service.ts` — output/input VAT, net payable
- `vat.repository.ts` — store VAT entries and filing periods
- `vatReturn.generator.ts` — build FIRS-format VAT return payload
- `vat.schema.ts`
