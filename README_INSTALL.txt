RASM 360 PRO — INSTALLABLE WEB APP

CONTENTS
- RASM360_PRO_Timetable_Generator.html: updated application
- manifest.webmanifest: app name, icon and display settings
- service-worker.js: basic app-shell/offline navigation support
- icons/: install icons

IMPORTANT HOSTING REQUIREMENTS
1. Upload all files and the icons folder together, preserving this folder structure.
2. Host the app over HTTPS (or localhost for testing). Opening the HTML directly as file:// will NOT show the install prompt.
3. Open the hosted HTML page in Chrome or Edge. After the browser recognises the PWA requirements, the app will show its Install app prompt when the browser permits it.
4. On iPhone/iPad, open the site in Safari, tap Share, then Add to Home Screen.

The installable app still needs an internet connection for Firebase login, Firestore, email verification and other cloud features. The service worker caches the app shell for navigation fallback; it does not make Firebase services work offline.

If your app is hosted in a subfolder, keep the HTML, manifest, service worker and icons together in that same folder.
