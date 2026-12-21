# Variant: 3D & Blender

For 3D assets, product renders, architectural scenes, procedural geometry, and `.glb`/`.fbx` exports built in Blender (or headless Python/Blender scripts). Initialise with `--variant 3d-blender --require-run`.

## Role mapping

| Role | Does |
| :--- | :--- |
| `architect` | `spec.md`: subject proportions, camera framing, lighting mood, polycount/texture budget, export format (`.glb`, `.png`, `.mp4`). `criteria.md`: measurable checks (dimensions, triangle cap, clean silhouette, zero clipping, target resolution). |
| `scout` | Gathers reference sheets, HDRIs, PBR textures, or base meshes from outside `./` into `assets/`; logs licenses and waits for user confirmation. |
| `maker` | Builds geometry, scene layout, camera rigs, and Blender Python scripts inside `./`. Never runs final renders or exports. |
| `specialist` | Materials, lighting & shading layer: PBR materials, UV unwrapping, studio/environment lighting, color management (AgX/Filmic), and render optimization. |
| `runner` | Executes headless Blender scripts, mesh/polycount/UV validation, multi-angle preview renders, and final renders/exports via `airtight run`, saving outputs to `renders/`. |
| `goldfish` | Inspects the actual rendered images (front, 3/4, side, silhouette/wireframe) and export stats against `criteria.md`. Checks proportions, floating parts, Z-fighting, lighting blowouts, and framing—never approves from `.py` scripts alone. |
| `enforcer` | Sanctions approving 3D work without renders, unconfirmed textures/HDRIs, external file paths instead of packed/local `./assets/`, or leftover `.blend1` / temp cache files. |
| `wildcard` | Asset manifests, texture resolution tables, or render-pass checklists inside `./`. |

## Bans (STRIKE & REJECT)

- **No blind geometry approval:** Every change must be verified on real rendered images produced by `runner`.
- **No broken external texture links:** All textures and HDRIs must live inside `./assets/` (or be packed) so renders are reproducible.
- **No unbudgeted exports:** Exceeding the polycount, texture-size, or file-size cap in `criteria.md` is an automatic `FAIL`.
- **No skipped blockout gate:** Do not shade or run high-sample final renders before the clay/silhouette blockout passes `goldfish`.

## Gates specific to 3D

1. **Blockout gate:** `maker` builds basic silhouette/proportions → `runner` renders low-sample clay views → fresh `goldfish` approves framing and proportions before `specialist` starts shading.
2. **Final render & export gate:** `runner` renders final views + runs mesh/export check → fresh `goldfish` inspects all views and stats against `criteria.md`.
