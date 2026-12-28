# Editorial Wide-Cutaway Showcase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade Avasar Bunglows' [`index.html`](../../../index.html) cutaway showcase to a full-bleed, wide low-angle editorial cutaway presentation matching the reference screenshots using 100% free tools and local assets.

**Architecture:** Generate two new `16:9` low-angle front-cutaway renders (`ff_cutaway_wide.jpg`, `gf_cutaway_wide.jpg`) referenced from the existing repo plans so room adjacency and materials remain faithful, then update `#scene-plan`, `.top-nav`, `.spec-card`, and `.room-pin` in the single-file static `index.html` to add edge-to-edge framing, hover-only marker labels, a compact collapsible frosted-navy Residence card, pointer 3D parallax, and subtle ambient warm-light CSS glows. Keep `studio.html` untouched and preserve existing backup plan renders.

**Tech Stack:** Static HTML5, CSS3 (backdrop-filter, CSS 3D transforms, keyframes), vanilla ES2020 JavaScript, Python 3 `http.server` + Node `--check` for local verification, built-in `generate_image` tool (100% free).

**Spec:** [`docs/superpowers/specs/2026-12-28-editorial-cutaway-showcase-design.md`](../specs/2026-12-28-editorial-cutaway-showcase-design.md)

## Global Constraints
- Zero paid APIs, video credits, npm dependencies, or build steps; keep `index.html` single-file with relative `./assets/*.jpg` paths.
- Do not modify `studio.html` or delete/overwrite `assets/ff_plan.jpg`, `assets/gf_plan.jpg`, or `assets/duplex_plan.jpg`.
- Preserve Avasar Bunglows layout truth: Thick Cream (`#d3c4a6`) walls & Crisp Off-White (`#f4f1ea`) ceiling; FF `G. Toilet` entered strictly from the Kitchen-side wash zone (solid backlit oval mirror & console facing Hall); GF `A. Toilet` removed with open kitchen walkway and SUV bay behind floral CNC gates.
- Preserve keyboard shortcuts (`Esc`, `ArrowLeft`/`ArrowRight`, `Space`), mobile bottom-sheet drawer, swipe gestures, share button, and Auto Tour reel mode.
- Respect `prefers-reduced-motion: reduce`.

## Review Focus
1. **Desktop card blocking rightmost room:** Compact `.spec-card` must collapse/expand via `#btn-spec-collapse` / `#btn-spec-expand`, leaving the full cutaway unobstructed when collapsed.
2. **Touch devices without hover:** `.room-pin` dots stay visible and tappable (`>= 28px` hit target), while the bottom-sheet drawer keeps room names/thumbnails easily accessible on mobile.
3. **Inline parallax overriding scene transitions:** Pointer-driven 3D `transform` must pause and clear whenever `#scene-plan` is inactive, entering a room (`.entering-room`), or during Auto Tour transitions.
4. **Reduced motion compliance:** When `prefers-reduced-motion: reduce` matches, parallax tilt, ambient glow pulses, and pin dot ripples are disabled.
5. **Asset & coordinate integrity:** All `./assets/*.jpg` references in `FLOORS` and `preloadAll()` must resolve on disk, backup plans remain untouched, and pin `x%`/`y%` + glow coordinates match the generated wide renders visually.

---

### Task 1: Generate Wide Low-Angle Front-Cutaway Renders

**Files:**
- Create: `assets/ff_cutaway_wide.jpg`
- Create: `assets/gf_cutaway_wide.jpg`

**Interfaces:**
- Consumes: `assets/ff_plan.jpg`, `assets/gf_plan.jpg`, `assets/facade.jpg` (image references).
- Produces: Two optimized `16:9` JPEG assets (`assets/ff_cutaway_wide.jpg`, `assets/gf_cutaway_wide.jpg`) with verified room pixel coordinates (`x%`, `y%`) and warm-light coordinates for Task 3.

- [ ] **Step 1: Generate First Floor wide cutaway image**
  Call `generate_image` (`AspectRatio: "16:9"`, `ImageName: "ff_cutaway_wide"`) passing `assets/ff_plan.jpg` and `assets/facade.jpg` as references. Prompt for a wide horizontal low-angle (~35°) photorealistic architectural cutaway spanning ~88–92% of the frame with the front wall sliced low so you peer into all rooms simultaneously (Master Bed, G. Toilet with kitchen-side entry & backlit oval mirror facing Hall, Fluted Walnut TV wall & curved cream bouclé seating in Drg. Hall, L-shaped sage-and-oak Modular Kitchen, Child/Guest Bed, UP/DN staircase, front glass balcony). Use Thick Cream (`#d3c4a6`) walls, warm 3000K LED cove/under-cabinet/bedside lamp pools, and a twilight Indian bungalow society/palms/deep-blue evening sky visible behind the balcony & windows instead of an empty void.

