# ZAMBASULTA Connect Market — MVP Foundation

**Bridging Businesses, Building Trust**  
Regional marketplace for Zamboanga City, Basilan, Sulu and Tawi-Tawi.

This repository preserves the existing sailboat-inspired storefront and adds the first Firebase integration foundation: buyer registration/login, account profiles, password reset, and a seller-application submission workflow.

## Current implementation status

### Included
- Responsive storefront based on the approved ZAMBASULTA prototype.
- Existing brand palette and sailboat-inspired identity preserved.
- Product search, category/location filters, sample product details and demo cart.
- Firebase modular Web SDK initialization.
- Firebase email/password buyer registration and sign-in.
- Firestore user profile creation with buyer-only initial role.
- Password reset email flow.
- Seller application submission for authenticated users.
- Initial Firestore and Storage security rules.
- Firebase Hosting configuration.

### Not yet implemented
- Live product CRUD and inventory.
- Secure product image upload UI.
- Seller approval/admin role assignment interface.
- Real checkout, payments, PSP webhooks, seller payouts or wallet ledger.
- Server-side order creation and order status transitions.
- Refunds, delivery integrations, messaging, calls, reviews and dispute management.
- Private seller verification document upload.
- Production privacy/legal review, monitoring, backup and recovery configuration.

All displayed products are illustrative sample listings. The cart is a browser-only demo and does not create an order or charge a customer.

## 1. Requirements

- A GitHub repository.
- A Firebase project controlled by the project owner.
- Firebase Authentication with Email/Password enabled.
- Cloud Firestore database created.
- Firebase Storage enabled if product image uploads are added later.
- Node.js is optional for local static preview; Python 3 or another static server is sufficient.

## 2. Configure Firebase

1. Open Firebase Console and select the correct ZAMBASULTA project.
2. Register a Web App in Project settings.
3. Copy the Web App configuration.
4. Open `src/firebase/config.js` and replace every `YOUR_...` placeholder with the actual values.
5. In Firebase Authentication, enable **Email/Password**.
6. Create the Firestore database.
7. Review `firestore.rules` and `storage.rules` before deploying them.

The Firebase Web App config is intended for browser use; it is not an Admin SDK credential. Never put service-account JSON, private keys, or Admin SDK credentials in this repository.

## 3. Run locally

Because this project uses JavaScript ES modules, serve it over HTTP rather than opening `index.html` directly.

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

Without Firebase configuration, the storefront remains viewable but account actions will explain that Firebase setup is required.

## 4. Deploy Firebase rules and hosting

Install the Firebase CLI:

```bash
npm install -g firebase-tools
firebase login
```

Copy `.firebaserc.example` to `.firebaserc` and replace the project ID with the actual Firebase project ID. `.firebaserc` is ignored by Git.

Review the rules, then deploy:

```bash
firebase deploy --only firestore:rules,storage
firebase deploy --only hosting
```

Do not deploy to a project until you have confirmed its project ID and ownership.

## 5. GitHub upload

Upload the contents of this folder to the repository root. Do not upload:
- `.firebaserc` (local project selection)
- Firebase service-account keys
- Admin SDK credentials
- private verification documents
- local secrets or personal data

Suggested commit message:

```text
feat: establish ZAMBASULTA marketplace MVP foundation
```

## Security notes

- New accounts receive only the `buyer` role. A user cannot grant themselves seller or admin privileges through the client.
- Seller applications are created with `pending` status. Approval must be performed by an authorized administrative workflow.
- Seller product creation is restricted to a verified seller identity. The seller approval/custom-claims workflow still needs to be built and tested.
- Payment, refund, settlement, wallet-ledger and audit-log writes are not permitted from the client.
- Verification document storage is denied by default until a private upload workflow and retention policy are implemented.
- Firestore rules are a starting baseline, not a substitute for a complete security review and emulator tests.

## Project structure

```text
.
├── index.html
├── styles.css
├── app.js
├── src/
│   └── firebase/
│       ├── config.js
│       ├── client.js
│       ├── auth.js
│       └── seller.js
├── firestore.rules
├── storage.rules
├── firebase.json
├── .firebaserc.example
├── .gitignore
└── README.md
```

## Development rule

Preserve the approved ZAMBASULTA identity and existing working features. Do not describe a planned integration as operational until it has been implemented, tested, and reviewed.
