# shared/database/seed/

Database seed scripts for development and test environments.

| File | Purpose |
|------|---------|
| `dev.seed.ts` | Realistic sample data for local development |
| `test.seed.ts` | Minimal deterministic data for automated tests |
| `taxRates.seed.ts` | Seed the tax_rates table from `shared/utils/taxRates/` |

Run via: `npm run db:seed` from the monorepo root.
