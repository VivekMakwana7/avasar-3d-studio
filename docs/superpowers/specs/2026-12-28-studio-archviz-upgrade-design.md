# Avasar 3D Studio — Stage 1 Technical Audit & Architectural Visualization Upgrade Plan

Date: 2026-12-28  
Target: [`studio.html`](../../../studio.html) (existing single-file Three.js application — zero rewrite, zero lost features)  
Source of truth: Existing house layout (`21'-0" × 37'-0"` G+1 Duplex, GF `10'-0"`, FF `9'-0"`) & user reference images.

---

## 1. Existing Architecture Audit

| Subsystem | Current Implementation in `studio.html` | Strengths | Limitations Found |
|---|---|---|---|
| **Engine** | Embedded Three.js r128-era (2021) + `OrbitControls` (L888–L1940), `WebGLRenderer` (`antialias`, `preserveDrawingBuffer`, `PCFSoftShadowMap`, `ACESFilmicToneMapping`, `sRGBEncoding`). | Self-contained, zero network dependencies, works offline. | Hardcoded `anisotropy = 4`; continuous unthrottled `requestAnimationFrame` renders and updates DOM overlays every frame even when idle (saturates software/mobile WebGL). |
| **Scene & Backdrop** | Flat solid `scene.background` (`0x070f1e` in Twilight) + `Fog(95, 230)` + plain ground plane & road + 2 plants (`surroundGrp`). | Mood-reactive base ground/road colors. | No sky dome or horizon gradient; no perimeter landscaping/planters/neighbor context; flat void look in Dollhouse/Facade views. |
| **House Geometry & Coordinates** | Exact calibrated `ROOMS` (14 rooms: 5 GF + 9 FF) + `EXTRA_SPOTS` (3) in feet units (`1 unit = 1 ft`). `groundGroup` and `firstGroup` built from `addWallSeg`, `addWindow`, `addFramedDoor`, `makeStaircase`, `makeFirstFloorStair`, `addBalconyParapet`. | Accurate dimensions (`21'×37'`, `10'` GF, `9'` FF), stairwell void cut cleanly, FF `G. Toilet` kitchen-side entry preserved, GF `A. Toilet` removed. | Cutaway wall caps (`matWallCap`) are dark brown (`0x26211c`) making cutaways look heavy/muddy rather than crisp architectural white; walls cannot be toggled selectively by side (`front`/`back`/`left`/`right`/`interior`). |
| **Materials & Textures** | Procedural `CanvasTexture`s at `256×256` (`128×128` for boucle/flute), `PMREMGenerator` from 6 small solid rectangles (`buildEnvForMood`), `MeshPhysicalMaterial` with clearcoat. | Zero external fetches; per-room material registry (`roomMats`) supports live repainting. | Low-res textures soften at eye level; synthetic flat-rect env map gives blocky highlights; no multi-octave marble veins, plank bevels, chevron parquet, or normal detail; lacks perimeter wall-floor contact AO. |
| **Lighting** | `HemisphereLight`, 1 shadow-casting `DirectionalLight` (2048px/1024px), 1 fill `DirectionalLight`, 17 per-room `PointLight`s (6 GF + 11 FF) + additive `glowSprites`. | Warm/cool twilight contrast, per-room cove temp & brightness slider. | Only 3 moods (`day`, `golden`, `evening` — missing dedicated `night`); PointLights inside invisible groups still present; twilight exposure (`0.90`) leaves Thick Cream walls slightly muddy; no warm balcony/exterior landscape uplights or soft window light feel. |
| **Furniture & Decor** | Procedural builders: `makePlant`, `makeSofa`, `makeCoffeeTable`, `makeBed`, `makeWardrobe`, `makeTvUnit`, `makeToiletFixtures`, `makeWasher`, `makeAcUnit`, `makeArtFrame`, `makeCounterDecor`, `makeCar`. | Room-material aware, contact AO under major items, boutique lit wardrobes, arching palm blades. | Beds lack curved/rounded bolsters, soft pillows, tufted headboard channels, and draped throws; sofas use boxy armrests; dining chairs are plain boxes; kitchen lacks recessed toe-kick, framed shaker/reveal doors, and curved faucet; SUV cabin & body are blocky boxes; exterior perimeter lacks lush architectural planter beds/boulders. |
| **Cameras & Cutaway** | 3 plan presets (`iso`, `top`, `facade`) + `HUMAN_VIEWS` (17 eye-level spots with `OrbitControls` disabled, drag-to-look, pinch/wheel FOV zoom, doorway hotspots). | Smooth cubic easing, portrait pull-back, 360° head-turn camera. | Missing **Architectural Dollhouse** (wide auto-framed 3/4 view with roof off & front exterior cutaway option) and **Full Building** presets; missing individual wall/roof cutaway controls. |
| **Labels & Presentation** | `.room-label` pills projected via `updateOverlays()` every frame with pairwise de-overlap. | Clamped inside viewport avoiding drawer overlap. | Always shows dimensions + name + CTA on desktop; slightly bulky in Dollhouse mode; no separate **Dimensions** toggle or **Clean Render** (zero-annotation screenshot) toggle; updates DOM `left/top` every frame unconditionally. |
| **State, Save & Export** | `STORAGE_KEY` (`avasar_designer_v4_state`), `LOOKS_KEY`, `#design=` hash links, `BOQ` calculator, PNG/JSON/TXT exports. | Solid compact serialization & backward-compatible `hydrateCompact()`. | New fields (`wallCutaway`, `showDims`, `cleanMode`, `night` mood, `perf` quality) must default cleanly without breaking existing saved looks/links. |
| **Geometry / Performance** | `addBox` calls `new THREE.BoxGeometry(w,h,d)` on every call (~400+ unique geometries); slats & louvers are individual meshes; no `InstancedMesh`. | Small overall polygon count. | Excessive unique geometries, no geometry cache or `InstancedMesh` for slats/shrubs, `envCache` never disposed on teardown, `updateOverlays` runs redundant DOM layout reads every frame. |

