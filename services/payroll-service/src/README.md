# services/payroll-service/src/

Source for the payroll microservice.

Suggested structure:
- `index.ts`
- `payroll.controller.ts`
- `payroll.service.ts` — PAYE calculation, pension deductions
- `payroll.repository.ts`
- `payroll.schema.ts`
- `payeCalculator.ts` — pure function, PAYE band logic (must be 100% test-covered)
