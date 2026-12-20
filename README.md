# Coco Mango — Daily Closing App

A free, mobile-first, offline-capable daily closing app. It uses plain HTML/CSS/JavaScript, IndexedDB and a PWA service worker. No account, backend, paid API or subscription is required.

## Files
- `index.html` — app screens
- `styles.css` — responsive design
- `app.js` — stock math, expenses, report history, exports and local storage
- `manifest.webmanifest` — installable PWA settings
- `sw.js` — offline app-shell cache
- `icons/` — app icons

## Important calculation
Available = Opening + Added  
Sold = Opening + Added − Closing − Damaged − Staff consumption  
Product revenue = Sold × fixed selling price  
Net profit = Total sales revenue − Total expenses

The app blocks finalisation when stock values are invalid or the closing/damaged/staff quantities exceed available stock. Empty inputs are treated as zero.

## Deploy from an Android phone using GitHub Pages
1. Download and extract `coco-mango-app.zip` on your phone.
2. Sign in or create a free account at https://github.com.
3. Create a new **public** repository named `coco-mango` (public repositories can use GitHub Pages free).
4. Open the repository in Chrome. Choose **Add file → Upload files**.
5. Upload the contents of the extracted folder (the files and `icons` folder, not the outer folder itself). Commit the upload to the `main` branch.
6. In the repository, open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`, then Save.
8. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/coco-mango/`.
9. Open that HTTPS URL in Chrome on Android. Test a sample report first.

## Install on Android
1. Open the published URL in Chrome.
2. Open Chrome's three-dot menu.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm. Launch Coco Mango from the home screen.

## Updating the app
1. Make the code changes in the GitHub repository using GitHub's mobile website or github.dev.
2. Commit the changes to `main`.
3. Reopen the app online. If it still shows an old version, close it fully and reopen; the service worker updates its cache on a new visit. For a major cache change, increment the cache name in `sw.js` (for example, `coco-mango-v3`).

## Data and backup
- Reports are stored in IndexedDB in the browser profile on this device.
- They do **not** automatically sync to another phone or browser.
- Export JSON regularly from Settings and store the backup somewhere safe.
- Restore imports reports and drafts; matching report dates are replaced.
- Clearing Chrome site data can delete locally stored reports. A JSON backup is the recovery path.

## PDF / sharing
Open a saved report and use **Print / PDF**. In Android's print dialog choose **Save as PDF**. Share uses Android's native share sheet when supported; otherwise it copies a text summary. CSV exports the detailed report.

## Free lifetime operation notes
The source code has no paid dependencies or runtime API calls. GitHub Pages currently offers free static hosting for public repositories. Hosting policies and account terms can change, so no third party can guarantee a service will remain free forever. The app itself can continue to run from a local copy in a compatible browser, but the hosted URL and install experience depend on HTTPS hosting.
