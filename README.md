# DineFlow

QR ordering, kitchen board, waiter app and owner dashboard on one live Firebase database.
Plain HTML, CSS and JavaScript. Bootstrap 5.3 is used for the landing page and staff apps. No build step.

## Who does what

| App | Folder | Does |
|---|---|---|
| Guest | `public/customer/` | Opens from the table QR. Orders, tracks, calls a waiter, asks for the bill |
| Kitchen | `public/kitchen/` | New order > Accept > Start cooking > Mark ready |
| Waiter | `public/waiter/` | Ready-food alerts, guest requests, tables, Mark served |
| Owner | `public/admin/` | Sales, orders, billing, menu, categories, tables and QR, staff, reports, settings |

## Try it with demo data

    npm install
    npm run serve

Open http://localhost:5000. While `public/js/firebase-config.js` has an empty `apiKey`, everything runs on sample data in your browser.

## Connect Firebase

1. Create a project at https://console.firebase.google.com. Cloud Functions needs the **Blaze** (pay as you go) plan. Set a budget alert.
2. **Authentication > Sign-in method**: turn on **Email/Password** and **Anonymous** (guests use anonymous sessions).
3. **Firestore Database**: create it in production mode, in `asia-south1` (Mumbai). **Storage**: turn it on.
4. **Project settings > Your apps > Web**: register an app. Copy its config into `public/js/firebase-config.js`. These values are not secrets. Never put a service-account key in this project's `public` folder.
5. In a terminal:

       npm install
       npx firebase login
       npx firebase use --add
       npm --prefix functions install
       npm run test:logic
       npm run test:rules
       npm run deploy

   `test:rules` needs Java 21 or newer. Do not go live until it passes. If the deploy asks to let Storage rules read Firestore, say yes.
6. Open `https://YOUR-PROJECT.web.app/admin/`, press **Create a restaurant** and sign up. That account is the owner.
7. Set `ALLOW_SIGNUP = false` in `functions/index.js` and deploy again, so nobody else can sign up.
8. Add tables, print the QR codes, add kitchen and waiter accounts under **Staff**, and place a test order.

Demo data disappears as soon as the config is filled in. Every number on the dashboard is then worked out from your real orders and payments.

## How it is protected

- Phones and staff screens cannot write orders, bills, tables or staff. `firestore.rules` has no write rule for them. They ask the `api` Cloud Function, which checks the role and then writes.
- Prices, tax and availability are read from the menu on the server. The price on the phone is only compared, so a guest is told if it changed.
- Each order has a key, so a double tap makes one order.
- A bill can only be made once every order is served or cancelled. Payment must match the bill exactly, and fails if the table ordered again after the bill was made.
- Paying closes the table visit. Old links cannot order until the QR code is scanned again.
- Turning a staff account off blocks it in the database, disables the login and signs it out.

## Payments

The owner records UPI, card or cash after checking the money arrived. UPI and card need a reference number. DineFlow does not talk to a bank, so it cannot confirm a UPI payment by itself. For automatic confirmation, add a gateway such as Razorpay with a signed webhook that calls the same `recordPayment` rule.

## Files

    public/js/logic.js         order, billing, table and staff rules (copied to functions/ on deploy)
    public/js/store.js         the data layer all apps use: Firebase, or the demo
    public/js/demo.js          demo database and sample sales
    public/js/brand.js         the DineFlow logo, drawn once and used by every app
    public/css/brand.css       fonts (Manrope, Marcellus), colours and motion, loaded by every app
    public/css/global.css      staff apps and landing page; then one file per app
    public/credits.html        photo credits. Keep it online while you use the sample photos
    public/js/customer.js, customer-store.js, kitchen.js, waiter.js, admin.js, billing.js, qr.js, auth.js, ui.js
    functions/index.js         the Cloud Function
    firestore.rules, storage.rules
    tests/                     logic tests (no setup) and rules tests (Firestore emulator)

Database, all under `restaurants/{id}`: `categories`, `menuItems`, `tables`, `orders`, `notifications` (guest requests), `payments` (bills), `staff`, `guests`, `sessions`. Top level: `users`, `tableCodes`.
