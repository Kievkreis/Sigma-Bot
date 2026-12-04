# Sigma Bot

A one-page playground for the Sigma Software Design robot mascot: a rotatable 3D model with pose buttons.

- `index.html` is the whole page (three.js r128 from a CDN, no build step).
- `robot.glb` is the web model (90k triangles, 2K texture).
- Poses live in the `POSES` array in `index.html`. Idle and Spin are procedural; Wave, Dance, Sing and Jump are placeholders until their animation clips are added.

Open `index.html` through any static server, or deploy the folder as a static site.
