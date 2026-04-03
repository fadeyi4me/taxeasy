# services/profit-engine/src/

Source for the P&L calculation engine.

Suggested structure:
- `index.ts`
- `profit.controller.ts`
- `profit.service.ts` — P&L aggregation, margin calculations
- `profit.repository.ts` — materialised P&L snapshots
- `profit.schema.ts`
- `eventHandlers.ts` — consume sale/expense/payroll events
