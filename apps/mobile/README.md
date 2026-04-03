# apps/mobile/

React Native mobile application — Android-first, with iOS support planned.

Targets Nigerian SME owners who primarily use Android devices. Designed for
low-bandwidth conditions common in Nigeria (progressive loading, offline-first
for read operations).

## Key Features

- Record sales and expenses via voice or quick-entry forms
- Scan receipts with OCR
- View real-time VAT and tax liability dashboards
- Receive push notifications for tax deadlines (VAT filing, PAYE remittance)
- WhatsApp-style chat interface with the TaxEasy bot

## Structure

| Directory | Contents |
|-----------|----------|
| `src/screens/` | Full-screen React Native views |
| `src/components/` | Reusable UI components |
| `src/navigation/` | React Navigation stack and tab configuration |
| `src/hooks/` | Custom React hooks (data fetching, device APIs) |
| `src/store/` | Redux Toolkit slices and RTK Query API definitions |
| `src/utils/` | Mobile-specific formatting and helper functions |
| `android/` | Android native project files |
