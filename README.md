# Medi Finder

Medi Finder has a medicine-seeker experience, a pharmacy inventory dashboard, and a small administrator review queue. The app uses Express, MongoDB, and server-side sessions.

## Run locally

1. Make sure MongoDB is running locally (the default connection is `mongodb://127.0.0.1:27017/medi_finder`).
2. Copy `.env.example` to `.env`.
3. Set a long, unique `SESSION_SECRET` and a private `ADMIN_EMAIL` / `ADMIN_PASSWORD` in `.env`.
4. Run `npm install`, then `npm start`.
5. Open `http://127.0.0.1:3000`.

The administrator review page is at `/admin.html`. Use the administrator credentials from `.env`; verify pharmacy details and license information independently before approving a pharmacy.

To populate a local development database with clearly marked example listings, run `npm run seed:demo`, then search for a medicine such as `Paracetamol` with PIN `560001`. Demo records are not real pharmacies, contacts, prices, or stock, and are excluded from the homepage's featured pharmacies. The seed command refuses production mode and non-local MongoDB hosts.

## Account and inventory behavior

- Sign-up offers a medicine-seeker account or a pharmacy account.
- Passwords are hashed with bcrypt; login state is stored in MongoDB-backed HTTP-only sessions.
- Pharmacy accounts begin in `pending` status. They can prepare inventory, but it does not appear in public search until an administrator approves the pharmacy.
- Pharmacy stock changes are recorded with the inventory item. The dashboard shows current units, cumulative stock additions, and recent activity.
- User profile details, recent searches, and favorites are stored in MongoDB.
- Public search groups pharmacies by the first three digits of the entered PIN code. Exact travel distance is not available.

Pharmacy-submitted prices and stock are not independently verified or guaranteed to be current. Users should contact the pharmacy before relying on a listing. This app does not process orders or replace professional medical advice.

## Production notes

Before deploying, set `NODE_ENV=production`, use HTTPS, use a unique secret and restricted MongoDB credentials, and configure a real email-verification and password-recovery service. The administrator approval page is intended for a trusted operator.
