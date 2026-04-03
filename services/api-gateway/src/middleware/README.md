# services/api-gateway/src/middleware/

Express middleware for the API gateway.

Key files to create:
- `authenticate.ts` — verify JWT, attach `req.user`
- `authorize.ts` — check role permissions for route
- `rateLimiter.ts` — Redis-backed sliding window rate limiter
- `auditLogger.ts` — write audit log entry to database on every mutating request
- `errorHandler.ts` — centralised error formatting (never leak stack traces)
- `requestId.ts` — attach a UUID to every request for distributed tracing
