# Plan

Architecture decisions, current state, and future roadmap for Planes Around Me.

---

## Architecture

### Single-file design

The entire app lives in `index.html`. No framework, no bundler, no dependencies. This keeps deployment trivial (drag-and-drop or `python3 -m http.server`) and eliminates version-drift of third-party packages.

### Data flow

```
Browser Geolocation API
        │
        ▼
  lat / lon coords
        │
        ├──► ADSB.lol REST API  (primary)
        │    /v2/lat/{lat}/lon/{lon}/dist/{nm}
        │
        ├──► OpenSky Network REST API  (fallback)
        │    /api/states/all?lamin=…&lamax=…&lomin=…&lomax=…
        │
        └──► adsbdb.com REST API  (route info, on-demand, cached)
             /v0/callsign/{callsign}
                    │
                    ▼
           processAdsbLol() / processOpenSky()
                    │  normalise to common plane object
                    ▼
              enrich()  ← haversine distance, bearing,
                           elevation angle, visible flag
                    │
          ┌─────────┴──────────┐
          ▼                    ▼
      drawRadar()          renderList()
      (canvas)             (DOM cards)
                               │
                          selectPlane()
                               │
                          showSheet()
                          → renderSheetBase()
                          → updateSheetStats()
                          → updateSheetRoute() [async]
                          → fetchRoute() [cached]
                          drawCompass()
                          drawElevationGauge()
```

### Key calculations

| What | Formula |
|------|---------|
| Distance (km) | Haversine formula, Earth radius 6,371 km |
| Bearing (°) | `atan2(sin(Δlon)·cos(lat2), cos(lat1)·sin(lat2) − sin(lat1)·cos(lat2)·cos(Δlon))` |
| Elevation angle (°) | `atan2(altitude_m, horizontal_distance_m)` |
| Visible threshold | elevation ≥ 3° AND altitude > 200 ft |

### Radar coordinate transform (north-up)

```
px = cx + (dist/radiusKm) * r * sin(bearing_rad)
py = cy − (dist/radiusKm) * r * cos(bearing_rad)
```

### Aircraft icon rotation

The icon is drawn nose-up in local coordinates, then `ctx.rotate(heading_deg * π/180)` is applied. Because canvas rotates clockwise and compass bearings are also clockwise from north, no angle offset is needed.

---

## Current state — v1.1 (2026-03-03)

### Implemented

- [x] Browser geolocation (`getCurrentPosition` + `watchPosition`)
- [x] ADSB.lol primary data source
- [x] OpenSky Network fallback
- [x] adsbdb.com route/airline data (async, cached per callsign)
- [x] North-up radar canvas fills full viewport (DPR-aware, retina-sharp)
- [x] Aircraft icons colored and rotated by heading (s=6 default, s=8 selected)
- [x] Altitude color coding (green / yellow / orange / red)
- [x] Floating altitude legend overlay (bottom-left)
- [x] VISIBLE badge (elevation ≥ 3°)
- [x] Clickable aircraft on radar → bottom sheet slides up
- [x] Selected plane: dashed line from center + outer glow ring
- [x] Bottom sheet: airline, callsign, model/reg, badges, route bar, stats grid, compass + elevation gauge
- [x] Route bar: departure/arrival IATA codes, airport names, cities (async load)
- [x] Route cache (Map) — no duplicate fetches per session
- [x] "Look NE at 9.4° above the horizon" plain-English instruction
- [x] Full telemetry: altitude, speed, distance, heading, vertical rate, ICAO hex
- [x] Configurable radius (20 / 50 / 100 / 150 km)
- [x] Configurable refresh interval (10 / 15 / 30 / 60 s)
- [x] Controls inline in header (shown after location granted)
- [x] Responsive — sheet full-width on mobile, stats wrap to 2 cols
- [x] Status indicator (loading / active / error)

---

## Future ideas

### Near term

- [ ] **Plane trail** — draw the last N positions of the selected plane as a fading path on the radar
- [ ] **Filter panel** — hide aircraft below a minimum altitude, or show only "VISIBLE" ones
- [ ] **Search / highlight** — type a callsign or registration to jump to that plane
- [ ] **Distance units toggle** — km ↔ miles ↔ nautical miles
- [ ] **"Closest visible" auto-select** — on load, automatically select the nearest visible aircraft

### Medium term

- [ ] **FlightAware / Flightradar24 deep-link** — tap a callsign to open its full flight info in a new tab
- [ ] **Offline mode** — cache the last fetch and show a "stale data" banner if the network drops
- [ ] **Dark/light theme toggle**
- [ ] **Altitude filter slider** — show only planes between min/max altitude

### Long term / exploratory

- [ ] **AR overlay** — use DeviceOrientation API + camera to overlay plane labels in the live camera view
- [ ] **Local ADS-B receiver support** — connect to a local `dump1090` / `readsb` JSON feed (`/data/aircraft.json`) for zero-latency data with no rate limits
- [ ] **Sound alerts** — optional audio ping when a new visible plane appears
- [ ] **History replay** — record positions over time and replay the radar

---

## Known limitations

- Elevation angle is calculated over flat Earth (no terrain model). In hilly areas a plane at 3° may be behind a ridge.
- "Visible" assumes clear sky. No weather or daylight awareness.
- OpenSky anonymous rate limit is ~400 req/day; at 15 s intervals that's ~5,760 req/day. Prefer ADSB.lol for frequent polling.
- Aircraft with no barometric altitude reported are filtered out (can't compute elevation).
- On-ground aircraft are excluded from results.
