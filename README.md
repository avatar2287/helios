# Helios

Interactive 3D Solar System observatory for the web and Android.

Helios visualizes planetary motion in a real-time WebGL scene, lets the viewer
focus individual bodies, change simulation speed, toggle orbits, trails and
labels, and explore Kepler-inspired orbital relationships.

## Features

- interactive 3D Solar System
- focus controls for the Sun and planets
- adjustable simulation speed and pause
- orbit, trail and label overlays
- Kepler and resonance visualizations
- Ukrainian, English and Russian interface
- responsive desktop and mobile UI
- Android wrapper included in `android/`

The display compresses body sizes and distances so the complete system remains
usable on screen. Orbital eccentricities, axial tilts and area-law motion are
represented by the simulation.

## Controls

| Key | Action |
|---|---|
| Space | Pause or resume |
| 1–9 | Focus a celestial body |
| Esc | Return to overview |
| R | Reset the camera |
| L | Toggle labels |
| T | Toggle trails |
| O | Toggle orbits |
| [ / ] | Decrease or increase speed |

Mouse and touch controls can rotate and inspect the scene.

## Technology

- React 19 and TypeScript
- Vite and TanStack Router
- Three.js and React Three Fiber
- Tailwind CSS
- Zustand
- Astronomy Engine
- Android WebView wrapper

## Run locally

Requirements: a current Node.js LTS release and npm.

```bash
npm install
npm run dev
```

The development server opens on `http://127.0.0.1:8080`.

Create a production build:

```bash
npm run build
```

Run checks:

```bash
npm run typecheck
npm test
npm run lint
```

## Repository structure

```text
src/components/solar/   3D scene and interface
src/lib/solar/          orbital data, simulation state and translations
public/textures/        planet textures
android/                Android wrapper and packaged web assets
apk/                    Android-specific web entry
```

## License

Copyright © 2026 avatar2287. All rights reserved. See [LICENSE](LICENSE).
