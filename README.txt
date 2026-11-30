DAILY PROGRESS — HABIT TRACKER

Files:
- index.html: the app
- manifest.webmanifest and sw.js: install/offline support

QUICK TEST
Open index.html in a modern browser. Habit completion is stored in that browser.

USE ON IPHONE AND COMPUTER
To install it as an app on both devices, publish this folder to an HTTPS static host (for example GitHub Pages):
1. Create or sign in to GitHub.
2. Create a new public repository, e.g. daily-progress.
3. Upload index.html, manifest.webmanifest and sw.js to the repository root.
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. Open the generated https://...github.io/... address on your iPhone in Safari. Tap Share > Add to Home Screen.
6. Open the same address on your computer and bookmark it or install it from the browser's install option if offered.

IMPORTANT DATA NOTE
This first version stores data locally in each browser. It works on both phone and computer, but data does NOT automatically sync between them. Use Settings > Export backup on one device and Import backup on the other to transfer your records. Automatic cross-device sync requires connecting a cloud database and configuring an account.

DAILY RESET
The app uses the device's local calendar date as the daily key. When the date changes, a fresh day is created; previous dates remain in History. There is no destructive midnight deletion.

SOURCE HABITS
The starter categories and habit names are based on the uploaded DAILY spreadsheet. You can add or remove habits in the Today view. Targets are shown where the spreadsheet supplied them; some source labels were ambiguous and are preserved as written.
