# Deployment Guide — Kapuganti Prasad International Educator Portfolio

This package contains your complete, production-ready portfolio website (`public/index.html`), high-resolution ocean/science visuals (`public/images/`), and your compiled recruitment CV (`public/downloads/Kapuganti_Prasad_CV.pdf`).

## Option 1: Fastest Zero-Code Public HTTPS Hosting (Netlify Drop — 60 Seconds)
1. Unzip `kapuganti-prasad-portfolio-site.zip`.
2. Visit https://app.netlify.com/drop and sign in (free).
3. Drag and drop the **`public/`** folder onto the page.
4. Netlify immediately publishes a live public HTTPS URL (e.g., `https://kapuganti-prasad-educator.netlify.app`), and you can attach any custom domain in **Domain Management**.

## Option 2: Firebase Hosting (Google Cloud — Custom Domain & Global CDN)
1. Install Node.js (https://nodejs.org) and Firebase CLI:
   ```bash
   npm install -g firebase-tools
   firebase login
   ```
2. Create a Firebase project in https://console.firebase.google.com and copy `.firebaserc.example` to `.firebaserc`, replacing `YOUR-FIREBASE-PROJECT-ID` with your project ID.
3. From the unzipped project folder, run:
   ```bash
   firebase deploy --only hosting
   ```
4. Firebase will print your live public HTTPS URL (`https://<project-id>.web.app`). Connect a custom domain under **Hosting -> Add custom domain**.

## Option 3: Vercel
1. Push this folder to a GitHub repository, or run `npx vercel --prod` from inside the folder.
2. Vercel automatically detects `vercel.json` and publishes `public/` over HTTPS.

## Optional Personalisation Before Publishing
- **Add Your Studio Portrait**: Save your real professional portrait as `public/images/portrait.jpg` and replace the `KP` monogram block in `public/index.html`.
- **Enable Automatic Contact Form Emails**: Sign up free at https://formspree.io, create a form pointing to `pkscintec@gmail.com`, and add `action="https://formspree.io/f/YOUR_ID" method="POST"` to `<form id="contact-form">` in `public/index.html` (currently falls back cleanly to a pre-filled `mailto:` link with honeypot spam protection).
- **Add Redacted Certificate Scans**: If you wish to show scanned certificate images publicly, mask private registration numbers first and add them to `public/certificates/`.
