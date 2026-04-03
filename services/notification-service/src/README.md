# services/notification-service/src/

Source for the notification service.

Suggested structure:
- `index.ts`
- `notification.controller.ts`
- `notification.service.ts` — channel routing, template rendering
- `notification.repository.ts` — notification log
- `channels/fcm.ts` — Firebase push notifications
- `channels/sms.ts` — Termii SMS
- `channels/email.ts` — SendGrid email
- `channels/whatsapp.ts` — Twilio WhatsApp
- `notification.schema.ts`
