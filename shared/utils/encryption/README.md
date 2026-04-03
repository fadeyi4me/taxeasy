# shared/utils/encryption/

Encryption and hashing utilities for protecting PII at rest.

All personally identifiable information (BVN, NIN, TIN, employee details)
must be encrypted before storage using these helpers.

Expected files:
- `aes.ts` — AES-256-GCM encrypt/decrypt using `ENCRYPTION_KEY` env var
- `hash.ts` — SHA-256 one-way hashing (for audit log payload hashes)
- `tokenize.ts` — Format-preserving tokenization for TIN/BVN lookups

The encryption key is loaded from `process.env.ENCRYPTION_KEY` — see `.env.example`.
