# shared/utils/validators/

Input validation functions for Nigerian-specific identifiers and data.

Expected files:
- `tin.ts` — Validate FIRS Tax Identification Number format
- `bvn.ts` — Validate 11-digit Bank Verification Number
- `nin.ts` — Validate 11-digit National Identification Number
- `rcNumber.ts` — Validate CAC RC Number format
- `phone.ts` — Validate Nigerian mobile numbers (MTN, Airtel, Glo, 9mobile)
- `bankAccount.ts` — Validate 10-digit NUBAN account number

All validators return `{ valid: boolean; error?: string }`.