---

## 2. Incremental Implementation Plan (Stages 2–8)

1. **Stage 2 — Architectural Materials, Textures & Geometry Cache:**
   - Add `getBoxGeo(w,h,d)` / `getCylGeo(...)` geometry caching (reuses identical geometries automatically across walls, slats, moldings, legs, steps, etc.) and `MAX_ANISO = Math.min(8, renderer.capabilities.getMaxAnisotropy())`.
   - Upgrade all floor/wall/wood/tile/rug/art procedural maps to crisp `512×512` (and `256×256` bump maps), add subtle multi-octave Italian/Calacatta marble veining, beveled plank wood textures, `chevronOak` option, realistic subway tile bevels, plaster micro-relief, and **paired roughness/bump detail**.
   - Add **crisp off-white architectural wall caps** (`matWallCap`) matching the reference dollhouse aesthetic + **perimeter wall-floor soft AO strip texture** inside every room (`addFloorEdgeAO`).
   - Add subtle exterior architectural base plinth & **perimeter landscaping beds** (layered lush shrubs + smooth river stones around front/side edges, never changing the `21'×37'` plot dimensions or interior rooms!).

2. **Stage 3 — Wall/Roof Cutaway System & 6-Mode Camera System:**
   - Tag every exterior wall (`front`, `back`, `left`, `right`) and `interior` partition mesh (plus attached wall caps/headers, **strictly keeping doors, windows, furniture, and fixtures visible!**) via `cutawayWalls` registry.
   - Add clean UI controls in **Decor / Cutaway**: Roof toggle, Front / Back / Left / Right Exterior wall toggles, Interior wall toggle, plus one-click presets (`Dollhouse Cut`, `All Walls`, `Complete Bldg`, `Exploded`).
   - Add **6 Camera Modes** with smooth `Box3` auto-framing for **Architectural Dollhouse** and smooth cubic transitions:
     `Top Plan` · `Isometric` · `Dollhouse` *(wide 3/4 elevated auto-framed hero!)* · `Eye-Level` · `Facade` · `Full Building` *(switches to `duplex` + shows roof + street hero)*.
   - Keep `OrbitControls` rotate/zoom/pan fully functional in all non-eye views.

