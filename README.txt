QUICKKART FIREBASE WEBSITE — SETUP

Files
- index.html: customer website + admin panel, connected to your Firebase project.
- firestore.rules: secure Firestore rules.
- README.txt: these instructions.

IMPORTANT
This is a Firebase-connected starter website. It needs hosting and Firebase setup before real customers can use it. Do not use Firestore "test mode" or allow read, write: if true.

1) Enable Phone Authentication
Firebase Console → Authentication → Sign-in method → Phone → Enable.
For real SMS, add your website hosting domain under Authentication → Settings → Authorized domains. Firebase localhost may be authorized automatically for local testing; hosted domain must be added.

2) Apply Firestore rules
Firebase Console → Firestore Database → Rules.
Replace the current rules with the full contents of firestore.rules, then click Publish.
These rules do not allow public order reads or customer writes to other users' orders.

3) Deploy the website
Recommended: Firebase Hosting.
- Install Node.js on a computer.
- Install Firebase CLI: npm install -g firebase-tools
- In the folder containing index.html: firebase login
- firebase init hosting (choose existing project quick-kart-2d71d; public directory "."; configure as single-page app: No; do not overwrite index.html)
- firebase deploy --only hosting
If using another static host, upload index.html and add its domain to Firebase Authentication → Authorized domains.

4) Make your owner account an admin
- Open the deployed website.
- Sign in using your owner phone number and OTP.
- In Firebase Console → Firestore → Data → Start collection (if needed), create collection named admins.
- Add a document whose Document ID is EXACTLY your signed-in Firebase Authentication UID.
- Add field: active (boolean) = true.
- Do not share your OTP. Admin rights are granted only by creating this record in your own Firebase project.
- Reload the website; Admin tab should show Admin verified.

5) Add products
After admin verification, use Admin → Add product. Products are saved in Firestore and appear in the customer catalogue.

Current limits
- Checkout supports Cash on Delivery only. Online payment gateway is not integrated.
- No delivery-boy app, live GPS tracking, stock control, coupons, push notifications, or automatic WhatsApp/SMS order alerts yet.
- Admin can view all orders and add products. Order status update UI is not yet included.
- Phone OTP may require billing/quota configuration and may be blocked by SMS limits or region settings.
- Firestore security rules must be published before using the live app.
