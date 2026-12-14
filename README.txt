WEDDING SEATING WEBSITE - GITHUB PAGES

Files in this package:
- index.html: your colourful wedding seating website, connected to your Firebase project.
- firestore.rules: rules limiting writes to your one admin UID.

BEFORE UPLOADING TO GITHUB:
1. In Firebase Authentication, make sure Email/Password is enabled and your admin user exists.
2. In Firestore Database > Rules, publish the supplied firestore.rules. It permits public reads for guest lookup and writes only from the admin UID configured for this project.
3. In Firebase Authentication > Settings > Authorized domains, add your GitHub Pages domain after it is created (for example, yourusername.github.io).
4. Create a GitHub repository and upload index.html to the repository root.
5. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
6. Open the published website. Use Admin Login at the bottom and sign in with the admin email/password you created in Firebase Authentication.

The first successful admin login initializes the Firestore seating document with the current seating data if it does not already exist. Later edits are saved to Firestore and become visible to guests.

SECURITY: Do not share the admin password. Do not enable public account creation.
