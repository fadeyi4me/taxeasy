# TaxEasy — Claude Code Master Context File
Version 2.0 · April 2026

## What is TaxEasy
TaxEasy is a Nigerian mobile-first, AI-powered tax and business management
platform for SME traders. It takes a trader from daily transaction capture
all the way to a filed, FIRS-compliant tax return with zero accounting
knowledge required. The platform covers 6 tax types: CIT, VAT, PAYE, WHT,
Development Levy, and CGT.

## This is a Production Build — Not a Prototype
Every service must be built production-ready from the first commit:
- Input validation on every endpoint (Zod)
- Authentication middleware on every protected route
- Audit logging on every financial write
- Error handling with meaningful messages
- Tests for every tax computation
No placeholders. No "TODO: implement this later". Build it complete.

## Tech Stack (Do Not Deviate)
- Mobile App: React Native CLI (Android-first, iOS later)
- Web Dashboard: React.js 18 + Vite + Tailwind CSS
- Backend Services: Node.js (Express) + TypeScript (strict mode)
- Database Primary: PostgreSQL 15 via Prisma ORM
- Database Offline: SQLite (on-device, React Native)
- Cache: Redis 7
- AI Layer: Anthropic Claude API — model: claude-sonnet-4-6
- Authentication: JWT (access: 15min, refresh: 30 days) + 2FA (TOTP)
- File Storage: AWS S3 (Nigeria region: af-south-1)
- OCR: Google Vision API (receipt scanning)
- Push Notifications: Firebase Cloud Messaging
- SMS (Nigeria): Termii API
- Email: SendGrid
- Banking: Mono.co API (open banking, Nigeria)
- Tax Payments: Remita Interbank Settlement
- Subscription Billing: Paystack
- WhatsApp Bot: Twilio WhatsApp API
- Monitoring: Datadog
- Infrastructure: AWS (ECS Fargate + RDS + ElastiCache)

## Repository Structure
taxeasy/
├── apps/mobile/          React Native app
├── apps/web/             React.js web dashboard + accountant portal
├── apps/whatsapp-bot/    Twilio WhatsApp transaction bot
├── services/             12 backend microservices
├── shared/database/      Prisma schema + migrations
├── shared/types/         TypeScript interfaces shared across services
├── shared/utils/         Tax rate tables, encryption, formatters
├── tests/                Unit, integration, compliance, e2e tests
├── scripts/              Seed and deploy scripts
└── docs/                 Architecture, API docs, FIRS references

## Nigerian Tax Law — Always Apply These Exactly

### VAT (Value Added Tax)
- Standard rate: 7.5% (Finance Act 2019 — NOT the old 5%)
- Zero-rated supplies: exported goods/services, basic food items (listed in
  VAT Act Schedule 1), medical/pharmaceutical products, educational materials,
  agricultural equipment
- Exempt supplies: medical services, educational services, financial services,
  exported services
- Filing deadline: 21st of the month following the supply period
- Threshold for VAT registration: annual turnover ≥ ₦25,000,000

### CIT (Company Income Tax)
- Small companies (turnover < ₦25m): 0% (Finance Act 2021)
- Medium companies (turnover ₦25m–₦100m): 20%
- Large companies (turnover > ₦100m): 30%
- Minimum tax: 0.5% of gross turnover (applies when CIT < minimum tax)
- Minimum tax exemptions: companies in first 4 years of business,
  companies with ≥ 25% imported equity, agricultural companies
- Filing deadline: 6 months after financial year-end
- Education tax (EDT): 2.5% of assessable profit (on top of CIT)
- NITDA levy: 1% of profit before tax (for companies with turnover > ₦100m)

### PAYE (Pay As You Earn) — Annual tax bands applied to annual income
- Consolidated Relief Allowance (CRA): Higher of ₦200,000 or 1% of gross income,
  PLUS 20% of gross income. Apply CRA first, then compute PAYE on remainder.
- Pension (employee): 8% of gross salary (deductible before PAYE)
- NHF (National Housing Fund): 2.5% of basic salary (deductible before PAYE)
- Tax bands (applied to taxable income after CRA and deductions):
  * First ₦300,000/year: 7%
  * Next ₦300,000/year (₦300,001–₦600,000): 11%
  * Next ₦500,000/year (₦600,001–₦1,100,000): 15%
  * Next ₦500,000/year (₦1,100,001–₦1,600,000): 19%
  * Next ₦1,600,000/year (₦1,600,001–₦3,200,000): 21%
  * Above ₦3,200,000/year: 24%
- Monthly PAYE = annual PAYE ÷ 12
- Remittance deadline: 10th of the month following the payroll run

### WHT (Withholding Tax)
Transaction types and applicable rates:
- Rent/lease payments: 10% (companies), 10% (individuals)
- Dividends: 10%
- Interest: 10%
- Royalties: 10%
- Director fees: 10%
- Technical/management fees: 10%
- Construction contracts > ₦10,000: 5% (companies), 5% (individuals)
- Consulting/professional fees: 10% (companies), 5% (individuals)
- Commission: 10% (companies), 5% (individuals)
- Supply of goods (single transaction > ₦10,000 to companies): 5%
- Remittance deadline: 21 days after the month of deduction

### Development Levy
- ₦1,000 per employee per year
- Paid alongside CIT return

