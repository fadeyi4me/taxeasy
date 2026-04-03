# apps/web/

React.js web dashboard — dual-purpose:

1. **SME Owner Portal** — full-featured desktop view of sales, expenses, tax summaries, and reports
2. **Accountant Portal** — multi-client view allowing accountants to manage several SME clients, file returns, and run reconciliations

## Tech Stack

- React 18 with TypeScript
- Redux Toolkit + RTK Query (shared patterns with mobile)
- React Router v6
- Tailwind CSS
- Recharts for tax and revenue visualisations

## Structure

| Directory | Contents |
|-----------|----------|
| `src/pages/` | Route-level page components |
| `src/components/` | Reusable UI components |
| `src/hooks/` | Data-fetching and business-logic hooks |
| `src/store/` | Redux Toolkit store, slices, RTK Query API |
