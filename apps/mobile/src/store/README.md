# apps/mobile/src/store/

Redux Toolkit store: slices, RTK Query API endpoints, and middleware.

Key files to create:
- `store.ts` — configureStore, persistor setup
- `authSlice.ts` — authentication state (user, token, refresh)
- `uiSlice.ts` — UI state (loading indicators, active modals)
- `apiSlice.ts` — RTK Query base API; each feature extends it

All monetary values in the store are kept in **kobo** (integer).
Convert to Naira only at the display layer.
