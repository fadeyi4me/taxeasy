# services/reconciliation/

Bank statement reconciliation service.

Responsibilities:
- Ingest bank statements (CSV/OFX format from Nigerian banks)
- Match bank transactions to TaxEasy sales and expense records
- Flag unmatched transactions for manual review
- Identify duplicate entries
- Compute reconciled vs. unreconciled balances
- Support Mono and Okra bank data integration (open banking)

Reconciliation is a key feature for audit readiness — reconciled records
are harder to dispute with FIRS.
