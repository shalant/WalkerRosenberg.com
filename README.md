# WalkerRosenberg.com

Walker's website, built with him. Astro, hosted on GitHub Pages at https://shalant.github.io/WalkerRosenberg.com/.

## Status (2026-11-17)

- Added: Astro project, GitHub Pages deploy workflow (`.github/workflows/deploy.yml`), and a placeholder home page.
- Added: Claude Artifact with 5 layout options (dark Geometry Dash look, teal primary, coral accents) for Walker to choose from. Saved in `ui-lab/artifacts/WalkerRosenberg.com/`.
- Added (2026-11-17): first build of the "The Run" layout (the pick for the first version) in `src/pages/index.astro` on branch `build-the-run`. A sideways-scrolling level: a teal cube runs along a floor and hops spikes as you scroll; one panel per topic. Panel text started as placeholders.
- Added (2026-11-27): Walker's own favorites in all five panels, replacing the placeholders.
- Fixed (2026-11-27): the spikes floated above the floor; they now sit on it.
- Added (2026-11-27): `src/walker-controls.js` (jump height, width, spin, curve, cube color) and `MISSIONS.md`, so Walker can start changing code himself.
- Verified (2026-11-27): viewed in Chrome on the dev server; spikes sit on the floor and the cube jumps them. Not yet checked on a phone.
- Added (2026-11-28): a 180×180 box 90px above the first two spikes that shifts through 8 colors over 60 seconds. Those two spikes change color in step with the box (Walker's choice, replacing a 30-second offset). The box also has two spikes on top and two underneath, at the left and right corners, and black angry eyes.
- Open: confirm Walker likes The Run; the other four layouts are in the artifact if he changes his mind.
- Open: topics to feature are Geometry Dash, soccer, basketball, Chicago Bears, and food. Only what's in the panels is confirmed, so don't invent other facts about him.
- Open: add the site to `career-development/docs/SITE_OPS_REGISTRY.md` at launch.

## Run it

```
npm install
npm run dev      # http://localhost:4321/WalkerRosenberg.com
npm run build    # output in dist/
```

## Deploy

Pushing to `main` runs the workflow and publishes `dist/`. Pages Source is set to "GitHub Actions".
