# 🏡 Sleeping House

A walkable low-poly cartoon town built with [Three.js](https://threejs.org/). Click, drag to look around, and stroll the streets with WASD — no build step, no dependencies, one HTML file.

---

## Features

- **Third-person exploration** — WASD movement with smooth acceleration, sprint, crouch and jump.
- **Hybrid look controls** — uses Pointer Lock where the browser allows it, falls back to drag-to-look (and touch) everywhere else, so it works inside sandboxed iframes
- **Procedurally generated town** — a 4×4 street grid with sidewalks, dashed center lines, and randomized houses on every block
- **Varied architecture** — one- and two-story houses with pyramid roofs, chimneys, doors with knobs, framed windows, and nine pastel wall palettes
- **Central plaza** — a tiered fountain with an animated water jet, ringed by benches and trees
- **Street life** — parked cars in five colors, glowing lampposts, and scattered mini-parks
- **Collision detection** — AABB colliders for buildings and cars, circular colliders for trees, lampposts, and the fountain
- **Atmosphere** — soft shadow mapping, hemisphere + directional sun lighting, exponential distance fog, and clouds drifting across the sky

---

## Getting Started

Clone the repo and open the file. That's it.

```bash
git clone https://github.com/<your-username>/little-town.git
cd little-town
open index.html          # macOS
# or: xdg-open index.html   (Linux)
# or just drag it into your browser
```

If you'd rather serve it locally:

```bash
npx serve .
# then visit http://localhost:3000
```

Three.js loads from a CDN, so no `npm install` is required.

---

## Controls

| Input | Action |
|---|---|
| `Click` | Start exploring |
| `W` `A` `S` `D` | Move |
| `Mouse` (drag if needed) | Look around |
| `Shift` | Sprint |
| `Jump` | Jump|
| `Esc` | Release cursor (when pointer-locked) |
| `Touch drag` | Look around (mobile) |

---

## How It Works

### Rendering

A single `WebGLRenderer` with `PCFSoftShadowMap` and a device pixel ratio capped at 2. One `DirectionalLight` casts the town's shadows from a 2048×2048 shadow map, with the frustum sized to cover the full 152×152 unit playable area. A `HemisphereLight` fills in bounced sky and grass color, and a low `AmbientLight` keeps the shadowed faces from going flat black.

### Geometry Reuse

Every object in the town is assembled from four shared geometries — a box, a cylinder, a four-sided cone, and a sphere — scaled and positioned per instance. Materials are memoized in a `Map` keyed by color, so a town with hundreds of meshes only ever allocates a couple dozen `MeshLambertMaterial` objects. This is the main reason the scene stays cheap.

### Procedural Layout

The town is a grid of sixteen blocks. Each block rolls a small set of dice:

- one block is reserved for the fountain plaza
- roughly one in six becomes a mini-park with scattered trees and a bench
- the rest get four to six houses with randomized dimensions, storey counts, wall colors, roof colors, and chimneys

Houses are always oriented to face the street. Because the house body is authored along the Z axis, a 90° rotation swaps its collider extents — the collider builder checks for this and swaps width and depth accordingly.

### Collision

Two collider types, both resolved in 2D on the XZ plane:

- **Box colliders** (houses, cars) — the player is pushed out along the axis of shallowest penetration
- **Circle colliders** (trees, lampposts, fountain) — the player is pushed radially out to the circle's surface

Both are inflated by the player's radius, so the check reduces to a simple point-in-region test. The player is then clamped to the town's outer bounds.

### Controls

Pointer Lock gives the best feel, but it's silently blocked in sandboxed iframes. Rather than depend on it, `start()` attempts to acquire the lock and treats failure as a non-event: the game begins either way, and mouse look falls back to drag. A `pointerlockchange` listener keeps track of which mode is active so the same `applyLook(dx, dy)` function serves both, plus touch.

Movement uses a yaw-derived forward/right basis, normalizes diagonal input so strafing isn't faster than walking straight, and lerps velocity toward the target each frame for a bit of momentum.

---

Deliberately a single file. There's no bundler, no module graph, and nothing to configure — the whole thing is readable top to bottom in one sitting.

---

## Performance

Tested at a steady frame rate on an M2 MacBook Air.

- Four shared geometries across every mesh in the scene
- Materials memoized by color
- Pixel ratio capped at 2
- Single shadow-casting light
- Fog culls distant geometry visually; the far plane culls it literally
- No per-frame allocations in the render loop except a single reusable target vector

If you're on lower-end hardware, the easiest wins are dropping `shadow.mapSize` to 1024 and reducing the cloud count.

---

## Built With

- [Three.js r128](https://threejs.org/) — rendering
- Vanilla JavaScript, HTML, and CSS — everything else

---

## License

MIT. Do whatever you like with it.
