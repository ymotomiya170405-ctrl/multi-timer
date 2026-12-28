# Multi Timer — iPhone Web App

## Included
- Multiple independent countdown timers
- Custom timer names
- Custom tags with colors; multiple tags per timer
- Individual start/pause/reset/edit/delete
- Start all / pause all
- Local-only persistence using browser localStorage
- Completion history and tag-based completed-time totals
- PWA manifest and offline cache

## Deploy so iPhone Safari can install it
A PWA must be served from an HTTPS website. Opening the HTML as a local file is not enough for reliable home-screen installation.

Simple option: GitHub Pages
1. Create a GitHub account (if needed) and a new public repository, e.g. `multi-timer`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In repository Settings > Pages, select deploy from branch `main`, folder `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the HTTPS URL.
5. Open that URL in Safari on iPhone.
6. Tap Share > Add to Home Screen. If offered, enable “Open as Web App”, then tap Add.

## Data and privacy
Timer, tag, and history data are saved only in this browser on this iPhone via localStorage. Clearing Safari website data or removing the web app may remove the data. This version does not sync to iCloud or other devices.

## Important iOS behavior
The countdown is calculated from an absolute end time, so the displayed remaining time catches up when you return to the app after it was backgrounded. However, a web page cannot guarantee code execution while suspended. This starter does not schedule reliable native iOS notifications or alarms when the app is closed. For dependable background alarms, a native iOS app or a server-backed push-notification design is needed.

## Note
This is a deployable starter web app, not an App Store app. It has not been tested on the user's particular iPhone/browser.
