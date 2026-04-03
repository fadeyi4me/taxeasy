# TaxEasy

Nigerian SME tax and business management platform.

TaxEasy helps small and medium enterprises in Nigeria manage their finances,
automate tax calculations (VAT, WHT, CIT, PAYE), generate FIRS-compliant
reports, and stay audit-ready — all from a mobile-first interface.

## Monorepo Structure

| Directory | Purpose |
|-----------|---------|
| `apps/` | Client-facing applications (mobile, web, WhatsApp bot) |
| `services/` | Backend microservices |
| `shared/` | Shared database schema, types, and utilities |
| `docs/` | Architecture, API, and FIRS compliance documentation |
| `scripts/` | Database seed and deployment scripts |
| `tests/` | Unit, integration, compliance, and e2e test suites |

## Quick Start

```bash
# Install all workspace dependencies
npm install

# Start all services locally
docker-compose up

# Run database migrations
npx prisma migrate dev --schema=shared/database/schema.prisma
```

## Tax Engines Covered

- **VAT** — 7.5% Value Added Tax (FIRS-compliant)
- **WHT** — Withholding Tax by transaction category
- **CIT** — Company Income Tax (small business rate)
- **PAYE** — Pay As You Earn personal income tax
- **Stamp Duty** — On eligible transactions
