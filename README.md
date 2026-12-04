# Sigma Bot

A one-page playground for the Sigma Software Design robot mascot: a rotatable 3D model with pose buttons.

- `index.html` is the whole page (three.js r128 from a CDN, no build step).
- `robot.glb` is the web model (90k triangles, 2K texture) with a skeleton and eight animation clips.
- Moves live in the `MOVES` array in `index.html`; each one names an animation clip inside `robot.glb`. Clicking the robot plays the `Shoved_Reaction_With_Spin` clip.

Open `index.html` through any static server, or deploy the folder as a static site.
