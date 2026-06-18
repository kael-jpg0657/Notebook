# Journal PWA

A personal journaling app that installs on any device as a PWA.

## Setup for GitHub Pages

### 1. Generate Icons (one-time)
1. Open `generate-icons.html` in a browser
2. Download both `icon-192.png` and `icon-512.png`
3. Place them in the root of this repo

### 2. Deploy to GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Click **Save**

Your app will be live at `https://<username>.github.io/<repo-name>/`

### 3. Install the App
- **iPhone/iPad:** Open the site in Safari → Share → Add to Home Screen
- **Android:** Open in Chrome → menu → Install App
- **Desktop Chrome/Edge:** Click the install icon in the address bar

## Files
| File | Purpose |
|------|---------|
| `index.html` | Main app |
| `manifest.json` | PWA metadata |
| `sw.js` | Service worker (offline support) |
| `icon-192.png` | App icon (you generate this) |
| `icon-512.png` | App icon large (you generate this) |
| `generate-icons.html` | Tool to generate the icons above |
