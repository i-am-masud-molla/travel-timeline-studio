# Travel Timeline Studio Ultra

A client-side, single-file web studio that converts exported Google Maps **`Timeline.json`** files into **9:16 vertical MP4 satellite travel reels** for Instagram Reels, YouTube Shorts, and TikTok—with smart zoom camera pacing, real highway snapping, and Area + City map pins.

**Live App:** [https://i-am-masud-molla.github.io/travel-timeline-studio/](https://i-am-masud-molla.github.io/travel-timeline-studio/)

![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=flat-square&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white)
![WebCodecs](https://img.shields.io/badge/Export-WebCodecs%20MP4%20H.264-0EA5E9?style=flat-square)
![Privacy](https://img.shields.io/badge/Data-Processed%20Locally-10B981?style=flat-square)

---

## Features

- **All 3 Google Timeline Formats Supported:** Parses modern Android/iOS on-device exports (`semanticSegments`), legacy Takeout `Records.json` (`locations`), and legacy Semantic Location History (`timelineObjects`).
- **Guided Post-Upload Workflow:**
  1. **Step 1:** Drop or browse `Timeline.json`.
  2. **Step 2:** Filter by year and minimum distance, and optionally enable **Privacy Home/Work Trim**.
  3. **Step 3:** Automatic parallel highway snapping (**OSRM**, 3× parallel) and Area + City reverse geocoding (**BigDataCloud → Photon → OSM Nominatim**, 5× parallel) with live progress bars, `localStorage` caching, and live map re-rendering.
  4. Jump directly to **Style & MP4** via the **Continue to Export Area** button.
- **Smart Short-Distance Pacing:** Uses sub-linear distance weighting so short, zoomed-in local routes receive extra screen time instead of rushing past.
- **Map Tile Preloading & Blank-Frame Protection:** Off-thread tile decoding (`fetch` + `createImageBitmap` with `Image` fallback), protected low-zoom base tiles (`z ≤ 6`), a 650-tile LRU cache, and per-frame tile readiness checks before encoding to prevent black frames while zooming.
- **Smooth Neon Route Rendering:** Catmull-Rom road splines, curved quadratic flight arcs, 4-pass layered neon strokes (no slow `shadowBlur`), larger `16px` Area + City pin pills, active route + duration pill, and live distance/time/trips HUD.
- **Internal Frame-by-Frame MP4 Exporter:** Renders offscreen using **WebCodecs** (`VideoEncoder` + `VideoFrame`) and **`mp4-muxer`** with queue backpressure, automatic hardware-to-software H.264 retry, and a `MediaRecorder` WebM fallback when WebCodecs is unavailable.
- **Always-Visible Floating Render Card:** Displays preload/render progress, render FPS, ETA, and a **Stop** button even when the mobile preview stage is collapsed.
- **Inline Trip Editor (`2. Edit Trips`):** Toggle trips on/off, rename start/end locations, adjust distance (`km`) and duration (`min`), pick custom neon colors, or remove individual trips.
- **Theme & Mobile Ready:** Opens in crisp Light Mode with a one-click Dark Mode toggle, compact collapsible mobile preview with mini transport bar, fixed bottom navigation on phones, and keyboard shortcuts (`Space` = Play/Pause, `R` = Restart).
- **Instant PNG Snapshot:** Save any paused frame directly as a 9:16 PNG image.

---

## Export Options

| Setting | Available Options |
| :--- | :--- |
| **Resolution (9:16)** | `720 × 1280`, `1080 × 1920` |
| **Frame Rate** | `30 FPS`, `60 FPS (Ultra)` |
| **Duration** | `15 sec`, `20 sec`, `28 sec`, `45 sec`, `1 min`, `1 min 30 sec`, `2 min` |
| **Map Styles** | Satellite HD (Esri World), Hybrid (Satellite + Roads/Labels), Dark Minimal (CartoDB Dark) |
| **Camera Modes** | Smart Zoomer (deep local + wide long), Close-Up Marker Follow, Fixed Full-Year Overview |

---

## How to Export Your Google Maps `Timeline.json`

### Android (On-Device Timeline)
1. Open **Settings → Location → Location Services → Timeline**.
2. Tap **Export Timeline data**.
3. Save `Timeline.json` to your device and upload it in **Step 1**.

### iPhone / iOS (Google Maps App)
1. Open **Google Maps**, tap your **Profile picture → Your Timeline**.
2. Open the **`•••` Settings** menu → **Location & privacy settings**.
3. Tap **Export Timeline data** and save the file to the **Files** app.

### Legacy Google Takeout
1. Go to [takeout.google.com](https://takeout.google.com) and click **Deselect all**.
2. Select **Location History (Timeline)** → **Next step** → **Create export**.
3. Unzip the archive and upload `Records.json` or any monthly `Semantic Location History` JSON file.

> **Privacy Tip:** Enable **Privacy Home/Work Trim** in Step 2 to clip the first and last `1.5 km` of routes longer than `5 km` so your exact home or work street address stays hidden.

---

## Privacy & Network Requests

- **Local Processing:** JSON parsing, trip splitting, curve math, camera physics, Canvas 2D rendering, and H.264 MP4 encoding all run locally inside your browser. Your `Timeline.json` file is never uploaded to a server.
- **External Requests:** Loading map tiles (Esri World / CartoDB) and running OSRM road snapping or reverse geocoding (BigDataCloud / Photon / OSM Nominatim) sends only anonymous latitude/longitude coordinates and caches results locally in `localStorage`. You can clear cached routes and places anytime under **3. Style & MP4 → C. Hybrid Cloud & Cache**.

---

## Browser Compatibility

- **Best Experience (Native MP4):** Latest desktop or Android **Google Chrome**, **Microsoft Edge**, or **Brave** over HTTPS (required for WebCodecs).
- **Fallback Export:** Browsers or in-app webviews without WebCodecs automatically fall back to **WebM** recording via `MediaRecorder`.
- **Fastest Mobile Export:** Use `720 × 1280` at `30 FPS` for quicker renders on phones; use `1080 × 1920` at `60 FPS` on desktop.

---

## Repository Structure

```text
travel-timeline-studio/
├── index.html   # Complete single-file application (UI, canvas engine, WebCodecs MP4 exporter)
└── README.md    # Project overview and usage guide
```

No build tools, package managers, or backend servers are required.

---

## Credits

- **Developer:** [Masud Molla](https://github.com/i-am-masud-molla) — Creator & Design
- **AI Partner:** Google Gemini — Code & Architecture
- **Hosting:** GitHub Pages
- **Map Data & Routing:** Esri World Imagery, CartoDB Dark Basemaps, OSRM, BigDataCloud, Komoot Photon, OpenStreetMap Nominatim
- **Libraries:** Tailwind CSS (CDN), [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer)
