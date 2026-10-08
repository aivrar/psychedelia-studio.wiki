These are actual renders and interface screenshots from Psychedelia Studio. No generated concept artwork is presented as app output. Scene captures use fixed time and seed, no Post FX/overlays, and disabled global reactions/parameter links unless a recipe says otherwise.

## Hero shot

![Glow Lab Wormhole in Synthwave colors](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/hero.png)

**2560×1440 PNG.** Glow Lab, Wormhole mode, Synthwave palette, Glow 1.5, Twist 1.3, Detail 90, time 8 seconds. This is a scene-only render suitable for the README header. Full settings are in [capture-hero.json](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/capture-hero.json).

## Procedural variety

| Glow Lab | Kaleidoscope |
| --- | --- |
| ![Glow Lab Vortex](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/glow-lab.png) | ![Kaleidoscope](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/kaleidoscope.png) |

| Mandelbulb Flight | Liquid Chrome |
| --- | --- |
| ![Mandelbulb Flight](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/mandelbulb-flight.png) | ![Liquid Chrome](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/liquid-chrome.png) |

![Nebula](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/nebula.png)

## Endless scene recipes

See the illustrated [Endless Scenes tour](https://github.com/aivrar/psychedelia-studio/wiki/Endless-Scenes) for a selection of worlds. The robot screenshot appears in the [Robot Foundry guide](https://github.com/aivrar/psychedelia-studio/wiki/Robot-Foundry). Each scene is 1280×720 at time 8 with seed 0 and seed vector `[0.31, 0.61, 0.83, 0.21]`.

| Image | Effect / preset |
| --- | --- |
| [Menger Citadel](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/menger-citadel.png) | Glacial Megacity |
| [Recursive Cathedral](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/recursive-cathedral.png) | Violet Reliquary |
| [Fractal Canyon](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/fractal-canyon.png) | Emerald River |
| [Infinite Lattice](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/infinite-lattice.png) | Diamond Expanse |
| [Crystal Geode](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/crystal-geode.png) | Opal Prism Voyage |
| [Golden Hour Clouds](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/golden-hour-clouds.png) | Stormlight Cathedral |
| [Planet Sunrise](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/planet-sunrise.png) | Neon Ring Odyssey |
| [Robot Foundry guide](https://github.com/aivrar/psychedelia-studio/wiki/Robot-Foundry) | Neon Night Shift |

The five additional scene samples above use their default base controls at the same time/seed. Starter-preset overrides are captured in [capture-scenes.json](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/capture-scenes.json). Rendering can still vary slightly by GPU and driver; progressive and simulation effects need additional state considerations.

## Interface screenshots

All interface captures use a **1600×1000** viewport. The examples vary across Mandelbulb Flight, Recursive Cathedral, Glow Lab, Kaleidoscope, Golden Hour Clouds, Nebula, Crystal Geode, Planet Sunrise, Liquid Chrome, and Menger Citadel. Click an image link for full size.

| Workflow | Image |
| --- | --- |
| Main workspace and effect controls | [Studio overview](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/studio-overview-mandelbulb.png) |
| Dedicated MP4 render and output settings | [Render MP4](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/render-mp4-cathedral.png) |
| FX browser and shuffle controls | [FX shuffle](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/fx-shuffle-wormhole.png) |
| Overlay browser | [Overlays](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/overlays-kaleidoscope.png) |
| Studio Music | [Audio studio](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/audio-studio-clouds.png) |
| Mixer | [Music mixer](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/music-mixer-chrome.png) |
| Audio Source | [Source controls](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/audio-source-planet.png) |
| Beat Reactor | [Global style and meters](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/beat-reactor-nebula.png) |
| Fine Tune | [Reaction and timing controls](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/beat-fine-tune-nebula.png) |
| Effect links | [Parameter links](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/parameter-links-geode.png) |
| Named setup | [Saved setups](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/saved-setups-citadel.png) |
| Timeline sequencing | [Timeline](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/timeline.png) |
| Embedded shader editor | [Shadertoy Lab](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/images/shadertoy-lab.png) |

Interface screenshots illustrate control locations and are not performance benchmarks. The capture harness freezes scene time for framing; the visible preview FPS badge measures render cadence rather than animation speed. See [capture-panels.json](https://raw.githubusercontent.com/wiki/aivrar/psychedelia-studio/capture-panels.json).

## Reproduce

```sh
node tools/build-wiki-assets.mjs scenes
node tools/build-wiki-assets.mjs panels
node tools/build-wiki-assets.mjs hero
```

The tools use a clean temporary browser profile and write only documentation assets/metadata. They do not alter the user's working setup. [Development](https://github.com/aivrar/psychedelia-studio/wiki/Development) describes browser requirements.
