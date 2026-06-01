# Smart Scatter — grass scattering for Blender 5.x, no node editing

Scatter instanced grass over any surface with one click. The add-on builds the
Geometry Nodes tree for you, so you never open the node editor — and it ships
the viewport-proxy controls that keep a big grass field from killing your
viewport while you work.

Built for a one-person film workflow: you want a grass field fast, you want the
viewport to stay responsive while you block out shots, and you want full density
only at render time.

## Why grass fields lag (and how this fixes it)

A grass field is heavy for a few specific reasons. The add-on targets them:

| Cause of lag | What the add-on does |
|---|---|
| Real geometry per blade | Uses **instancing** (Geometry Nodes), one source blade reused everywhere |
| Full density in the viewport | **Viewport proxy** via Simplify shows ~10% in viewport, 100% at render |
| High-poly blades | Generates a **low-poly** tapered blade (a handful of verts) |
| Hand-wiring nodes | The whole node tree is **built from Python**; you just move sliders |

## Layout

```
smart_scatter/                 # the add-on (zip this folder to install)
  __init__.py                  # properties, operators, panel
  blender_manifest.toml        # Extension metadata (Blender 4.2+/5.x)
  grass.py                     # procedural low-poly grass blade (pure math + bpy)
  nodes.py                     # builds the scatter Geometry Nodes tree from Python
  scatter.py                   # applies the modifier + viewport-proxy / density
tests/test_grass.py            # blade geometry tests (run with plain Python)
```

## Install (Blender 4.2+ / 5.x)

- Zip the `smart_scatter` folder (so the zip contains
  `smart_scatter/__init__.py` and `smart_scatter/blender_manifest.toml`).
- Blender > Edit > Preferences > Get Extensions > dropdown > **Install from Disk…**
- Enable "Smart Scatter".

## Use

1. Select your ground / terrain mesh.
2. Open the 3D Viewport sidebar (**N**) > **Scatter** tab.
3. Hit **Scatter Grass**. A grass blade + green material are created
   automatically the first time.
4. Tune **Density / Scale / Scale Random / Seed** — updates live.
5. Leave **Light viewport (proxy)** on while modelling; render uses full density
   regardless.

## Scope

**Works now**
- One-click scatter over any mesh surface
- Auto-generated low-poly grass blade + material (you don't need a model)
- Live density / scale / scale-variation / seed controls
- Random Z-spin and downward scale variation so it doesn't look tiled
- Viewport proxy (Simplify) to keep the viewport fast; full density at render

**Not yet**
- Aligning blades to the surface normal on slopes (currently upright + spin)
- Camera frustum culling (only scatter what the shot sees) — the big win for
  wide environment shots, planned next
- Distance LOD (mesh near / alpha card far)
- Density painting (vertex-group / texture masks)
- Multiple scatter layers (grass + flowers + rocks)

## Test

```bash
python tests/test_grass.py
```

Validates the blade geometry (vertex/face counts, indices in range, taper,
stands on +Z, leans forward) without needing Blender.

## Status / honesty note

The pure-Python parts (blade geometry) are unit-tested. The `bpy` /
Geometry-Nodes parts are written against the Blender 4.x/5.x API and
compile-checked, but must be run inside Blender 5.1 to confirm the node sockets
wire up as expected. If a socket name/index differs on your build, it's a quick
fix in `nodes.py`.

## Roadmap

1. Align instances to surface normal (stand up correctly on slopes).
2. Camera frustum culling — only scatter inside the active camera's view.
3. Distance-based LOD.
4. Density masks (paint where grass grows).
5. Layer system for mixed vegetation.
