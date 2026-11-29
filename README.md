# Baby World BD — Private Telegram Order Bot

Private, single-admin order-management bot with inline menu buttons and JSON persistence.

## Features
- Add orders (customer name, phone, address, product, qty, price, delivery fee, note)
- View all and pending orders
- Confirm, cancel, return order status
- Search by ID/name/phone
- Edit common fields
- COD report and order report
- Steadfast booking API integration (requires merchant API key/secret)
- Backup JSON download
- Activity log
- Admin-only access

## Deploy on Render (mobile-friendly)
1. Create a Telegram bot using **@BotFather** and copy the token.
2. Get your numeric Telegram ID using a Telegram ID helper bot.
3. Upload this folder/repository to GitHub.
4. Render → New → Web Service → connect repository.
5. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
6. Add Environment Variables:
   - `BOT_TOKEN` — BotFather token
   - `ADMIN_ID` — your numeric Telegram ID
   - optional: `STEADFAST_API_KEY`, `STEADFAST_SECRET_KEY`, `STEADFAST_API_URL`
7. Deploy, open your bot, and send `/start`. The bot saves files in its local `data` folder. On Render without a persistent disk, data may be lost after a restart or redeploy; download backups regularly.

## Steadfast note
The integration sends invoice, recipient name/phone/address, COD amount, and note to the configured endpoint. Verify the API endpoint and payload format against your current Steadfast merchant API documentation before using live bookings.

## Data
JSON files are stored in the local `data` folder (no `DATA_DIR` environment variable is required). Keep a regular backup. Do not expose the bot token or API credentials.