- [ ] **Step 2: Generate Ground Floor wide cutaway image**
  Call `generate_image` (`AspectRatio: "16:9"`, `ImageName: "gf_cutaway_wide"`) passing `assets/gf_plan.jpg` and `assets/facade.jpg` as references. Prompt for the same wide horizontal low-angle (~35°) photorealistic cutaway filling ~88–92% of the frame: white floral CNC gates sliced low, covered SUV bay with white SUV, dog-leg staircase, expansive extended 10ft Drg. Hall (**no GF toilet**), fluted walnut TV wall on the solid bedroom partition with open walkway to the sage-and-oak L-shaped Kitchen, rear Bedroom with warm sconces and sheer drapes, and twilight greenery/sky peeking past the side/rear windows & street edge.

- [ ] **Step 3: Convert generated artifacts to optimized `assets/*.jpg` and verify visually**
  Convert PNG/WebP outputs to high-quality JPEGs (`assets/ff_cutaway_wide.jpg`, `assets/gf_cutaway_wide.jpg`, max width 1920px, ~88 quality, keeping repo size lean) using Python Pillow / `ffmpeg` — whichever is available. Inspect both images with `view_file` to verify room layout truth, zero garbled geometry, warm twilight realism, and record exact `(x%, y%)` coordinates for every pin in `FLOORS.first.rooms` and `FLOORS.ground.rooms` (plus 2–3 key warm-light center coords per floor). Regenerate once if a major layout error appears (e.g., GF toilet reappearing or wrong stair placement).

- [ ] **Step 4: Confirm existing backup assets are untouched**
  Run: `ls -lh assets/ff_plan.jpg assets/gf_plan.jpg assets/duplex_plan.jpg assets/ff_cutaway_wide.jpg assets/gf_cutaway_wide.jpg`
  Expected: All 5 files exist and original 3 plans retain their original sizes/timestamps.

---

### Task 2: Editorial Cutaway Layout, Minimal Nav, Collapsible Card & Hover Markers in `index.html`

**Files:**
- Modify: `index.html` (CSS for `.top-nav`, `#scene-plan`, `.plan-layout`, `.dollhouse-frame`, `.dollhouse-img`, `.room-pin`, `.spec-card`, `#plan-glow-layer`, reduced-motion rules; HTML markup inside `#scene-plan` adding `#plan-glow-layer`, `#btn-spec-collapse`, and `#btn-spec-expand`).

**Interfaces:**
- Produces DOM IDs & classes consumed by Task 3:
  - `#plan-glow-layer` (inside `.dollhouse-frame`, sibling of `.dollhouse-img` and `#pin-layer`).
  - `#btn-spec-collapse` (desktop collapse button inside `.spec-head`).
  - `#btn-spec-expand` (floating frosted reopen chip shown when `#scene-plan.card-collapsed`).
  - `#scene-plan.card-collapsed` class state.
  - `.room-pin` default dot appearance + `.room-pin:hover`, `.room-pin:focus-visible`, `.room-pin.hovered` expanded pill state.

- [ ] **Step 1: Refine `.top-nav` to whisper-thin editorial styling**
  Keep brand monogram, nav pills (`Exterior`, `First`, `Ground`, `Duplex`), `Auto Tour`, `Share`, and `Live 3D Editor` link functional and accessible; reduce vertical height and heavy pill borders so the cutaway dominates the viewport just like the reference screenshots.

- [ ] **Step 2: Switch `#scene-plan` to full-bleed viewport stage with `#plan-glow-layer`**
  Remove the permanent `360px` desktop right padding from `.plan-layout` so `.dollhouse-stage` spans edge-to-edge (`inset: 0`). Update `.dollhouse-img` mask to a soft edge feather into `#060f24` rather than clipping tightly, and add `<div class="plan-glow-layer" id="plan-glow-layer" aria-hidden="true"></div>` with soft additive warm amber radial glow spots (`.ambient-glow`) animated gently via CSS keyframes (disabled under `prefers-reduced-motion: reduce`).

- [ ] **Step 3: Style `.spec-card` as a compact floating collapsible frosted-navy panel**
  Make desktop `.spec-card` a floating, content-sized card (`width: 306px`, `top: auto` or centered/right-aligned with compact max-height so top/bottom cutaway imagery stays visible around it, matching the `Residence A` screenshot card). Add `#btn-spec-collapse` (`Hide Panel` / `×` icon) inside `.spec-head` and floating pill `#btn-spec-expand` (`Floor Details →`) inside `#scene-plan` toggled via `#scene-plan.card-collapsed`, while keeping mobile bottom-sheet `.mobile-spec-toggle` / `.spec-card.open` untouched.

