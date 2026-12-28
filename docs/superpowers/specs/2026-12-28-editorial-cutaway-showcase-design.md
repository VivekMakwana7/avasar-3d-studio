# Editorial Wide-Cutaway Showcase Design

Date: 2026-12-28  
Repo: `avasar-3d-studio`  
Scope: Small change — Approach A (100% free)

## Intent & Why
Match the wide, photorealistic, editorial cutaway presentation shown in the user's four reference screenshots (`avivashishta.com/vd/residence`) for **Avasar Bunglows (`21'-0" × 37'-0"` G+1 Duplex)** using zero paid tools or video credits.

## Goals
- Deliver a **full-bleed, low-angle (~35°) wide horizontal cutaway** for First Floor and Ground Floor, keeping Avasar Bunglows' exact rooms, Thick Cream (`#d3c4a6`) & Crisp Off-White (`#f4f1ea`) palette, fluted walnut TV wall, sage-and-oak kitchen, staircase, and white SUV bay.
- Replace the empty navy void behind the cutaway with a realistic **twilight society/greenery/sky backdrop** visible past the balcony glass and windows.
- Upgrade [`index.html`](../../../index.html) `#scene-plan` to the restrained editorial look from the references:
  - Whisper-thin minimal top navigation bar.
  - Edge-to-edge dollhouse viewport with **pointer/touch 3D parallax glide** and subtle ambient warm-lamp/twilight glow animation (free alternative to paid video loops).
  - **Clean hover-only room markers** (subtle glowing dot by default; frosted label appears on hover/focus/row-sync instead of always-visible gold pills).
  - **Compact floating frosted-navy Residence card** on the right (matching the screenshots' serif title, stats row, direct room links with `→`, floor switcher, and toggle/collapse button to inspect the full cutaway unobstructed).
- Keep existing `assets/ff_plan.jpg`, `assets/gf_plan.jpg`, and `assets/duplex_plan.jpg` intact (and keep `duplex` view working cleanly).
- Fix the stale `ff_master_crop.jpg` / `gf_rear_crop.jpg` note in [`README.md`](../../../README.md).

## Non-Goals & Anti-Goals
- No paid AI video APIs (Higgsfield/Seedance/Kling) or external paid assets.
- No Blender modeling/baking pipeline or `.glb` overhaul.
- No edits to [`studio.html`](../../../studio.html) in this pass (remains linked as the Live 3D Editor).
- Anti-goal: Permanent pill clutter covering rooms, or distorting the actual Avasar Bunglows room adjacency (e.g., FF `G. Toilet` entered strictly from the Kitchen wash side; GF `A. Toilet` removed).

## Constraints
- Single static `index.html` with local relative `./assets/*.jpg` images; zero build step or npm dependencies.
- Preserve existing keyboard navigation (`Esc`, `ArrowLeft`/`ArrowRight`, `Space`), mobile bottom-sheet drawer, swipe gestures, share button, and Auto Tour mode.
- Respect `prefers-reduced-motion: reduce`.

## Approaches Considered
1. **Approach A — Showcase Cutaway Upgrade in `index.html` + New Wide Front-Cutaway Renders *(Selected)***  
   Closest visual match to the screenshots at \$0; fast, zero external modeling, instant mobile performance. Trade-off: smooth 2.5D parallax drift instead of free 360° orbit (live orbit remains in `studio.html`).
2. **Approach B — Free Blender Cycles Baked `.glb` → `studio.html`**  
   Free software + CC0 Poly Haven assets with true 360° orbit, but requires multi-day manual 3D modeling and baking outside this repo.
3. **Approach C — Approach A + Free Lighting Polish in `studio.html`**  
   Same showcase upgrade plus higher-res procedural textures and twilight contrast tuning in `studio.html`; deferred to keep this pass focused.

## Decided Design Details
- **New Hero Assets (generated via built-in image tool using existing repo renders as references):**
  - `assets/ff_cutaway_wide.jpg` (16:9 landscape wide low-angle front cutaway of First Floor).
  - `assets/gf_cutaway_wide.jpg` (16:9 landscape wide low-angle front cutaway of Ground Floor).
  - `assets/duplex_plan.jpg` stays unchanged for the `Full G+1 Duplex` stack view.
- **UI & Motion Changes in `index.html`:**
  - Full-bleed `#scene-plan` stage (no 360px permanent right gutter on desktop; image fills viewport cleanly with subtle dark vignette into midnight navy `#060f24`).
  - Whisper-thin `.top-nav` bar with crisp uppercase links and subtle frosted glass only on hover/action buttons.
  - Compact floating `.spec-card` (`Residence A · Level 01` / `Residence B · Level 00`, serif title, 3-column stats strip, slim room links with `→`, collapsible toggle button so users can view the full cutaway cleanly just like the reference reel, plus bottom-sheet toggle preserved on mobile).
  - `.room-pin` defaults to a minimal glowing dot marker; expands into a frosted label pill on hover/focus/active-row sync (always readable label on touch screens when tapped or in list).
  - Pointer-driven 3D parallax (`rotateX` / `rotateY` / `translate3d` capped subtly) on `.dollhouse-frame` plus CSS ambient warm cove glow overlays calibrated per floor, disabled when `prefers-reduced-motion: reduce`.
  - Updated `FLOORS.first.x/y`, `FLOORS.ground.x/y`, and `FLOOR_CROP` coordinates verified visually against the newly generated renders.
- **Left to Builder:** Exact CSS glow positions, cubic-bezier timings, responsive breakpoint padding, and minor visual verification tuning in headless/browser preview after inspecting the generated wide renders.
