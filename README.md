# Voxel World

An ambitious free browser Minecraft-like built with Three.js.

**Play it live** after cloning: just open with any static server (no build step).

## Features

- Chunked streaming world (16×64×16)
- Procedural terrain with hills, caves, beaches
- **Better trees** (tall + short variants)
- First-person controls, gravity, jump, sprint
- **Fly mode** (`F`) and **swimming** in water
- Break / place blocks with 9-slot hotbar
- **Day / night cycle** (sky, lighting, sun arc)
- **Minimap** (top-right)
- Selected block name popup
- Regenerable worlds (`R`)

## Quick start

```bash
git clone https://github.com/gamedesigner-tech/voxel-world.git
cd voxel-world
python3 -m http.server 8080
```

Open http://localhost:8080 and click to play.

Or use `npx serve .` / Live Server in VS Code / Cursor.

## Controls

| Input | Action |
|-------|--------|
| Click | Capture mouse |
| WASD | Move |
| Space | Jump / swim up |
| Shift | Sprint / swim down / fly down |
| Mouse | Look |
| LMB | Break |
| RMB | Place |
| 1–9 / Scroll | Hotbar |
| F | Toggle fly |
| R | New world |
| Esc | Release mouse |

## Tech

- Pure ES modules + Three.js r170 (CDN import map)
- Custom seeded noise (no extra libs)
- Face-culled vertex-colored meshes
- Simple DDA raycast + AABB physics
- Zero build / zero `node_modules` required

Made so you can compare approaches and keep extending it.
