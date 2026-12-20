RUN LIKE A PRO — Coman 90 (PWA prototype)

FILES
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icon-192.png / icon-512.png: app icons

INSTALLATION
This folder must be hosted on an HTTPS website before it can be installed as a web app.
On iPhone: open the HTTPS address in Safari, tap Share, then Add to Home Screen.

IMPORTANT LIMITATIONS
- This is a prototype, not an App Store app.
- The 0–69 minute labels use the minute-level dominant movement categories extracted from the user's Coman analysis.
- Minute 70–72 is marked as uncertain/partial; 73–90 is a designed recovery finish, not Coman tracking.
- Speech prompts are best-effort while the app is active. iOS may suspend web apps or speech when locked/backgrounded. Do not rely on it for guaranteed headphone coaching with the screen locked.
- A screen wake lock is requested where the browser supports it; iOS support varies. Keep the screen awake during sessions unless tested on the target device.
- GPS tracking is not included in this build.
