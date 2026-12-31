# RHB Cashback Tracker

## Deploy it for an iPhone Home Screen shortcut

This is a static Progressive Web App. It stores entered spending in the browser on the device; it does not send spending data to a server.

1. Extract `rhb-spending-dashboard.zip`.
2. Publish the contents of this folder to a static HTTPS host, such as a GitHub Pages repository. Keep `index.html`, `manifest.json`, `sw.js`, and `icon.svg` together in the published root.
3. Open the published HTTPS page in **Safari** on the iPhone.
4. Tap **Share** → **Add to Home Screen**. If shown, enable **Open as Web App**, then tap **Add**.

A hosted HTTPS URL is required for reliable service-worker/offline PWA behavior. The HTML file can also be opened directly for basic use, but the Home Screen web-app installation requires hosting. This package does not itself create a public website or publish your spending data.

## Notes
- Data is saved locally by month in Safari's browser storage.
- Use Export CSV to keep a backup.
- Cashback estimates are based on the published card rates and category caps. Confirm MCC eligibility and exclusions with RHB.
