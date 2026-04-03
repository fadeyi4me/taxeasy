# apps/mobile/src/screens/

Full-screen React Native views, one file per screen.

Naming convention: `<FeatureName>Screen.tsx`
Examples: `DashboardScreen.tsx`, `AddSaleScreen.tsx`, `VatSummaryScreen.tsx`

Screens are registered in `../navigation/` and should not contain business
logic — delegate to hooks and the Redux store.
