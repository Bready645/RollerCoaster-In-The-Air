# Rail in the Air

A lightweight 3D browser roller-coaster game prototype inspired by the reference screenshots.

## Run locally

Because the game uses Three.js as an ES module, serve this folder through a local web server (do not open `index.html` directly as a file).

For example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Controls

- **WASD** — move around the starting platform
- **E** — get into / leave the cart
- **C** — carts menu
- **M** — maps menu
- **G** — stage teleport menu
- **Esc** — settings

On touch devices, use the on-screen movement buttons and E button.

## Current prototype

- Three.js 3D scene with sky, ocean and floating start platform
- Player placeholder character
- Wooden cart with wheels and passenger
- Procedural elevated rail tracks for three map layouts
- Cart follows a smooth spline with acceleration, banking and slope response
- Speed and track progress HUD
- Cart, map, stage and settings menus
- Responsive layout and capped device pixel ratio for performance

## Notes

This is the first playable foundation. The character and cart are simple prototype meshes; future passes can replace them with custom models, animations, richer track scenery, checkpoints, and more accurate cart/rail physics. Three.js is currently loaded from jsDelivr.
