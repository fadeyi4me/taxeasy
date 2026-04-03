# apps/whatsapp-bot/

Twilio WhatsApp bot — conversational interface for TaxEasy.

Allows SME owners to interact with their accounts via WhatsApp without opening
the app. Designed for users in low-connectivity environments or who prefer
messaging over a native app.

## Supported Commands (planned)

| Message | Action |
|---------|--------|
| `sales 5000` | Record a ₦5,000 sale |
| `expense 2000 transport` | Record a ₦2,000 transport expense |
| `balance` | Get current month P&L summary |
| `vat` | Get current VAT liability |
| `report` | Receive monthly summary PDF |
| `help` | List available commands |

## Tech Stack

- Node.js + Express webhook handler
- Twilio WhatsApp API
- Calls the API Gateway for all business logic
