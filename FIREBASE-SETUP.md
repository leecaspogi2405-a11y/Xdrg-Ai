# Xdrg AI — Firebase setup (Authentication + Firestore + Storage)

The web Firebase config is in `public/index.html`. Firebase web config is not a secret; protect resources with Authentication and Security Rules. Keep the OpenAI secret key only in the server `.env` file.

## 1. Enable Authentication
1. Open https://console.firebase.google.com/ and select `xdrg-ai`.
2. Build → Authentication → Get started.
3. Sign-in method → enable **Email/Password** → Save.

## 2. Create Cloud Firestore
1. Build → Firestore Database → Create database.
2. Choose a location.
3. In Firestore → Rules, publish the contents of `firestore.rules` from this project.

The rules restrict users to their own `users/{uid}/chats` and `users/{uid}/images` documents.

## 3. Enable Firebase Storage
1. Build → Storage → Get started.
2. Finish bucket setup. Some Firebase projects may require the Blaze billing plan for Storage; check the console's current requirements before enabling billing.
3. Open Storage → Rules and publish the contents of `storage.rules` from this project.
4. In the app, sign in, generate an image, then tap **Save to Firebase Storage**. It uploads the image under `users/{your-uid}/images/` and records its URL/prompt in Firestore. The My Images gallery loads your saved image records.

## 4. Run the app
1. Copy `.env.example` to `.env` and put your OpenAI key in `.env` (never in the HTML).
2. Run `npm install`, then `npm start`.
3. Open `http://127.0.0.1:3000`.
4. Create an account, test chat, generate an image, then save it.

## Important security notes
- Firebase web config is client-side config, not a replacement for security rules.
- OpenAI API endpoints in this starter do not yet verify Firebase ID tokens server-side. Do not deploy this backend publicly until Firebase ID-token verification and per-user usage limits are added.
- Storage rules restrict uploads to the signed-in user's folder and images under 10 MB.
- Generated image upload and cloud history have not been tested against your actual Firebase project. Verify each in the console.
