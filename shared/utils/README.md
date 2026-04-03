# shared/utils/

Pure utility functions shared across all services and apps.
Importable as `@taxeasy/utils`.

| Directory | Contents |
|-----------|----------|
| `taxRates/` | All Nigerian tax rate tables (VAT, WHT, PAYE bands, CIT) |
| `encryption/` | AES-256-GCM encryption/decryption for PII at rest |
| `formatters/` | Currency, date, and TIN formatting for Nigerian locale |
| `validators/` | Nigerian-specific validators (TIN, BVN, phone, RC number) |

No utility function here should have side effects or call external APIs.
All functions must be pure and fully unit-tested.
