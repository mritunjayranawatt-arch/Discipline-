# 365 Discipline Tracker (PWA)

This is a mobile-friendly Progressive Web App. It includes:
- Daily checklist with 7 goals
- Weekly report and weekly reflection
- Monthly report and monthly reflection
- Monthly calendar view
- 365-day progress counter
- JSON backup export/import
- Offline caching after the first visit

## Important: getting a real installable app

A PWA must be served from an HTTPS website (or localhost) before Android Chrome can install it. This ZIP is the complete website/app package, but it is not already hosted online and is not an APK.

### Easiest publishing route: GitHub Pages
1. Download and unzip this package.
2. Create/sign in to a GitHub account.
3. Create a new public repository, for example `discipline365`.
4. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder to the repository root.
5. In repository Settings → Pages, choose deploy from the `main` branch and root folder.
6. Wait for GitHub Pages to publish your HTTPS website.
7. Open the published URL in Chrome on Android.
8. Chrome menu (⋮) → Install app / Add to Home screen.

Once installed, it opens like an app and can work offline after its first successful load.

## Data and privacy
All tracker data is stored locally in the browser on that device. It is not sent to a server. Export a JSON backup periodically. If browser storage is cleared, local data may be lost. Use Export backup before changing phones or browsers.

## Customize the start date
The app currently uses 23 December 2026 as the start date and 23 December 2027 as the target date. To change it, edit the `START` and `TARGET` constants in `index.html`.
