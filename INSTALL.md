# Installation & Running

## Requirements

- A modern web browser (Chrome 90+, Firefox 90+, Safari 15+, Edge 90+)
- An internet connection (to reach the ADS-B APIs)
- Location permission granted in your browser

No Node.js, no npm, no build step, no server required.

## Option 1 — Open directly in browser (quickest)

```bash
open /Users/hs3m/Sandbox/Claude/Planes/index.html
```

Or drag `index.html` onto any browser window.

> **Note:** Some browsers block the Geolocation API on `file://` URLs. If the location button does nothing, use Option 2.

## Option 2 — Serve locally (recommended)

Any static file server works. Pick whichever you have available:

### Python (built-in, no install needed)

```bash
cd /Users/hs3m/Sandbox/Claude/Planes
python3 -m http.server 8080
```

Then open: `http://localhost:8080`

### Node.js / npx

```bash
cd /Users/hs3m/Sandbox/Claude/Planes
npx serve .
```

Then open the URL shown in the terminal (usually `http://localhost:3000`).

### PHP (built-in)

```bash
cd /Users/hs3m/Sandbox/Claude/Planes
php -S localhost:8080
```

Then open: `http://localhost:8080`

## First launch

1. Open the app in your browser.
2. Click **Grant Location & Start**.
3. When the browser prompts for location access, click **Allow**.
4. Aircraft will appear on the radar within a few seconds.

## Browser location permission

If you accidentally denied location access:

| Browser | How to reset |
|---------|-------------|
| Chrome | Click the lock icon in the address bar → Site settings → Location → Allow |
| Firefox | Click the lock icon → Clear permission for Location |
| Safari | Safari menu → Settings for This Website → Location → Allow |

## Privacy

Your location is sent only to:
- **ADSB.lol** — `api.adsb.lol` (primary ADS-B data source)
- **OpenSky Network** — `opensky-network.org` (fallback only)

No data is stored, logged server-side by this app, or shared with any third party beyond those two public APIs.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| "Location denied" error | Reset browser location permission (see above) |
| "Data unavailable" error | Both APIs are temporarily down; try again in a minute |
| No planes showing | Try increasing the radius to 100–150 km |
| Radar looks tiny on mobile | Rotate to landscape for a larger radar |
| `file://` URL — location not working | Use a local server (Option 2) |
