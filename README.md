# Iron Tally — Push-Up Log (installable app)

This folder turns your `pushup-tracker.html` into a real installable app (PWA) using GitHub Pages — no app store, no compiling.

Files:
- `index.html` — your tracker (renamed from pushup-tracker.html, with manifest + service worker wired in)
- `manifest.json` — tells the phone this is an installable app (name, icon, colors)
- `service-worker.js` — caches the app so it opens instantly and works offline
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — app icons

Your data (sets, goal, history) is saved with `localStorage`, which is tied to the URL you host it at. As long as you always open the app from the same GitHub Pages URL, everything you log stays saved on that device even after you close the app, restart your phone, etc. It only clears if you clear Safari/Chrome site data for that URL.

## 1. Create a GitHub repo

1. Go to https://github.com and sign in (create a free account if you don't have one).
2. Click the **+** in the top right → **New repository**.
3. Name it something like `iron-tally` (anything works). Keep it **Public** (required for free GitHub Pages). Click **Create repository**.

## 2. Upload the files

1. On your new repo's page, click **Add file → Upload files**.
2. Drag in all 5 files from this folder: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`.
3. Click **Commit changes**.

## 3. Turn on GitHub Pages

1. In your repo, go to **Settings → Pages** (left sidebar).
2. Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose `main` and folder `/ (root)`. Click **Save**.
4. Wait about a minute, then refresh the page. GitHub will show a URL like:
   `https://YOUR-USERNAME.github.io/iron-tally/`

## 4. Install it on your phone

**iPhone (Safari):**
1. Open that URL in **Safari** (must be Safari, not Chrome, for the install option to appear).
2. Tap the **Share** icon (square with an arrow) → **Add to Home Screen** → **Add**.

**Android (Chrome):**
1. Open the URL in **Chrome**.
2. Tap the **⋮** menu → **Add to Home screen** (or you may see an automatic "Install app" banner).

It will now open full-screen from your home screen icon, just like a native app, and it'll keep working offline once it's loaded the first time.

## Updating the app later

If you edit `index.html` and re-upload it to the repo, GitHub Pages updates automatically within a minute or two. Because of the service worker cache, you may need to fully close and reopen the app (or pull-to-refresh) once for it to pick up the new version.
