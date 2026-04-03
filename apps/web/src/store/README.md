# apps/web/src/store/

Redux Toolkit store for the web dashboard.

Mirrors the structure of `apps/mobile/src/store/`.
Key files:
- `store.ts` — configureStore with RTK Query middleware
- `authSlice.ts` — authentication, role (owner vs. accountant)
- `apiSlice.ts` — RTK Query base API with auto-generated hooks
