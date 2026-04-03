# services/profit-engine/

Profit and Loss (P&L) calculation engine.

Responsibilities:
- Compute gross profit: Revenue − Cost of Goods Sold
- Compute operating profit: Gross Profit − Operating Expenses
- Compute net profit: Operating Profit − Tax liabilities
- Calculate gross margin %, net margin %, and other KPIs
- Aggregate data from `sales-service`, `expense-service`, `payroll-service`, and `inventory-service`
- Provide period-over-period comparison (MoM, YoY)
- Real-time running P&L updated on every transaction event

All calculations are event-driven — listens to `sale.created`,
`expense.created`, and `payroll.processed` events.
