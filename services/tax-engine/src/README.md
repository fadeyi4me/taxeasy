# services/tax-engine/src/

Source for the consolidated tax engine.

Suggested structure:
- `index.ts`
- `tax.controller.ts`
- `tax.service.ts` — CIT computation, stamp duty, tax position aggregation
- `tax.repository.ts`
- `citCalculator.ts` — pure CIT function (must be 100% test-covered)
- `tax.schema.ts`
