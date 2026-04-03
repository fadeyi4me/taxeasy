# services/notification-service/

Multi-channel notification delivery service.

Channels:
- **Push notifications** — Firebase Cloud Messaging (FCM) for mobile
- **SMS** — Termii (Nigerian SMS provider with reliable delivery)
- **Email** — SendGrid
- **WhatsApp** — Twilio (for deadline reminders via the WhatsApp bot)

Key notifications:
- VAT filing deadline approaching (21st of each month)
- PAYE remittance due (10th of each month)
- Low stock alert
- Reconciliation gap detected
- Audit risk score increased
- Tax payment confirmation

All notification templates are stored in the database and support Naira
amounts formatted with `₦` symbol and proper thousands separators.
