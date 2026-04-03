# shared/utils/formatters/

Display formatting utilities for the Nigerian locale.

Expected files:
- `currency.ts` — Convert kobo integers to `₦1,234.56` strings and back
- `date.ts` — Format dates in Nigerian conventions; fiscal year helpers
- `tin.ts` — Format TIN as `12-345678-0001`
- `phone.ts` — Normalise Nigerian phone numbers to `+234` international format
- `percentage.ts` — Format decimal rates as `7.50%`

All formatters are pure functions: (input) → string.
