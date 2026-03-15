# Planes Around Me

A zero-install, single-file web app that shows every aircraft flying near your current location in real time — and tells you exactly where in the sky to look to spot them.

## Screenshot / Layout

```
┌─────────────────────────────────────────────────────────────┐
│ ✈ PLANES AROUND ME  ● 12 aircraft nearby  Radius: [50km▾]  │
│                              Refresh: [15s▾]   12 aircraft   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│              North-up radar fills full screen               │
│                                                             │
│        Aircraft icons colored by altitude, labeled          │
│        with callsign. Selected plane gets glow ring.        │
│                                                             │
│  [ALT LEGEND]                                               │
│  ● < 5,000 ft                                               │
│  ● 5–15,000 ft                                              │
│  ● 15–25,000 ft                                             │
│  ● > 25,000 ft                                              │
│                                                             │
├─────────────── bottom sheet (slides up on click) ───────────┤
│  UNITED AIRLINES            UAL234   [VISIBLE] [MED]  [×]   │
│  Boeing 737-800 · N12345                                    │
│ ┌──────────────────────────────────────────────────────┐   │
│ │  DEN         ──── ✈ ────         LAX                 │   │
│ │  Denver International            Los Angeles Intl    │   │
│ └──────────────────────────────────────────────────────┘   │
│  [22,000 ft] [420 kt]  [18.3 km]                           │
│  [047° NE]   [Level]   [A83F2C]                            │
│  [compass] [elev] Look NE at 9.4° above the horizon        │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Full-screen radar** — north-up canvas fills the entire viewport. 5 concentric range rings labeled at 45° for readability. Aircraft icons rotate to face their direction of travel.
- **Retina-sharp canvas** — DPR-aware drawing (devicePixelRatio scale transform) for crisp rendering on HiDPI displays.
- **Altitude color coding** — green (< 5,000 ft), yellow (< 15,000 ft), orange (< 25,000 ft), red (25,000 ft+). Floating legend overlay bottom-left.
- **VISIBLE badge** — shown when a plane's elevation angle ≥ 3°, meaning you could physically see it.
- **Bottom sheet detail** — click any plane on the radar; a sheet slides up from the bottom showing:
  - Airline name, callsign, aircraft model & registration
  - **Route bar** — departure and arrival airports (IATA code, full name, city) loaded async from adsbdb.com
  - Stats grid: altitude, speed, distance, heading, vertical rate, ICAO hex
  - Mini bearing compass + elevation gauge
  - "Look **NE** at **9.4°** above the horizon" plain-English instruction
- **Route cache** — adsbdb.com responses cached in memory; repeated clicks never re-fetch the same callsign.
- **Selected plane highlight** — dashed line from center + outer glow ring on the selected icon.
- **Configurable radius** — 20 / 50 / 100 / 150 km
- **Configurable refresh** — 10 / 15 / 30 / 60 seconds
- **Automatic fallback** — tries ADSB.lol first, falls back to OpenSky Network if unavailable.
- **Live location tracking** — `watchPosition` keeps the radar centered as you move.
- **Mobile-friendly** — sheet is full-width on narrow screens; stats wrap to 2 columns.

## How the "Can I see it?" calculation works

```
horizontal distance  =  Haversine distance between you and the aircraft (km)
elevation angle      =  arctan( altitude_metres / horizontal_distance_metres )
visible              =  elevation ≥ 3° AND altitude > 200 ft
```

A plane at 30,000 ft / 50 km away sits at roughly 10° above your horizon — easily visible on a clear day.

## Data sources

| Source | URL | Auth | Notes |
|--------|-----|------|-------|
| ADSB.lol (primary) | `api.adsb.lol/v2/lat/{lat}/lon/{lon}/dist/{nm}` | None | Generous rate limit |
| OpenSky Network (fallback) | `opensky-network.org/api/states/all` | None | ~400 req/day anon |
| adsbdb.com (route info) | `api.adsbdb.com/v0/callsign/{callsign}` | None | Free, cached in-session |

All APIs are queried directly from the browser (CORS enabled).

## Tech stack

- Vanilla HTML / CSS / JavaScript — no framework, no build step, no dependencies
- Browser Geolocation API (`getCurrentPosition` + `watchPosition`)
- HTML5 Canvas (radar display, bearing compass, elevation gauge)

## Files

```
index.html   — the entire application (HTML + CSS + JS, ~900 lines)
README.md    — this file
INSTALL.md   — how to run it
Plan.md      — architecture decisions and future roadmap
```
