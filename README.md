# OPEN WORLD — REAL CAR SIMULATOR

A mobile-friendly, browser-playable 3D driving simulator prototype.

## Play
Open the GitHub Pages site after deployment. Three.js is loaded from jsDelivr, so an internet connection is required.

## Controls
- Mobile: use the on-screen steering arrows, ACCEL and BRAKE pedals; drag the 3D view to look around.
- Desktop: WASD or arrow keys to steer and drive.
- The speed display shows km/h and a simple automatic gear indicator.

## Current prototype
- Procedural 3D sports car with body, cabin, lights, wheels and steering animation.
- Driving model with acceleration, braking, rolling resistance, aerodynamic drag, lateral grip and speed-sensitive steering.
- Third-person chase camera with touch/mouse look.
- Road grid, lane markings, streetlights, roadside trees, low-rise town buildings, distant hills and parked traffic.
- Responsive mobile HUD and touch controls.

## Development notes
This is the first driving prototype. The car is built from procedural Three.js geometry so it does not depend on a remote GLB model download. Physics are a lightweight arcade-realistic approximation, not a validated vehicle dynamics simulation. Future milestones can add detailed vehicle models, suspension, traffic AI, garages, tuning, weather and larger regions.
