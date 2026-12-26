MY PRODUCTION MANAGER — VERSION 2.0

FILES
- index.html: app
- manifest.webmanifest: installable web app metadata
- sw.js: service worker for notification click handling

HOW TO TEST
1. Upload the complete folder contents to an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the hosted HTTPS URL in Chrome on Android.
3. Tap "Enable notifications" and allow permission.
4. Tap "Send test notification" to check notification permission.
5. Add a task with a reminder time. Keep the app open to receive the timed reminder.

IMPORTANT LIMITATION
This static version can issue scheduled reminders while its page is running. A service worker alone cannot wake itself at an arbitrary future time. Reliable notifications after the browser/app is fully closed require a push server (Web Push with VAPID), a stored push subscription, and a server-side scheduler. This package does NOT claim closed-app alarms are working yet.
Data is currently stored locally in the browser; no cloud sync or login is included.
