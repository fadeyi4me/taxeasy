# scripts/seed/

Database seed scripts invoked via `npm run db:seed`.

Expected files:
- `index.js` — Entry point, runs all seed modules in order
- `businesses.js` — Create sample businesses (Lagos retail, Abuja consultancy, etc.)
- `users.js` — Create owner and accountant test users
- `products.js` — Sample product catalogue
- `transactions.js` — 3 months of sample sales and expenses
- `employees.js` — Sample employee records with PAYE data

Seed data uses realistic Nigerian names, addresses, and amounts.
Test user credentials are logged to console after seeding.
