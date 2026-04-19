# SMI Nutrition Analyser — PWA

WHO 2007 Growth Classification for Sri Lanka School Medical Inspections.
Works on iPhone, Android, Huawei, Desktop — installable, works offline.

## Files
- `index.html` — Complete app (all CSS + JS inline)
- `manifest.json` — PWA manifest
- `sw.js` — Service worker (offline support)
- `icons/` — App icons (192px + 512px)

---

## Deploy to GitHub Pages (FREE, 5 minutes)

1. Go to https://github.com and create a free account if needed
2. Click **New repository** → name it `smi-analyser` → Public → Create
3. Upload all files (drag & drop): `index.html`, `manifest.json`, `sw.js`, and the `icons/` folder
4. Go to **Settings → Pages → Branch: main → / (root) → Save**
5. Your app URL will be: `https://YOUR-USERNAME.github.io/smi-analyser`

---

## Deploy to Firebase Hosting (FREE, faster CDN)

1. Install: `npm install -g firebase-tools`
2. Run: `firebase login`
3. Run: `firebase init hosting` → use `./` as public dir → No to SPA rewrite
4. Run: `firebase deploy`

---

## Install on iPhone
1. Open the URL in Safari
2. Tap the **Share** button (bottom of screen)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add** — done!

## Install on Android / Chrome
1. Open the URL in Chrome
2. Tap ⋮ menu → **Install app** or **Add to Home Screen**

---

## Features
- 📷 **Scan Photo** — point camera at SMI sheet, AI extracts data automatically
- 📋 **Paste Data** — paste JSON for iOS/offline use
- ✅ WHO 2007 classifications: Stunting, Wasting, Overweight, Obese
- 💾 Works offline after first load (service worker caches all files)
- 📱 Installable as PWA on any device
- 🆓 No server costs — runs entirely in the browser

---

## Note on Scan feature
The Scan feature calls the Claude API (api.anthropic.com) and requires internet.
The classification calculations run fully offline.
