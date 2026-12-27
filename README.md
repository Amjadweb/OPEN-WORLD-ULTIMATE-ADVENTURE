# OPEN WORLD — REAL CAR SIMULATOR

A mobile-friendly browser-playable 3D driving simulator prototype.

## Play
Open the GitHub Pages site after deployment. Three.js and the vehicle model are loaded over HTTPS, so an internet connection is required.

## Controls
- Mobile: use the on-screen steering arrows, ACCEL and BRAKE pedals. Tap CAM for cockpit/chase view; drag the world view to look around in chase mode.
- Desktop: WASD or arrow keys to drive; press C to switch camera.
- Speed is displayed in km/h with a simple automatic gear indicator.

## Current prototype
- Lamborghini Huracán Performante exterior GLB model with PBR materials, modeled lights, glass, body panels and detailed wheels.
- Articulated replacement wheel assemblies for steering and rotation.
- Added simplified cockpit/dashboard/seats and cockpit camera. These interior details are game-created additions, not part of the source model.
- Driving model with acceleration, braking, rolling resistance, aerodynamic drag, lateral grip and speed-sensitive steering.
- Road grid, lane markings, streetlights, roadside trees, low-rise town buildings, distant hills and parked traffic.
- Responsive mobile HUD and touch controls.
- Procedural fallback vehicle if the remote GLB asset cannot be loaded.

## Vehicle asset credit and limitations
The Huracán Performante exterior is a prepared derivative of George (georgezaky108)'s model, distributed under CC BY (the original listing does not specify a license version). Source attribution: https://blendswap.com/blend/20021 . The model was prepared and hosted in the public repository https://github.com/seemorecodez/philadelphia-violent ; the runtime loads its GLB from jsDelivr. Preserve this attribution if redistributing the asset.

The source model is exterior-only. It does not contain an authentic factory interior or a ready-to-use individual wheel rig. This game adds a simplified cockpit and separately modeled wheel assemblies for gameplay. The physics are a lightweight real-time approximation, not a validated vehicle dynamics simulation.

## Next milestones
Improve wheel suspension and collision, add engine/audio, traffic AI, garage/customization, weather and expanded driving regions.
