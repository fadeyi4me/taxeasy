# tests/

Test suites for TaxEasy.

| Directory | Purpose | Must Pass Before |
|-----------|---------|-----------------|
| `unit/` | Pure function and service-layer unit tests | Every PR |
| `integration/` | Service + real database integration tests | Every PR |
| `compliance/` | FIRS accuracy tests (tax calculation correctness) | Any tax-engine change |
| `e2e/` | Full end-to-end user journey tests | Before release |

## Running Tests

```bash
# All tests
npm test

# Compliance tests only (fastest signal for tax changes)
npm run test:compliance

# E2E tests
npm run test:e2e
```

## Test Database

Integration tests use a real PostgreSQL instance (see `docker-compose.yml`).
Never mock the database — we were burned by mock/prod divergence before.
The test DB is seeded from `shared/database/seed/test.seed.ts`.