### CGT (Capital Gains Tax)
- Rate: 10% on capital gains
- Applies to disposal of chargeable assets
- Exemptions: gains on disposal of Nigerian government securities,
  compensation for personal injury

### Penalty Rates (FIRS)
- Late filing of returns: ₦25,000 for first month + ₦5,000 per subsequent month
- Late payment of tax: 21% per annum interest on outstanding balance
- Failure to deduct WHT: 150% of WHT amount due

## Database Rules (Enforce in Every Table)
1. All IDs: String @id @default(uuid()) — UUID v4, never auto-increment integers
2. Every table must have: id, createdAt, updatedAt, isDeleted Boolean @default(false)
3. Every financial table must have: businessId (FK to businesses), createdBy (FK to users)
4. Monetary amounts: ALWAYS Integer type (kobo) — 1 Naira = 100 kobo
   NEVER use Decimal or Float for money. Kobo prevents all floating-point errors.
5. audit_logs table: append-only. Create a DB trigger blocking UPDATE and DELETE.
6. Multi-tenancy: Row Level Security (RLS) on all financial tables.
   A business can never access another business's data.
7. Soft deletes everywhere: set isDeleted = true. NEVER hard delete financial records.
8. All queries via Prisma ORM — no raw SQL in application code except for
   performance-critical reporting queries (must be documented)

## Coding Standards (Enforce Without Exception)
- Language: TypeScript strict mode (tsconfig: strict: true, noImplicitAny: true)
- Async: async/await only — no .then() chains, no raw callbacks
- Validation: Zod schemas on all incoming request bodies and query params
- Error format: all APIs return { success: boolean, data?: T, error?: string,
  meta?: { page: number, limit: number, total: number } }
- Imports: use path aliases (@shared, @services) — no relative ../../.. imports
- Naming: camelCase files, PascalCase classes/interfaces, SCREAMING_SNAKE constants
- No magic numbers: all tax rates, thresholds, and limits defined as named constants
  in shared/utils/taxRates/
- Logging: structured JSON logs (winston) — log level, timestamp, service name,
  trace ID on every log line
- Every service must expose: GET /health (returns { status: "ok", service, version })

## Security Rules (Never Compromise)
- Encrypt at rest: TIN, bank account numbers, employee NIN — AES-256-GCM column-level
- Transport: HTTPS/TLS 1.3 only, HSTS headers, certificate pinning on mobile
- JWT: access token 15 min expiry, refresh token 30 days, rotate refresh on use
- 2FA: mandatory for accountant portal and admin. TOTP (RFC 6238) + SMS backup.
- Rate limiting: 5 login attempts per IP per 15 minutes, 1000 API calls/hour per business
- Input sanitisation: sanitize-html on all free-text fields
- File uploads: virus scan (ClamAV) before S3 storage, max 10MB,
  allowed types: JPEG, PNG, PDF, HEIC only
- Audit log: every INSERT, UPDATE, DELETE on financial tables triggers an audit_log entry
  containing: table_name, record_id, action, old_values JSON, new_values JSON,
  userId, ipAddress, userAgent, timestamp

## API Design Conventions
- Base URL pattern: /api/v1/{service}/{resource}
- Auth header: Authorization: Bearer {access_token}
- Business context: X-Business-ID header on all authenticated requests
- Pagination: ?page=1&limit=20 (max limit: 100)
- Date format: ISO 8601 (YYYY-MM-DD) in all request/response bodies
- Currency: all amounts in the API body as integers (kobo)
- Sorting: ?sortBy=createdAt&order=desc

## File Naming & Folder Conventions
- Service source files: services/{service-name}/src/{feature}.{type}.ts
  e.g., services/vat-engine/src/vatComputation.service.ts
       services/vat-engine/src/vatComputation.routes.ts
       services/vat-engine/src/vatComputation.schema.ts
       services/vat-engine/src/vatComputation.test.ts
- Shared types: shared/types/{domain}.types.ts
- Tax rate tables: shared/utils/taxRates/{taxType}.rates.ts

## Offline-First Rules (Mobile App)
1. ALL transaction writes go to local SQLite first — never block on network
2. Background sync queue: operations queued in order, retried on reconnect
3. Conflict resolution:
   - Same record modified both offline and online → show diff to user, let them choose
   - Only metadata changed (updatedAt) → auto-merge, keep online version
4. Sync status: visible indicator in app header: "Synced ✓" | "Syncing..." | "3 pending ●"
5. Reports can be generated from local data while offline — mark as "unverified"
   until sync confirms no missing transactions

## Do Not — Hard Rules
- NEVER store money as Decimal or Float — only Integer kobo
- NEVER hard delete any financial record
- NEVER commit .env files or any file containing secrets
- NEVER skip input validation on user-facing endpoints
- NEVER use raw SQL in services (only Prisma, except documented reporting queries)
- NEVER write floating-point tax calculations (use integer arithmetic, round at end)
- NEVER store TIN or bank account in plain text (always encrypted)
- NEVER allow a business to query another business's data (enforce businessId filter)

## Session Startup Checklist
At the start of every Claude Code session, run this:
1. Read this CLAUDE.md file completely
2. Run: git status (understand what was done in the last session)
3. Run: docker-compose ps (confirm PostgreSQL and Redis are running)
4. State which session number you are on and what the goal is
