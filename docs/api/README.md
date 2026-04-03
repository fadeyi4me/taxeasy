# docs/api/

API reference documentation.

Maintain an OpenAPI 3.1 spec for the API gateway endpoints.
One YAML file per service group:
- `auth.yaml` — login, register, token refresh
- `sales.yaml` — sales CRUD and invoicing endpoints
- `expenses.yaml` — expense CRUD endpoints
- `payroll.yaml` — employee and payslip endpoints
- `tax.yaml` — VAT, WHT, CIT endpoints
- `reports.yaml` — report generation and download endpoints

These specs are used to generate TypeScript client types and Postman collections.
