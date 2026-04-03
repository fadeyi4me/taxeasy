# tests/unit/

Unit tests for pure functions and isolated service logic.

Mirror the source structure:
```
tests/unit/
  shared/
    utils/
      taxRates/
      formatters/
      validators/
  services/
    vat-engine/
    tax-engine/
    payroll-service/
    ...
```

Unit tests must not touch the database, file system, or network.
Mock all external dependencies. Focus on edge cases and boundary conditions.
