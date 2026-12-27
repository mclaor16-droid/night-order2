# Night Order Builder

A static web app for drafting a vessel's night order from Master-selected dropdown conditions and entered ship-specific instructions. Prepared for GitHub Pages and home-screen installation on Android and iPhone/iPad.

## Run offline on a computer

Extract the package and open `index.html` in Edge or Chrome.

## Publish to GitHub Pages

1. Create a GitHub repository named `night-order2`.
2. Upload the contents of this folder to the repository root so `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` are at the top level.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/(root)`, then save. GitHub will show the HTTPS site link in Pages settings.

## Install on Android

1. Open the published HTTPS Pages link in Chrome while online.
2. Tap Chrome's menu (⋮), then **Install app** (or **Add to Home screen**) and confirm.
3. Open Night Order from the new home-screen icon. After the first online visit, the app shell is cached for offline use.

## Install on iPhone or iPad

1. Open the published HTTPS Pages link in Safari while online.
2. Tap **Share**, then **Add to Home Screen**. If shown, choose **Open as Web App**, then tap **Add**.
3. Open Night Order from its home-screen icon. After the first online visit, the app shell is cached for offline use.

## Safety and privacy

The app saves current form entries in this browser and provides named saved input sets in a dropdown that can be loaded or deleted. These entries stay local to this browser/device. The app does not fetch live weather, traffic, security, position, or ECDIS information. Dropdown wording is a draft aid only. Verify each order against current approved ship information and procedures; Master review and approval are required before issue. Do not publish real night orders, vessel security details, or other sensitive information in a public repository.

GitHub Pages publishing guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

