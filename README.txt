SETUP (Firebase)
1. console.firebase.google.com > create a project > add a Web app > copy the config into firebase-config.js
2. Build > Authentication > enable Email/Password > Users > add an admin account (email + strong password)
3. Build > Firestore Database > create database > Rules tab > paste firestore.rules
   (replace REPLACE_WITH_ADMIN_EMAIL with the admin email) > Publish
4. Hosting: npm i -g firebase-tools; firebase login; firebase init hosting (public folder = this folder); firebase deploy
5. Open /admin.html, sign in, and add apps. Statistics appear in the admin panel.
