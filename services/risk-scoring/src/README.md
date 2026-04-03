# services/risk-scoring/src/

Source for the audit risk scoring engine.

Suggested structure:
- `index.ts`
- `risk.controller.ts`
- `risk.service.ts` — score computation, anomaly detection
- `risk.repository.ts` — persist score history
- `riskRules.ts` — configurable scoring rules (weights, thresholds)
- `risk.schema.ts`
