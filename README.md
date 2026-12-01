# LinkPadi

Flutter web app with a small Node.js service for administrator access and the registration-fee recipient account.

## Run the secure web service locally

The admin and recipient-account features require Node.js and must be served by this service (the Flutter development server alone does not provide the API).

1. Build the web app with `flutter build web`.
2. In PowerShell, set a private password and a fresh encryption key in the same terminal session. Choose your own unique password; do not commit it. Generate the key with:

   ```powershell
   $env:ADMIN_PASSWORD = 'choose-a-unique-password-of-at-least-16-characters'
   $env:RECIPIENT_ENCRYPTION_KEY = node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   $env:COOKIE_SECURE = 'false'
   $env:APP_ORIGIN = 'http://127.0.0.1:8080'
   npm start
   ```

3. Open `http://127.0.0.1:8080` in Edge. Tap the profile icon 12 times to open admin sign-in. The administrator can set or remove the recipient account there.

The recipient number is encrypted at rest under `server/private/` (excluded from Git). Keep `RECIPIENT_ENCRYPTION_KEY` safe and backed up: losing it makes the stored number unrecoverable. For production, build the Flutter web app and deploy the Node service in the same origin, use HTTPS, set `COOKIE_SECURE=true`, set `APP_ORIGIN` to the exact HTTPS site origin, and provide secrets through the hosting provider's secret manager. Attach persistent private storage for `PRIVATE_DATA_DIR`; this file-backed version should run as a single service instance. The host can use `GET /api/health` as its health check. A payer can see the account number only after explicitly requesting/copying the payment details; it cannot be hidden from someone who needs to pay it. Set the current recipient number once through the authenticated admin page; it is not embedded in the client bundle.

Receipt uploads are encrypted at rest and available only in the authenticated admin inbox. Users can check an upload's review status with a per-receipt random ID kept in their browser session. Run `npm test` for an API smoke test covering admin sign-in, recipient add/remove and same-origin disclosure, private receipt upload/view, and the admin-to-user status round trip.
