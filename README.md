# Rail in the Air

A Three.js browser-based sky-rail cart game prototype, built independently from the provided visual references.

## Run locally

The game imports Three.js as an ES module, so run it through a local web server rather than opening `index.html` directly.

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Controls

- **W / Up Arrow** — accelerate the cart (or walk forward when outside it)
- **S / Down Arrow** — brake the cart (or walk backward when outside it)
- **C** — enter or leave the cart
- **M** — open the map selection
- **Esc** — close a menu or leave the cart
- **R** — respawn at the current stage
- **G** — open stage teleport
- **Right mouse drag** — rotate the camera
- **Mouse wheel** — zoom the camera
- **Click the stage label** — open stage teleport

On touch screens, use the on-screen throttle, brake, cart and respawn controls.

## Current build

- Floating sky platform, spiral start pad, flag and cloud scenery
- Original block-style player character with dark bob hairstyle, brown jacket, grey shirt, dark trousers and walking limb animation
- Wooden cart with wheels, side walls and a seated passenger
- Rail spline with parallel rails and repeated cross-ties
- Speed control, braking, slope/gravity response and derail detection
- Progress bar, speed display, map cards with drawn track previews
- Settings panel with sound/music toggles and camera sensitivity
- Six selectable map layouts
- Fifty named stages with varied procedural track routes
- Stage teleport, finish gate and automatic stage progression
- Keyboard and touch controls, camera orbit and zoom
- Renderer pixel ratio capped for lower-end devices

## Scope and assets

This is an independent recreation based on the screenshots and publicly listed control information. It does not use the original game's source code or extracted character/model assets. Character art, track pieces and scenery are original prototype geometry and can be refined further.
