# shared/

Code and configuration shared across all services and apps.

| Directory | Contents |
|-----------|----------|
| `database/` | Prisma schema, migrations, and seed data |
| `types/` | Shared TypeScript interfaces and enums |
| `utils/` | Pure utility functions: tax rates, encryption, formatters, validators |

Nothing in `shared/` should depend on any specific service or app.