3. **Stage 4 — Lighting Presets, Sky Dome & Equirectangular HDRI:**
   - Add a **4-preset lighting system**: `Daylight` (crisp Ref-2 studio brightness!), `Golden Hour`, `Twilight` *(default matching showcase)*, and `Night` (deep indigo sky with dramatic warm 3000K architectural lighting!).
   - Replace the 6 crude flat rects in `buildEnvForMood()` with a **smooth `512×256` gradient equirectangular HDR environment map** (`PMREMGenerator.fromEquirectangular`) so marble, brass, glass, TV, and car paint reflect realistic softboxes & sky gradients.
   - Add a **mood-reactive inverted Sky Dome** (`SphereGeometry(200, 32, 20)`) with soft horizon gradients and faint warm society skyline bokeh in Twilight/Night.
   - Add warm exterior balcony/planter accent glow halos & subtle cinema vignette overlay (`#canvas-wrap::after`).

4. **Stage 5 — Sculpted Furniture & Architectural Decor Upgrades:**
   - Upgrade **Sofas** (soft rounded arm bolsters, piped cushion seams, angled tufted back cushions, draped throw blanket), **Beds** (channel-tufted headboard, rounded duvet edge, layered 4-pillow stack, textured throw runner, glowing fabric bedside lamps, soft sconce rings), **Wardrobes** (recessed shaker/panel doors, brass edge pulls, lit hanging alcove with curved hangers), **Kitchens** (toe-kick plinth, door reveal grooves, gooseneck curved brass faucet, deep sink bowl, burner grates, range hood bevel, pendant lights, spice jars), **Dining set** (rounded travertine tabletop, sculpted curved backrest chairs), **Balcony bistro** (slender brass legs, curved woven seats), **Car/SUV** (multi-tier sculpted tapered cabin, windshield/side-glass bevel, side mirrors, roof rails, glowing DRL lightbars), and **Perimeter Shrubs** (instanced multi-blade lush bushes + smooth stones around plot edge).
   - Use **`THREE.InstancedMesh`** for fluted TV slats, mirror-wall slats, compound gate louvers, and exterior shrub clusters.

5. **Stage 6 — Refined Labels, Dimensions & Clean Render Mode:**
   - Compact, crisp frosted labels with minimal visual footprint.
   - Separate toggles: **Labels** (`showLabels`), **Dimensions** (`showDims`), and **Clean Render** (`cleanMode` — hides all labels, dimensions, selection ring, hints, and chrome-lite for crisp PNG captures!).
   - Dirty-check `updateOverlays()` against camera matrix + viewport + state hash so idle frames incur zero DOM thrashing.

6. **Stage 7 — Quality Presets, Resource Disposal & Full Feature Verification:**
   - Add **3 Quality Presets**: `Performance` (DPR 1.0, 1024px basic shadows, lean env), `Balanced` (DPR 1.25, 1024px PCFSoft, medium env), `Ultra PBR` (DPR ≤ 2.0, 2048px PCFSoft, full equirectangular HDRI, glow halos, soft AO).
   - Add clean resource disposal on texture/env regeneration and pause render when `document.hidden`.
   - Backward-compatible state migration (all new state fields default safely so existing `localStorage` & `#design=` links never break).
   - Verify syntax (`node --check`), verify every existing feature programmatically & visually, and inspect **multiple real WebGL screenshots** (`Dollhouse` Daylight & Twilight, `Top Plan`, `Full Building`, `Exploded`, `Ground Floor`, `FF Hall Eye View`, `Cutaway front wall hidden`, `Clean Render`, mobile `390×844`) side-by-side against Reference Images 1 & 2!

7. **Stage 8 — Final Comparison, Code Review, Merge & Live Publish:**
   - Independent read-only diff review, fix any Important/Critical findings, merge to `main`, push to GitHub Pages, verify `https://vivekmakwana7.github.io/avasar-3d-studio/studio.html` returns `200`, and deliver final side-by-side summary + live URL!
