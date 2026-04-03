# services/payroll-service/

Employee payroll processing and PAYE remittance.

Responsibilities:
- Manage employee records (salary, allowances, NHF, pension)
- Calculate PAYE using current graduated tax bands (see `shared/utils/taxRates/paye.ts`)
- Deduct employee pension (8%) and employer pension (10%) contributions
- Deduct NHF (National Housing Fund) where applicable
- Generate PAYE remittance schedule for LIRS/SIRS submission
- Emit `payroll.processed` events consumed by `profit-engine`

PAYE must be remitted to the relevant State Internal Revenue Service by the
10th of the following month.
