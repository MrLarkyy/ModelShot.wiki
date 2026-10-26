ModelShot renders Blockbench and low-poly models in the browser. These pages describe the formats, the renderers and the project.

## Formats

- [Scene format](Scene-format) — what every loader produces
- [Blockbench loader](Blockbench-loader) — supported features, limits, error codes
- [glTF / GLB loader](glTF-loader) — supported features, limits, error codes
- [OBJ loader](OBJ-loader) — supported features, limits, error codes
- [Player skins and posing](Player-skins-and-posing) — the player model from a skin, poses and held models

## Rendering

- [Realtime renderer](Realtime-renderer) — passes, pixel-art sampling, transparency, context loss
- [Path tracer](Path-tracer) — API, determinism, alpha, sides and order on every ray, lighting
- [Look presets](Look-presets) — the shared look parameters both renderers read
- [Camera](Camera) — the shared camera, frame-to-fit, controls
- [Export](Export) — PNG, APNG, GIF, WebP, WebM and MP4 from the path tracer: options, limits, fallback

## Project

- [Brand](Brand) — tokens, contrast rules, fonts, logo and icons, licences
- [Landing page](Landing-page) — layout, hosting at / and /app/, the local file handoff, motion, tests
- [App](App) — opening models, panels, shortcuts, render and export, local state, offline, limits
- [Hosting](Hosting) — GitHub Pages, layout and URLs, CSP, caching, the deploy workflow and its opt-in switch
- [Embed](Embed) — the <modelshot-viewer> element and iframe, parameters, CORS, limits, privacy
- [Testing](Testing) — unit and browser layers, goldens, budgets, CI
