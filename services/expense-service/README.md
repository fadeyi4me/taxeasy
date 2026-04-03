# services/expense-service/

Records and categorises business expenses.

Responsibilities:
- CRUD for expense records with FIRS-recognised expense categories
- OCR receipt attachment (delegates to storage service)
- Flag WHT-deductible expenses (contractor payments, rent, etc.)
- Emit `expense.created` events consumed by `profit-engine` and `wht-service`

Expense categories follow FIRS Schedule 3 deductible expense classifications.
