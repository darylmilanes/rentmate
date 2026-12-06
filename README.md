# RentMate v1.0 foundation
Static PWA, Firebase Auth and Firestore. No public registration. No real tenant data in GitHub.
1. Fill firebase-config.js with the Firebase web app configuration.
2. Enable Email/Password internally; publish firestore.rules in Firebase console (review existing rules first).
3. In Firebase Authentication manually create an account with a random lowercase alphanumeric identifier (8–40 characters) followed by @rentmate.invalid and a unique random password of at least 16 characters. Use cryptographically random credentials. Login code is identifier:password. Never commit codes.
4. Create admins/{admin Auth UID} in Firestore console. For each tenant create a separate Auth account and register its UID from the landlord dashboard. Revoke old tenant access and disable their Auth account in console. Never reuse a UID.
5. Enable GitHub Pages main/root. Test with separate landlord and tenant accounts before entering real data.
This foundation records payments, reminders, FAQs and maintenance requests. Contract PDF storage, automatic schedules, in-app account provisioning and receipt generation are not implemented. No live Firebase or device tests performed. Service worker caches only static assets; data requires connectivity.
