# Three World

A browser-based 3D world that looks and behaves close to the real world: procedural terrain, a physically based atmosphere (aerial perspective, light shafts, twilight from the physics), the real night sky (catalogue stars, planets, Milky Way, a textured moon), volumetric clouds, shadows, and an HDR post pipeline with eye adaptation. Live weather, air quality and local time come from your chosen place via [Open-Meteo](https://open-meteo.com/).

## Project layout

```
Three World/
├── config/                 # Runtime configuration (not bundled as app code)
│   └── location.json       # Lat, lon, timezone label
├── src/                    # Vite application root
│   ├── index.html
│   ├── main.ts             # Entry: scene bootstrap and render loop
│   ├── camera/
│   │   └── orbit.ts        # Orbit controls
│   ├── brand/              # Logo (mark.svg is also the favicon)
│   ├── weather/            # Weather model (see docs/weather-plan.md)
│   │   ├── state.ts        # Continuous weather state, smoothing, wording
│   │   ├── live.ts         # Open-Meteo hourly data (or simulation)
│   │   ├── wind.ts         # Mean wind, gusts, height profile, cloud drift
│   │   ├── system.ts       # Live + manual overrides, presets, wet ground / snow
│   │   └── airquality.ts   # Open-Meteo air quality (aerosol optical depth, PM) for the haze
│   ├── world/              # Sky, terrain, rendering (logic + Three.js)
│   │   ├── atmosphere/     # Physical atmosphere (LUTs, aerial perspective), night sky
│   │   ├── clouds/         # Volumetric clouds: GPU noise, raymarch, cloud shadows
│   │   ├── precip.ts       # Rain, snow, hail, splashes (GPU particles)
│   │   ├── sun.ts          # Real sun/moon position and sky phase
│   │   ├── terrain-height.ts  # Procedural height field (shared math)
│   │   ├── types.ts
│   │   ├── ground.ts       # Terrain mesh
│   │   ├── sky.ts          # Sky dome, sun/moon light, eye adaptation, haze from the air
│   │   ├── fog.ts          # Weather fog (mist, fog, rain) beyond the haze
│   │   └── renderer.ts
│   └── ui/                 # HUD, weather panel, perf overlay, quality, theme
├── dist/                   # Production build (generated)
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Quick start

```bash
npm install
npm run dev
```

Open the URL Vite prints (default `http://127.0.0.1:5000`).

- **Drag** to orbit, **scroll** to zoom, **Q** to cycle render quality, click the **top-left perf** pill to cycle FPS / RAM / GPU / CPU / heap.
- The top-right card previews other times and weather (presets, sliders, wind dial). **Live** returns both to the real time and weather.
- Edit [`config/location.json`](config/location.json) to change lat/lon/timezone.

## Scripts

| Command             | Description        |
| ------------------- | ------------------ |
| `npm run dev`       | Development server |
| `npm run build`     | Production build   |
| `npm run preview`   | Preview `dist/`    |
| `npm run typecheck` | TypeScript check   |

## Status

**In place today:** real-world sky and lighting, procedural ground, live weather and local time, adaptive render quality, and basic UI (clock card, perf overlay).

**Next:** characters, physics, and world simulation on top of the same `src/world` stack.