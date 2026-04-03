# tests/integration/

Integration tests — service logic against a real PostgreSQL database.

Each test file tests a complete service flow end-to-end within a transaction
that is rolled back after each test (no persistent state between tests).

Important: **never mock the database**. Integration tests exist precisely to
catch divergence between application logic and the actual database schema.

Use the test DB seeded by `shared/database/seed/test.seed.ts`.
