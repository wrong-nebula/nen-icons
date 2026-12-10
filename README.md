# nen-icons

![nen-icons preview](preview.png)

**256 icons (512 SVGs)** crafted for 3D, CAD, sculpting, UV & texture, shader nodes, lighting, rendering, camera, rigging, simulation, VFX, NLE video editing, 2D vector/photo, and creative studio interfaces.

- **Interactive specimen & live 3D/iOS/NLE demos:** [icons.wrong.systems](https://icons.wrong.systems)
- **Two complete corner styles:** `rounded/` (256 SVGs) and `sharp/` (256 SVGs) with matched metaphors and optical weight
- **Pure single-color monochrome:** `currentColor` only — zero grays, zero `stroke-opacity`, zero `fill-opacity`
- **Optional interruptible micro-motion:** transform-only, GPU-composited CSS transitions (`<240ms`, fine-pointer hover gated, `prefers-reduced-motion` safe)
- **Zero-orphan grid geometry:** all 14 categories are divisible by 4 (`256 = 2^8` icons)
- **MIT Licensed**

---

## Repository Contents

| Path | Description |
| --- | --- |
| `rounded/*.svg` | 256 static `24×24` SVGs (`stroke-width="2"`, `round` caps & joins) |
| `sharp/*.svg` | 256 static `24×24` SVGs (`stroke-width="2"`, `square` caps, `miter`/`bevel` joins, `butt` interior seams) |
| `StudioIcons.tsx` | Typed React component (`StudioIcon`, `StudioIconName`, `STUDIO_ICON_MOTION`) |
| `studio-icons-motion.css` | Optional interruptible CSS micro-motion stylesheet (zero dependencies) |
| `icons.json` | Machine-readable manifest (all 256 icons / 512 variants, compatible with `icon_tool.py check`) |
| `catalog.json` | Icon metadata (`id`, `category`, `apps`, `label`) |
| `AGENT_PROMPT.md` | Drop-in prompt for using or extending the pack with AI coding agents |

---

## Quick Start

### React / TypeScript

Copy `StudioIcons.tsx` and `studio-icons-motion.css` into your project (or import directly from this repo):

```tsx
import { StudioIcon } from "./StudioIcons";
// StudioIcons.tsx automatically imports ./studio-icons-motion.css

// Static by default (recommended for high-frequency toolbars & shortcuts)
<StudioIcon name="extrude" variant="rounded" size={16} />

// Sharp corner variant + full-icon custom color
<StudioIcon name="orbit-view" variant="sharp" size={20} color="#ffffff" />

// Opt-in interruptible micro-motion on hover (fine-pointer devices only)
<StudioIcon name="aperture" variant="rounded" animate="hover" size={20} />

// Programmatic engaged state (active tool or toggle)
<StudioIcon name="keyframe" variant="rounded" animate="active" size={20} />
```

### Raw SVG (HTML / CSS / Any Framework)

Every icon in `rounded/` and `sharp/` is a standalone, self-contained `24×24` SVG colored via `currentColor`:

```html
<button style="color: #ffffff">
  <!-- Inline rounded/sculpt.svg or sharp/sculpt.svg -->
</button>
```

---

## Design Contract & Extending the Pack

Every icon obeys a strict optical and geometric contract verified with `icon_tool.py check icons.json` (`512/512` variants OK) and `icon_tool.py audit . --strict --use-size 16` (`0` findings):

- `viewBox="0 0 24 24"`, `2..22` optical safe area, `stroke-width="2"`
- Pure monochrome `currentColor` — no opacity hacks, no multi-tone grays, no `stroke-dasharray`
- Crisp `16px` readability verified on both `#000000` dark and `#ffffff` light surfaces
- Full metaphor and motion-part parity between `rounded/` and `sharp/`

See [`AGENT_PROMPT.md`](AGENT_PROMPT.md) for a ready-to-paste prompt to use or extend `nen-icons` with an AI agent.

---

## Full Icon Directory (256 Icons · 14 Categories)

| Category | Count | Icons |
| --- | ---: | --- |
| 3D Modeling & CAD | 16 | `extrude`, `bevel`, `loft`, `revolve`, `subdivide`, `loop-cut`, `mirror`, `cloner`, `sweep`, `shell`, `sketch`, `spin-screw`, `array-grid`, `lattice`, `solidify`, `shrinkwrap` |
| Mesh Editing | 16 | `knife`, `knife-project`, `inset`, `bridge`, `merge-weld`, `weld-distance`, `smooth`, `decimate`, `fill-cap`, `edge-slide`, `vertex-slide`, `rip-edge`, `dissolve`, `split-mesh`, `separate`, `join-mesh` |
| Transform & Selection | 16 | `pivot-origin`, `move`, `rotate`, `scale`, `gizmo-toggle`, `select-vertex`, `select-edge`, `select-face`, `select-box`, `select-circle`, `align-objects`, `distribute`, `proportional-edit`, `magnet-snap`, `invert-select`, `flip-normals` |
| Sculpt & Topology | 12 | `sculpt`, `weight-paint`, `sculpt-draw`, `sculpt-grab`, `sculpt-smooth`, `sculpt-inflate`, `sculpt-pinch`, `sculpt-flatten`, `clay-strips`, `sculpt-mask`, `dyntopo`, `voxel-remesh` |
| UV & Texture | 12 | `uv-unwrap`, `normal-map`, `noise-map`, `bake-texture`, `pack-islands`, `average-islands`, `uv-seam`, `uv-pin`, `uv-relax`, `project-view`, `smart-uv`, `checker-map` |
| Materials & Shader Nodes | 20 | `shader-node`, `base-color`, `roughness`, `metalness`, `emission`, `opacity`, `node-mix`, `node-add`, `node-multiply`, `image-texture`, `gradient`, `voronoi`, `musgrave`, `ambient-occlusion`, `displacement`, `transmission`, `subsurface`, `clearcoat`, `anisotropy`, `material-preview` |
| Lighting & Rendering | 24 | `area-light`, `spot-light`, `hdri-dome`, `render-region`, `denoiser`, `point-light`, `sun-light`, `ies-light`, `portal-light`, `light-group`, `volume-scatter`, `fog-atmosphere`, `caustics`, `motion-blur`, `depth-pass`, `normal-pass`, `cryptomatte`, `render-samples`, `adaptive-sampling`, `denoise-quality`, `render-settings`, `output-image`, `rendered-view`, `render-queue` |
| Camera & Viewport | 20 | `aperture`, `depth-of-field`, `camera`, `ortho-persp`, `camera-view`, `focal-length`, `focus-distance`, `sensor-size`, `safe-frame`, `comp-guides`, `camera-track`, `ortho-views`, `local-view`, `isolate`, `xray-mode`, `overlays`, `orbit-view`, `pan-hand`, `frame-selected`, `split-viewport` |
| Animation & Rigging | 16 | `keyframe`, `graph-editor`, `timeline`, `dope-sheet`, `armature`, `pose-mode`, `rig-ik`, `rig-fk`, `pole-target`, `constraint`, `driver`, `shape-key`, `nla-tracks`, `bake-anim`, `pose-library`, `mirror-pose` |
| Simulation & VFX | 20 | `particles`, `track-matte`, `onion-skin`, `rigid-body`, `cloth`, `fluid`, `smoke-fire`, `force-field`, `collision`, `sim-cache`, `bake-sim`, `glare`, `defocus`, `vector-blur`, `chroma-key`, `vfx-tracker`, `stabilize`, `roto`, `premultiply`, `alpha-over` |
| Video & NLE Editing | 24 | `curves-tone`, `color-wheels`, `razor-blade`, `ripple-trim`, `playhead`, `waveform`, `transition`, `speed-remap`, `nest-clip`, `nle-slip`, `nle-slide`, `roll-edit`, `nle-lift`, `nle-extract`, `nle-overwrite`, `nle-insert`, `multicam`, `video-scopes`, `media-proxy`, `conform`, `play`, `pause`, `loop-playback`, `timeline-marker` |
| 2D Vector, Photo & UI | 24 | `pen-tool`, `boolean-union`, `boolean-subtract`, `frame-artboard`, `auto-layout`, `component`, `mask-clip`, `snap-grid`, `histogram`, `eyedropper`, `lasso-select`, `magic-wand`, `clone-stamp`, `healing-patch`, `pathfinder`, `offset-path`, `simplify-path`, `join-paths`, `text-type`, `layout-constraints`, `variants`, `prototype`, `group`, `ungroup` |
| General & Utility | 24 | `undo`, `redo`, `save`, `export`, `import`, `duplicate`, `delete`, `visibility`, `lock`, `search`, `filter`, `sort`, `preferences`, `hotkeys`, `measure`, `annotate`, `bookmark`, `collection`, `outliner`, `properties`, `modifier-stack`, `multires`, `apply`, `clear` |
| wrong.systems & NEN Stack | 12 | `sculta`, `hullyeah`, `bonedry`, `jolteon`, `rootcause`, `clipen`, `planner`, `solid`, `wireframe`, `splat`, `sdf`, `soft-body` |

---

## Credits

- **Icon design methodology & audit tooling:** [`icon-design`](https://github.com/Jaksenc/icon-design) skill by **Jaksen Charles** (`@Jaksenc`)
- **Motion engineering philosophy:** **Emil Kowalski** ([emilkowal.ski](https://emilkowal.ski))
- **Interface craft:** **Impeccable** ([impeccable.style](https://impeccable.style))
- **In-situ showcase framing:** **Benji Taylor** ([stageshow](https://github.com/benjitaylor/skills))
- **Live specimen & download:** [icons.wrong.systems](https://icons.wrong.systems)

## License

[MIT](LICENSE) © 2026 [wrong.systems](https://wrong.systems)
