# Product Order App

## What is included
1. `index.html` — clean final web app ready for hosting
2. `manifest.json` + `sw.js` — installable PWA version
3. `icons/` — app icons and logo
4. `netlify.toml` + `.nojekyll` — deployment-ready package for Netlify / GitHub Pages
5. `capacitor-starter/` — starter wrapper files for turning the site into an Android app later

## Publish as a permanent link
### GitHub Pages
- Create a GitHub repository
- Upload all files from this folder to the repository root
- Open **Settings > Pages**
- Choose **Deploy from branch**
- Select the `main` branch and `/root`
- Save, then wait for the public link

### Netlify
- Drag this whole folder into Netlify Drop
- It will generate a public link immediately

## Install like an app
After hosting the link:
- Android Chrome: **Add to Home Screen**
- iPhone Safari: **Add to Home Screen**

## Android wrapper later
Open `capacitor-starter/README.md` for the APK wrapper starter.

## Notes
- PDF export depends on the online CDN scripts for `jsPDF` and `html2canvas`
- The app itself can still be installed as a PWA after hosting
