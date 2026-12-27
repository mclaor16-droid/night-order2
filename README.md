# Night Order Builder

A static, offline-capable web app prepared for GitHub Pages and mobile home-screen installation. The Master selects conditions from editable dropdown databases, adds ship-specific notes, generates a draft, edits it, and saves the complete order and its inputs.

## Run offline

Extract the package and open `index.html` in Edge or Chrome.

## Condition database and saved orders

Open **Condition database** to add, edit, or delete dropdown entries and their generated wording. Current form entries save in the browser on this device. Use **Save order and inputs** to save an order snapshot and its inputs; choose it later from the saved list to load or delete it. Use **Export database backup** and **Import database backup** to transfer the database and saved orders to another device.

## Publish on GitHub Pages

1. Create a GitHub repository named `night-order2`.
2. Upload the contents of this folder to the repository root. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`, and `.nojekyll` together at the top level.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Open the published HTTPS link once while online so the app can install and cache its files.

## Install on Android

Open the published link in Chrome, tap **⋮**, then **Install app** or **Add to Home screen**.

## Install on iPhone or iPad

Open the published link in Safari, tap **Share → Add to Home Screen**, then **Add**.

## Safety and privacy

Condition templates and saved orders stay in browser storage on that device unless you export them. The app does not fetch live navigation, weather, traffic, security, position, or ECDIS data. Verify all content against current approved ship information and procedures; Master review and approval are required before issue. Do not publish real night orders or sensitive vessel information in a public repository.
