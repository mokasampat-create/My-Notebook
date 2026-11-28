MY NOTEBOOK - PWA package (version 1.3)
=======================================

FILES (upload ALL of them, in the same folder, to the root of your website)
  index.html            the app
  privacy.html          Privacy Policy page
  manifest.webmanifest  app name, colours, icons
  sw.js                 offline support (service worker)
  icon-192.png, icon-512.png, icon-maskable-512.png
  README.txt            this file (you do not need to upload it)

BEFORE YOU PUBLISH - REPLACE THESE PLACEHOLDERS in privacy.html
  [YOUR NAME OR COMPANY]   appears 2 times
  [YOUR EMAIL ADDRESS]     appears 2 times

PRIVACY POLICY URL (fill in after hosting, then paste it into Play Console)
  Netlify:       https://YOUR-SITE-NAME.netlify.app/privacy.html
  GitHub Pages:  https://YOUR-USERNAME.github.io/YOUR-REPO/privacy.html
  Your URL: ______________________________________________

IF YOU CHANGE ANY FILE LATER
  Open sw.js and change my-notebook-v2 to my-notebook-v3 (and so on),
  so phones download the new version.

PLAY STORE CHECKLIST (you must do these yourself)
  [ ] Host the app on HTTPS and check "Install app" appears in Chrome
  [ ] Replace placeholders in privacy.html and re-upload it
  [ ] Package at pwabuilder.com (enter your hosted link, choose Android)
  [ ] Play Console developer account (fee and identity verification apply)
  [ ] Store listing: name, short description, full description, 512x512 icon,
      feature graphic 1024x500, at least 2 phone screenshots
  [ ] Privacy Policy URL from above
  [ ] Data safety form: answer from what the app really does. This version
      has no accounts, no analytics, no ads, no microphone, and sends no
      notes off the device. Check Google's current definitions of
      "collected" and "shared" before you submit.
  [ ] Content rating questionnaire (answer honestly; no user-generated
      content is shared between users)
  [ ] Closed test for new personal accounts: 12 testers for 14 days in a row
      before you can apply for production access (check current rules)
  [ ] Keep your signing key and passwords private; use Play App Signing
