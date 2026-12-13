# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A stylized, interactive 3D model of downtown Toronto (CN Tower, Rogers Centre, Financial District, waterfront, Toronto Islands) that runs in the browser. The whole app is one file, `toronto-3d/index.html`: HTML, CSS and an inline ES module that uses Three.js 0.170.0, loaded from jsDelivr through an import map. There is no build step, package.json, linter or test suite.

It is also published as a private Claude artifact (slug `3a7516bb-f8af-4c1d-87c4-149f9dc824f7`). After editing the local file, republish with `publish_files` (`as: index.html`), using the artifact's current version as `base_version`.

## Running it

ES module imports need HTTP, not `file://`:

```
python -m http.server 8765 --directory toronto-3d
```

Then open http://localhost:8765. `.claude/launch.json` defines the same server as the `toronto-3d` preview config.

In the desktop app's browser pane, `requestAnimationFrame` gets throttled to about 1 fps, so camera flights and day/night transitions take ten seconds or more there. That is not a performance problem: GPU time per frame is about 12–16 ms. Wait it out, or time `composer.render()` directly, rather than optimizing on the basis of pane frame rates.

## Architecture (inside the module script)

- **Coordinates:** 1 unit = 1 metre. +x is east, +z is south (toward the lake), and the CN Tower is at the origin. Shoreline is at about z = 480, the rail corridor at z −275…−130, the Gardiner Expressway at z = 230 (deck height 18), and King & Bay at about (880, −640). The street grid is axis-aligned, not rotated like the real city.
- **Determinism:** all randomness goes through the seeded `rnd()` (mulberry32, seed 1976). Inserting or reordering `rnd()` calls before a generation step changes the whole generated city.
- **`bmat()` building material:** a `MeshStandardMaterial` patched with `onBeforeCompile`. It draws procedural windows from world position and normal (no textures), lights some windows at night through the shared uniform `shared.uNight`, fades windows to an average with distance using `fwidth`, and darkens building bases and roofs. Materials are cached by their options, and every variant shares the program via `customProgramCacheKey`. It works for both instanced and plain meshes.
- **Space reservation:** `reserve()` and `isFree()` keep a list of rectangles. Landmarks, roads, parks, the rail corridor and the Gardiner reserve their footprints first, and generated lots skip any reserved area. Build order matters: in `init()`, landmarks come first, then `drawGroundAndGrid` (which also reserves the south roads), then `southZones`, then `outskirts`.
- **Generated buildings:** all collected into array `B` and drawn as one `InstancedMesh` of unit boxes (base at y = 0). `gridHeight()` controls the skyline's shape through Gaussian peaks (financial core, Yonge corridor, Bloor, King West). Trees go into `trees` and become one `InstancedMesh`, built after the islands are added. Any building over 150 m automatically gets a red aviation beacon.
- **Ground:** a single canvas texture (`gc`), plus a half-resolution emissive canvas (`ec`) for street lights at night. The texture is mapped onto the extruded land shape through world coordinates (`px`/`pz` and the texture's repeat/offset). The texture clamps at its edges, so streets drawn to the canvas edge continue as streaks across the suburbs. That's why `outskirts()` keeps clear of those street lines.
- **`extrudeXZ(points, depth)`:** builds a footprint from (x, z) pairs and extrudes it upward. Land, islands, City Hall, First Canadian Place and Royal Bank Plaza all use it.
- **Lighting presets:** the `PRE` object (`day`, `sunset`, `night`) holds every lighting value, including sun angles, fog, exposure, bloom, water and cloud colours, `night` (window lights) and `dome` (night-sky opacity). `setTime()` blends them over 1.8 s, `applyPreset()` applies them, and `bakeEnv()` re-renders the PMREM environment from `envScene`. The shadow map is static (`autoUpdate = false`), so set `renderer.shadowMap.needsUpdate = true` whenever the light changes.
- **Glowing parts:** materials from `glow()` are faded in by the night value. Glass that lights up at night goes in `podGlassList`.
- **Rendering:** `EffectComposer` with a 4× MSAA half-float target, then `RenderPass`, `UnrealBloomPass` and `OutputPass`, which applies tone mapping. Water is `Water.js` with a procedurally generated normal map. Labels use `CSS2DRenderer`, and clicking one calls `flyTo(viewKey)`.
- **Settings panel:** the `opts` object in `init()` controls shadows, bloom, water reflections, clouds, traffic and render quality. `applyOpts()` applies it, and it is saved in localStorage under `toronto3d.settings`. Turning reflections off swaps the water to `flatWater` and replaces `water.onBeforeRender` with a no-op. Lighting presets update `waterMat` (the original `Water` material), not `water.material`. Stats come from `renderer.info` with `autoReset = false`, reset once per frame, so the numbers include the water's mirror render and the bloom passes.
- **Phones:** `isTouch` (coarse pointer) and `isPhone` (≤760 px wide or ≤500 px tall) are set once at load. They give touch devices a medium default quality, and give phones a 2048 shadow map and 256 px water reflections. On tall screens, `fovFor()` widens the lens and `pullFor()` moves the camera back for the start view and every `flyTo`. The CSS has two phone layouts. Portrait uses a three-row bottom bar with sideways-scrolling views and a tap-to-expand info card. Landscape (max-height 500 px) uses one scrolling row and hides the info card. Both respect `env(safe-area-inset-*)`.
- `.claude/agents/github-publisher.md` is a subagent that pushes this folder to GitHub with git and the gh CLI. Run it only after the user gives a repository name, visibility and the go-ahead.
- `toronto-3d/project.json` is a plain-language description of the project (features, settings, limitations). Keep it in sync when features change.
- **Camera views:** the `VIEWS` object holds each view's position, target, title, description and optional facts. The keys match the `data-v` buttons in the HTML and the 1–6 keyboard shortcuts.

## Constraints from artifact hosting

Scripts may only load from approved CDNs (jsDelivr `/npm/`, cdnjs, unpkg). Remote images and `fetch` calls to other hosts are blocked, so every texture must be generated in code (canvas or `DataTexture`). Keep the `<meta name="claude:search">` tag accurate when the page changes.
