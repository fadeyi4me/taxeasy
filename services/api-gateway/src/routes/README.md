# services/api-gateway/src/routes/

Express router definitions — one file per downstream service.

Each router validates the request (using `../validators/`), then proxies
it to the appropriate microservice.

Examples:
- `sales.routes.ts` → proxies to `sales-service:4001`
- `expenses.routes.ts` → proxies to `expense-service:4002`
- `vat.routes.ts` → proxies to `vat-engine:4005`
- `auth.routes.ts` → handles login, register, token refresh locally
