# services/api-gateway/src/validators/

Zod request validation schemas for gateway routes.

Validate all incoming payloads here before forwarding to downstream services.
This is the last line of defence against malformed or malicious input.

One file per resource: `sale.validator.ts`, `expense.validator.ts`, etc.
Export a `validate(schema)` middleware factory for use in route files.
