# Cat & Dog Carousel

A single self-contained `index.html` showcasing 5 interactive versions of a cute Cat & Dog Carousel, progressing from hand-drawn ASCII art to a full Three.js 3D scene.

Built by **DeepSeek V4.1 Flash 1214** via **OpenCode**.

## Versions

- **V1** — Static ASCII quadruped cat & dog (side-view, four legs each; click to pet them).
- **V2** — Static ASCII carousel with canopy, string lights, brass poles, platform, and cat & dog riders.
- **V3** — Monochrome 3D rotating ASCII carousel rendered with a software rasterizer and per-cell Z-buffer (spin, zoom, pause, Z-buffer view, lighting ramp).
- **V4** — Colored 3D rotating ASCII carousel using the same depth-tested engine with material colors, glowing bulbs, and selectable themes.
- **V5** — True 3D Three.js (`0.160.0` via unpkg ES module importmap + OrbitControls) carousel with non-humanoid quadruped cats and dogs riding horses, brass poles placed radially in front of the riders, hooves firmly attached inside their leg groups, and natural untwisted horse necks/heads.

## Usage

Open `index.html` in a modern browser with internet access (for V5's Three.js CDN import), or serve the folder over HTTP. Switch versions using the navigation bar. V5 supports drag-to-orbit, scroll-to-zoom, and right-drag-to-pan.
