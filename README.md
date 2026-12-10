# Rail in the Air

An independently built 3D browser roller-coaster game prototype based on the visual references supplied for the Poki game.

## Run locally

Three.js is loaded as an ES module, so serve the project through a local web server:

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Controls

- **W / Up Arrow** — board the cart from the start platform and accelerate
- **S / Down Arrow** — brake while riding
- **C** — open the cart selector
- **M** — open the map selector
- **Esc** — open settings or close the active menu
- **R** — respawn at the start of the current ride
- **G** — open the stage teleport list
- **A / D or Left / Right** — small avatar movement while at the start platform
- **Right mouse drag** — rotate the follow camera
- **Mouse wheel** — zoom the camera

Touch devices have on-screen throttle, brake, cart, map and respawn controls.

## Current recreation pass

- Floating starting platform with tiled floor, pink spiral pad, green flag and signage
- Rounded player avatar with dark bob-style hair, brown jacket, grey shirt, dark trousers and light shoes
- Animated walking limbs and seated passenger pose
- Open-top wooden crate cart with separate plank boards, corner posts, chunky brown wheels, hubs and rolling wheel animation
- White curved rail tubes with orange cross-ties
- Six selectable map layouts, including Joyful ride, FUN Ride, ONESHOT and Jump ramp
- Fifty stage entries with generated route variations and teleport menu
- Compact dark cart/map/settings/stage menus with selected-cart marker and settings checkboxes
- Speed HUD, yellow route progress bar and checkered finish indicator
- Acceleration, braking, slope gravity, curve-related derail behaviour and respawn
- Responsive controls and capped renderer pixel ratio

## Assets and scope

This is an original implementation from the supplied screenshots and visible game behaviour. It does not use the original game's proprietary source code or extracted model files. The character, cart, menus, rails and environment are recreated with original geometry and styling and can be refined further as more reference images are provided.
