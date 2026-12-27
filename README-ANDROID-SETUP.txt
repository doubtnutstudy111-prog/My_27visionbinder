# My 2027 Vision Binder — Android phone setup

This is a ready-to-host Progressive Web App (PWA) source package. It includes:
- Daily planner and habit checkboxes
- Journal
- Savings tracker
- English vocabulary corner
- Instagram/YouTube creator idea planner
- Vision board image uploads
- Goal progress checklist
- Local autosave and JSON backup/restore
- Offline cache and Android install metadata

## Important
This source package is not itself a signed APK. Publish it over HTTPS, then use PWABuilder's Android packaging flow to create the APK. Keep your signing key/private key safe. Test the package before relying on it.

## Phone-only publishing route
1. On your Android phone, open github.com in Chrome and sign in or create a GitHub account.
2. Create a new public repository named `my-2027-vision-binder`.
3. Upload the contents of this ZIP (not the ZIP itself) to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, and this README.
4. In repository Settings → Pages, set source to Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/my-2027-vision-binder/`.
6. Open https://www.pwabuilder.com/ in Chrome and enter that URL. Choose Package for Stores / Android and follow its current signing and package-generation steps. Labels may change.
7. Download the generated APK to your phone. Open it from Downloads and follow Android's install prompts. If Android asks, allow Chrome or Files to install apps from that source for this installation, then turn that permission off again after installing.
8. Open the app and test every section. Export a backup from Progress before changing phones or clearing app data.

## Data and privacy
Entries are stored in browser/app local storage on the device. There is no cloud sync or account login in this starter version. Export backups periodically. Large vision-board images may use substantial storage; images over 1.8 MB are rejected to reduce storage problems. Do not store highly sensitive information.

## Updating
Edit the relevant files in your GitHub repository. After the website updates, use the same app identity/package settings in PWABuilder for updates. Preserve signing credentials; a different signing key can prevent an in-place APK update.
