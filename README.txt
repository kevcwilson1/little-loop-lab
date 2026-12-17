# Little Loop Lab — iPhone web app

## Install on iPhone (no Mac required)
1. Get this folder hosted at a public HTTPS address. Easiest route from an iPhone: create a GitHub account/sign in at github.com, create a **public** repository named `little-loop-lab`, then use **Add file → Upload files** to upload the five files in this folder (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png). Commit the upload.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
4. Wait for GitHub Pages to publish. The URL will look like `https://YOUR-USERNAME.github.io/little-loop-lab/`.
5. Open that URL in Safari on your iPhone.
6. Tap Share (square with up arrow) → **Add to Home Screen** → Add.
7. Launch **Little Loop** from your Home Screen. Open it once while online so the game files are cached; it can then load offline.

## Notes
- This is an installable web app (PWA), not an App Store-signed native app.
- Game progress is stored locally in Safari on this iPhone. Clearing Safari website data may erase the save.
- Offline production is capped at 8 hours.
- HTTPS hosting is required for Home Screen web app and service-worker functionality.
