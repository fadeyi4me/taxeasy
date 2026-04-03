# shared/types/

Shared TypeScript interfaces, types, and enums used across services and apps.

These are framework-agnostic — no React, no Express, no Prisma imports here.
Services import from this package as `@taxeasy/types`.

Expected files:
- `business.ts` — `IBusiness`, `IUser`, `UserRole`
- `transactions.ts` — `ISale`, `IExpense`, `IPayslip`
- `tax.ts` — `IVatPeriod`, `ITaxFiling`, `TaxType`, `FilingStatus`
- `reports.ts` — `IProfitLoss`, `IBalanceSheet`, `IVatReturn`
- `notifications.ts` — `INotification`, `NotificationChannel`
- `api.ts` — Generic `ApiResponse<T>`, `PaginatedResponse<T>`, `ApiError`
- `index.ts` — re-export everything