- [ ] **Step 4: Convert `.room-pin` to clean minimal dot markers with hover/focus frosted label expansion**
  Default state: crisp subtle glowing pin dot (`>= 28px` invisible hit target, `10–12px` visible warm-gold dot with delicate halo) so zero bulky pills obscure furniture. Hover/focus/synced `.room-row` hover (`:hover`, `:focus-visible`, `.hovered`): smoothly reveal the frosted dark-navy room label & pin number pill without shifting layout. Disable ripple/glow animations under `prefers-reduced-motion: reduce`.

---

### Task 3: Wire New Renders, Pin Coordinates, Parallax Glide, Card Toggle & `README.md`

**Files:**
- Modify: `index.html` (`FLOORS.first`, `FLOORS.ground`, `FLOOR_CROP`, `PLAN_GLOWS`, `renderPlan()`, `setActiveScene()`, `pointermove` parallax handler, `preloadAll()`, keyboard/button bindings, `els` refs).
- Modify: `README.md` (update line 7 removing stale `ff_master_crop.jpg` / `gf_rear_crop.jpg` note and briefly noting the wide cutaway assets + hover markers).

**Interfaces:**
- Consumes: `assets/ff_cutaway_wide.jpg`, `assets/gf_cutaway_wide.jpg` and verified coordinates from Task 1; DOM IDs/classes from Task 2.
- Produces: Complete working `#scene-plan` cutaway experience.

- [ ] **Step 1: Update `FLOORS.first`, `FLOORS.ground`, `FLOOR_CROP`, `PLAN_GLOWS`, and `preloadAll()`**
  Point `FLOORS.first.planImg` to `./assets/ff_cutaway_wide.jpg` and `FLOORS.ground.planImg` to `./assets/gf_cutaway_wide.jpg` (`FLOORS.duplex.planImg` remains `./assets/duplex_plan.jpg`). Fill in exact visually verified `x`/`y`/`align` coordinates from Task 1, tune `fitDollhouse()` so desktop `16:9` wide cutaways fill the viewport richly (`cover`-style framing or fitted full-width with safe margins — ensure all pins remain aligned cleanly inside `.dollhouse-frame`), and populate `PLAN_GLOWS` per floor rendered inside `#plan-glow-layer` in `renderPlan()`. Update `preloadAll()` to preload the new wide cutaways.

- [ ] **Step 2: Wire `#btn-spec-collapse`, `#btn-spec-expand`, and pointer 3D parallax**
  Toggle `scenes.plan.classList.toggle('card-collapsed')` on `#btn-spec-collapse` / `#btn-spec-expand` (keeping `Esc` handling consistent: mobile drawer closes first, then plan exits to facade). Add smooth GPU-accelerated mouse 3D tilt parallax (`perspective` + subtle `rotateX`/`rotateY` capped to ±1.8° and `translate3d` capped to ±10px) on `.dollhouse-frame` when `state.scene === 'plan'`, skipped when `prefersReduced` is true or `.entering-room` is active, and reset `els.dollhouseFrame.style.transform = ''` inside `setActiveScene()` and right before adding `.entering-room` in `openRoom()`.

- [ ] **Step 3: Update `README.md`**
  Remove the outdated note referencing `ff_master_crop.jpg` / `gf_rear_crop.jpg` and document the new wide editorial cutaways (`ff_cutaway_wide.jpg`, `gf_cutaway_wide.jpg`), hover-only pins, collapsible Residence card, and pointer parallax.

---

### Task 4: Verification (Static Checks + Live Browser Preview) & Commit

**Files:**
- Read/verify: `index.html`, `README.md`, `assets/*`, `git status`, `git diff`.

- [ ] **Step 1: Run static JS syntax and asset-path checks**
  Extract the inline `<script>` from `index.html` into a scratch file and run `node --check`. Run a quick check verifying every `./assets/...` string in `index.html` resolves to an existing file on disk and that original `ff_plan.jpg`, `gf_plan.jpg`, `duplex_plan.jpg`, and `studio.html` have zero unintended changes.
  Expected: Zero syntax errors, zero missing assets, `studio.html` and backup JPGs untouched.

- [ ] **Step 2: Start local preview server and inspect via `browser` subagent**
  Start `python3 -m http.server 8765` with `IsDaemon: true` in repo root. Delegate visual verification to the `browser` subagent checking:
  1. Desktop `1440×900`: First Floor wide cutaway (card expanded AND card collapsed), hovering a room dot reveals frosted label, hovering card row highlights dot, switching to Ground Floor and Full G+1 Duplex, clicking into a room render and back.
  2. Mobile `390×844`: No horizontal overflow, clean dot visibility, bottom-sheet drawer opens/closes cleanly.
  3. Zero console errors or failed image requests.
  Fix any misaligned pins or visual overlaps immediately and re-verify.

- [ ] **Step 3: Commit cleanly**
  Stage spec, plan, new wide cutaway assets, `index.html`, and `README.md`, and commit on the current branch with a clear message.
