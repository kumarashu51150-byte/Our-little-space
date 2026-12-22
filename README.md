# Our Little Space

A small two-account chat starter with text, image uploads, voice notes, and basic 1:1 WebRTC video calling.

## Important limitations
- This is starter code, not a professionally audited private messenger.
- Firebase project configuration and security rules must be completed before deployment.
- The two authorised Firebase Authentication UIDs must be inserted into BOTH rules files.
- Video calling uses a public STUN server only. Some networks require a TURN server; reliable TURN service may cost money.
- Firebase free-tier quotas can be exceeded. Review current pricing, data retention, and privacy settings before use.
- The app does not provide end-to-end encryption. Do not use it for highly sensitive conversations.
- Both people should knowingly agree to use it. Do not use it to bypass another person's safety or household rules.

## Setup
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App and copy its config into `index.html` where `PASTE_...` appears.
3. In Firebase Authentication, enable Email/Password.
4. Create exactly two accounts (one for AJINKYA and one for DRASHTI). Use passwords known only to the respective account holder.
5. Copy each account's Firebase UID from Authentication > Users.
6. Replace `PASTE_AJINKYA_UID` and `PASTE_DRASHTI_UID` in `firestore.rules` and `storage.rules`.
7. Create a Firestore database, then publish `firestore.rules`.
8. Enable Firebase Storage, then publish `storage.rules`.
9. Enable Firebase Hosting and install Firebase CLI:
   `npm install -g firebase-tools`
10. In this folder run:
   `firebase login`
   `firebase init hosting`
   Choose the existing project and set the public directory to `.`. Configure as a single-page app: No.
11. Deploy:
   `firebase deploy --only hosting,firestore:rules,storage`

## Before using
- Test login for each account and verify a third account is denied by the rules.
- Test image uploads, microphone permission, and video call on two devices.
- Use HTTPS (Firebase Hosting provides it). Camera and microphone require a secure context.
- Set a strong password and enable account recovery safely.
- For production, add App Check, abuse protections, file type validation, upload quotas, and a TURN server.
