# Spend Tracker PWA

This package converts the existing Spend Tracker page into an installable Progressive Web App (PWA).

## Files
- `index.html` – current Spend Tracker frontend, including the latest sync-error fix and four-month daily trend hover details
- `manifest.webmanifest` – install name, display mode, theme and app icons
- `service-worker.js` – caches the app shell and local assets
- `icons/` – 192px and 512px app icons, including a maskable icon

## GitHub Pages deployment
1. Back up the current repository `index.html`.
2. Upload/replace `index.html` from this package.
3. Upload `manifest.webmanifest` and `service-worker.js` to the same directory as `index.html`.
4. Upload the complete `icons` folder.
5. Commit and push. Keep the files in the same directory structure.
6. Open the GitHub Pages URL over HTTPS and refresh once or twice.

Do not upload only the HTML: the manifest, service worker and icons are required.

## Install
- Android (Chrome): open the site, use the menu's **Install app** item, or Chrome's install prompt.
- iPhone/iPad (Safari): open the site, tap Share, then **Add to Home Screen**.
- Desktop Chrome/Edge: use the browser install icon/menu.

## Sync and offline behavior
- Google Sheets and Apps Script remain the source of truth; no backend change or redeployment is needed.
- The service worker does not intercept cross-origin Google Apps Script requests. Normal cloud synchronization still requires internet access.
- The app shell and local assets are cached so the page can open offline after its first successful visit. This package does not add an offline expense queue; adding/syncing new expenses while offline is not guaranteed and should be done after reconnecting.
- The PWA must be served over HTTPS. GitHub Pages provides HTTPS.

## First install test
1. Open the live GitHub Pages URL.
2. Confirm the page loads and the sync status connects to Google Sheets.
3. Install the app.
4. Open it from the new home-screen icon.
5. Add a small test expense while online and verify it appears in Google Sheets.
