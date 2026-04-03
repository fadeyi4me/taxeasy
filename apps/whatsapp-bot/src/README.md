# apps/whatsapp-bot/src/

Source for the Twilio WhatsApp webhook handler.

Key files to create:
- `index.ts` — Express app entry point, `/webhook` POST endpoint
- `messageParser.ts` — parse incoming WhatsApp messages into intent + entities
- `commandHandlers.ts` — map parsed intents to API Gateway calls
- `responseFormatter.ts` — format API responses as WhatsApp-friendly text
- `sessionStore.ts` — multi-turn conversation state (stored in Redis)
