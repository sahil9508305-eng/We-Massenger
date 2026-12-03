# We Massenger

A responsive chat website starter for GitHub Pages. Firebase provides account login and real-time chat; WebRTC provides one-to-one audio/video calling.

## Features
- Email/password registration and login
- Search registered users by exact email
- Private one-to-one text conversations
- Live message updates through Firestore
- One-to-one audio/video call signaling with WebRTC
- Responsive desktop and mobile layout

## Required setup (one time)
GitHub Pages only hosts the website. To make accounts, messages and calls work, connect a Firebase project:

1. Open https://console.firebase.google.com/ and create a Firebase project.
2. Go to **Authentication → Sign-in method** and enable **Email/Password**.
3. Go to **Firestore Database** and create a database.
4. Open **Project settings → Your apps → Web app**. Register a web app and copy its Firebase configuration.
5. In this repository, open `app.js` and replace the placeholder values in `firebaseConfig` with your Firebase Web App config. Do not add an Admin SDK key or service-account JSON.
6. In **Firestore → Rules**, paste the contents of `firestore.rules` and click **Publish**.

## Publish with GitHub Pages
1. Open this repository's **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Wait for the deployment to finish, then open https://sahil9508305-eng.github.io/We-Massenger/.

## Test with two accounts
1. Open the website in two browsers/devices.
2. Create two accounts using different email addresses.
3. From one account, search the other account's exact email and press **Message**.
4. Send a message. Open the other browser to confirm it appears.
5. Start a call. Both users must allow microphone/camera permissions.

## Important
- Firebase config is public client configuration; Firestore Rules protect the database. Never publish Firebase Admin credentials.
- The included rules are a starter, not a production security audit. Review and test them before public launch.
- WebRTC requires HTTPS and browser camera/microphone permission. A public STUN server is included; a TURN service may be needed on some mobile/carrier/corporate networks for reliable calls.
- This version does not yet include image/file messages, push notifications, group chats, password reset, blocking/reporting or abuse moderation.
- Firebase usage may incur charges depending on traffic and selected services. Check Firebase pricing before a large launch.
