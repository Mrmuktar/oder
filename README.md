# Baby World BD — Personal WhatsApp Order Book (Device Link)

Personal chat-based order notebook. No Meta Cloud API. Uses Baileys (unofficial WhatsApp Web connection); use at your own risk and WhatsApp may restrict accounts.

## Deploy to Render
1. Upload these files to a GitHub repository.
2. Render -> New -> Web Service -> connect repo.
3. Runtime Node; Build command `npm install`; Start command `npm start`.
4. Add Environment variables: `ADMIN_NUMBER` (admin phone digits incl country code, e.g. 8801XXXXXXXXX), `DATA_DIR=/var/data`.
5. Add a persistent disk mounted at `/var/data` (so auth and orders persist).
6. Deploy. Render logs show QR. WhatsApp on bot phone -> Linked devices -> Link a device -> scan QR.
7. Admin (the number set in ADMIN_NUMBER) sends a message to the bot's WhatsApp number, and use menu. Do not chat from the bot phone itself; send from the admin phone.

## Menu
1 New order: name, phone, address, product, quantity, product total, delivery charge, status.
2 Recent orders; 3 pending; 4-7 update status; 8 search customer phone; 9 search order by ID/phone; 10 summary.
Status update format is prompted, e.g. `1001 6` (Return). Status codes: 3 Pending, 4 Confirmed, 5 Delivered, 6 Return, 7 Cancelled.

This is a basic build, not audited production software. JSON storage; use backups and avoid sensitive data. Render free services may not support persistent disks/always-on reliably.
