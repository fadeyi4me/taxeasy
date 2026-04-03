# services/

Backend microservices for TaxEasy. Each service is an independent Node.js
application with its own `package.json` and `Dockerfile`.

All external traffic enters through `api-gateway/`. Service-to-service
communication uses an internal message bus (Redis Streams or BullMQ).

| Service | Port | Responsibility |
|---------|------|----------------|
| `api-gateway` | 4000 | Auth, routing, rate limiting, audit logging |
| `sales-service` | 4001 | Sales records, invoicing, receivables |
| `expense-service` | 4002 | Expense recording, categorisation |
| `inventory-service` | 4003 | Stock levels, product catalogue |
| `payroll-service` | 4004 | Employee salaries, PAYE deductions |
| `vat-engine` | 4005 | VAT calculations, 7.5% FIRS-compliant |
| `wht-service` | 4006 | Withholding Tax by transaction category |
| `tax-engine` | 4007 | CIT, stamp duty, and consolidated tax liability |
| `profit-engine` | 4008 | P&L, gross/net margin computation |
| `risk-scoring` | 4009 | Audit risk score, anomaly detection |
| `reporting-service` | 4010 | PDF/Excel report generation |
| `reconciliation` | 4011 | Bank statement reconciliation |
| `notification-service` | 4012 | Email, SMS, and push notifications |
