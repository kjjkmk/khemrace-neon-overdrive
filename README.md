# KHEMRACE: NEON OVERDRIVE V2

A fully 3D, browser-playable neon arcade racing game built with Three.js and WebGL. The V2 replaces the previous 2D canvas racer with a custom procedural night city, reflective circuit, modeled sports car, chase camera, race traffic, drift scoring, nitro, responsive controls and post-processing.

## Play

Open `index.html` in a modern browser, or deploy the repository root with GitHub Pages. Three.js and its post-processing modules are loaded as ES modules from jsDelivr; no build step, paid APIs, subscriptions or separately downloaded 3D assets are used. The game constructs the vehicle, skyline, lights, road and effects from geometry at runtime.

## Modes

- Quick Race — three laps against four traffic cars.
- Drift Attack — score drift combos in a 90-second session.
- Time Attack — one lap against the clock.
- Chemistry SK015 and SK025 — themed three-lap race variants.
- Night Drive — open-ended drive.

## Controls

Desktop: WASD / arrow keys to steer and accelerate, Space to drift, Shift to boost, Escape to pause.

Mobile: use the touch controls; landscape orientation is recommended. The fullscreen button requests browser fullscreen. Selected car paint and best lap are stored locally.

## Performance and assets

The scene uses procedural, original geometry and materials, with no external model or texture licensing dependencies. Rendering uses adaptive device pixel ratio, modest shadow-map resolution, fog, and bloom post-processing. Three.js and the optional display font are delivered by public CDNs; a network connection is required to load them.

Footer displayed in-game: Created by K.J.J-KHERmistry® · Chemistry Unit, KMK · © 2026. All rights reserved.
