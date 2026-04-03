# shared/database/

Prisma ORM configuration for TaxEasy's PostgreSQL database.

| Item | Purpose |
|------|---------|
| `schema.prisma` | Single source of truth for all database models |
| `migrations/` | Auto-generated SQL migration files (committed to git) |
| `seed/` | Seed scripts for development and test environments |

## Common Commands

```bash
# Create a new migration after editing schema.prisma
npx prisma migrate dev --name describe-your-change --schema=shared/database/schema.prisma

# Apply migrations in production
npx prisma migrate deploy --schema=shared/database/schema.prisma

# Open Prisma Studio (GUI)
npx prisma studio --schema=shared/database/schema.prisma

# Regenerate Prisma Client after schema changes
npx prisma generate --schema=shared/database/schema.prisma
```
