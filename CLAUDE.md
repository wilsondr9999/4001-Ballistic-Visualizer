# CLAUDE.md — Ballistic Visualizer

Context for Claude Code, distilled from the full design conversation that built this app (claude.ai chat, Nov 5 – Nov 16, 2026).
Read this first. It is the source of truth for what the app is, why it is the way it is, and the rules the owner set.

- **Owner / author:** Dan Wilson. **License:** GNU AGPL v3. **Copyright:** (C) 2026 Dan Wilson.
- **Current version:** 1.8.0 (2026-11-16). Versions are MAJOR.MINOR.PATCH (see "Working rules").
- **Project root (Windows):** `C:\EE\Gun\Projects\4001 Ballistic Visualizer` (this folder, which holds this `CLAUDE.md`).
  - `App\` — the files used to build the application (the app page, docs, tooltip source, favicon, license text, game-weight data).
  - `Notes-Misc\` — owner's reference material and artwork sources (not part of the app).
  - The app started life as "Caliber-Bullet Finder" and then "Cartridge and Projectile Finder"; it previously lived in `N:\Backup-Protected\EE\Gun\Reloading\[Claude] Caliber-Bullet Finder`.

## 1. What the app is

A single, self-contained, client-side HTML page (`BallisticVisualizer.html`) that draws, in 3D, the region of **feasible combinations of projectile weight, caliber and muzzle velocity for hunting a chosen game animal**, as a translucent solid whose opacity the user can set.

- x axis = projectile weight, 15–450 gr
- y axis = caliber, 0.170–0.500 in
- z axis = muzzle velocity, 0–3500 fps (z is up on screen)

The solid is bounded by the 6 plot-box faces plus 6 physics surfaces: minimum sectional density, maximum recoil, minimum stability factor (1.5), minimum energy, maximum projectile RPM, minimum velocity for expansion.

**Philosophy (important, shown to users in a pop-up and in the docs):** it is a *visualizer*, not a *calculator*. It recommends no projectile, weight, caliber or velocity. The surfaces come from equations fitted to published data and are *guidelines*, not hard limits; a load inside the solid is not necessarily good and one outside is not necessarily bad; it is not a litmus test and the guidelines do not define ethical hunting. Keep that tone in any new wording.

Everything runs in the browser. The user enters only single-valued parameters into fixed, predefined equations. There is no equation parser and no server.

## 2. Files in the project folder

Paths are relative to the project root. All app files live in `App\`; edit and run them there.

| File | Role |
|---|---|
| `App\BallisticVisualizer.html` | **The app.** CSS, importmap, license dialog, notice dialog, documentation overlay, and one `<script type="module">`. |
| `App\Documentation.html` | **Generated copy** of the documentation text (the inside of `#docPanel`, from `<h2 id="docHeading">` through the last `</ul>`). The owner edits it by hand and asks Claude to merge it back into the app. After any change to the docs inside the app, regenerate this file so the two stay in sync. |
| `App\SurfaceTips.html` | The owner-edited wording of the 12 surface tooltips (see section 8). The app's `SURF_TIPS` array is generated from it. |
| `App\favicon.ico`, `App\favicon.png` | Favicon (ico has 16–256 px frames; the page has `<link rel="icon" href="favicon.ico">`). Owner supplies/edits the PNG, ico is regenerated from it with Pillow. |
| `App\Game Weights.xlsx` | Source of the game-animal table (name, Small, Average, Large weights in lb). The "Average" column was formulas; read with `data_only=True`. |
| `Notes-Misc\Ballistic Visualizer Equations.xlsx` | Owner's curve-fitting workbook (sectional density and energy fits). Reference only. |
| `App\GNU AGPL v3.txt` | Full license text; embedded in the license dialog (reflowed, see section 7). |
| `Notes-Misc\BV Favicon Original.png`, `Notes-Misc\BV Favicon.xcf` | Owner's favicon artwork sources. |
| `App\Screenshot.png` | Owner's screenshot of the app. |

**Never delete the `.xlsx` files** in `App\` or `Notes-Misc\` (standing instruction from the owner).

## 3. Working rules the owner set (follow these)

1. **Change the version number on every modification.** Update *both* the `#appVersion` line in the documentation overlay (`<p id="appVersion"><strong>Version X.Y.Z</strong> &middot; YYYY-MM-DD</p>`) and add a line to the version-history comment at the very top of the HTML (keep chronological order, newest last). Scheme: MAJOR for breaking/redesign, MINOR for new features or results-changing edits, PATCH for wording/fixes.
2. **Keep the documentation in step with the app** (parameter tables, defaults, equations, new controls). Then regenerate `Documentation.html`.
3. **Equations for sectional density and minimum energy are not to be altered for game weights above 1250 lb**, but the docs must keep the caveat that weights above 1250 lb lack good references (section 4 of the docs).
4. Wording rule: the sectional-density, stability-factor, minimum-energy and minimum-expansion-velocity items are called **"guidelines"**. The **recoil** and **projectile RPM** items keep the word **"limit"**.
5. License/copyright: AGPL v3, "Copyright (C) 2026 Dan Wilson" (the phrase "All rights reserved" was deliberately removed because it conflicts with open-source licensing).
6. Do not add attribution to Anthropic/Claude inside the app or docs.
7. When a change might alter results (equations, defaults), say so plainly in the summary, with before/after numbers where useful.
8. The owner prefers short, direct summaries of what changed, and flags any caveat honestly (including "I could not run the 3D page here").

## 4. Tech stack and how to run

- **Three.js r160** from `https://cdn.jsdelivr.net/npm/three@0.160.0/` via an `importmap`, plus `OrbitControls`, `CSS2DRenderer` (axis labels), `lil-gui` (controls box), and the marching-cubes edge/triangle tables (from `three/addons`, `MarchingCubes.js` exports `edgeTable`/`triTable`).
- Open `App\BallisticVisualizer.html` directly in a browser (`file://` works) — or serve the `App\` folder with any static server. Needs internet for the CDN.
- The controls box header bar is hidden by CSS (`.lil-gui.root > .title { display:none }`); a large page title sits at upper left.
- `camera.up = (0,0,1)` (z up); `THREE.Object3D.DEFAULT_UP.set(0,0,1)`. Scene units: each axis is mapped to 0…`SIZE` (=10).
- Marker/plane/legend/info use plain DOM overlays; axis labels use CSS2DRenderer.

## 5. Physics (the equations — `makePhysics()` in the module script)

Symbols: x = projectile weight (gr), y = caliber (in), z = muzzle velocity (fps). Inputs: w game weight (lb), t twist (in/turn), p powder (gr), b muzzle-brake efficiency (0–1; UI shows percent), f firearm weight (oz), rl recoil limit (ft-lbs), temp (F), alt (ft). G = 32.17405 (ft/s^2).

- **Minimum sectional density** `S = 0.0684 * w^0.2095`; surface is `S <= x / (y^2 * 7000)`. (Fit to Chuck Hawks data; Wainsworld data was removed from the docs because it had virtually no bearing on the fit.)
- **Minimum energy** `E = -0.0006*w^2 + 2.8846*w + 397.23` (w in lb; owner's Excel curve fit of Burris Optics data, replaced the earlier `-0.0013 w^2 + 3.6482 w + 287.28` on 2026-11-06); surface is `E <= x * z^2 / (2 * G * 7000)`. Peak of the parabola is at about 2404 lb, above the 2200 lb maximum, so E rises throughout the range. Inverse for the spreadsheet (rising branch): `w = (2.8846 - SQRT(2.8846^2 - 0.0024*(E - 397.23))) / 0.0012`, valid for E up to about 3864 ft-lbs.
- **Minimum stability factor** `Sf >= 1.5` with `Sf = (p1/p2) * p3 * p4`:
  - `V = (x/7000) / projD` (bullet volume from the density term of the projectile type)
  - `L = (3V/2) / (pi * (y/2)^2)` (length), `lr = L/y`
  - `p1 = 30 * x`
  - `p2 = (t/y)^2 * y^3 * lr * (1 + lr^2)`  (corrected by owner; this exact form)
  - `p3 = (z/2800)^(1/3)`
  - `p4 = ((temp+460)/(59+460)) * (29.92 / (29.92 * (1 - 0.0000225577*alt*0.3048)^5.25588))`  (temperature/altitude correction; the owner confirmed the 29.92/(29.92*...) unit-fixed form)
- **Maximum recoil** `R2 <= rl`:
  - `m1 = x/7000`, `m2 = p/14000`, `m3 = 1.7 * (p*z/7000) * (1-b)^(1/sqrt(e))` (e = 2.718282; owner-corrected) — in the code `pz = p/14000 + 1.7*(p/7000)*brake`, `brake = (1-b)^(1/sqrt(e))`
  - `R1 = z * (x/7000 + pz) / fl` (fl = f/16 lb, firearm weight; rearward velocity), `R2 = R1^2 * fl / (2*G)` (recoil energy, ft-lbs). Equations follow https://robrobinette.com/Gun_Recoil_Calculator.html (credited in docs).
- **Maximum projectile RPM limit** `z <= projRPM * t / 720` (spin = 720*z/t rpm).
- **Minimum velocity for expansion** `z >= projExp`.

Energy and expansion-velocity guidelines apply **at impact** on the animal, but the app does not model drag/ballistic coefficient (it plots muzzle velocity). The docs say so (section 4); effective range is the hunter's responsibility.

### Projectile type look-up table (`BULLET_TYPES`)

| Name | URL key `pt` | projD (density term) | projRPM | projExp (min. expansion velocity, fps) |
|---|---|---|---|---|
| `[R] Jacketed Cu-Pb` (default) | `j` | 0.409 | 300,000 | 1800 |
| `[R] Bonded Cu-Pb` | `b` | 0.409 | 325,000 | 1800 |
| `[R] Cu Mono` | `c` | 0.323 | 400,000 | 2200 |
| `[P] Jacketed Cu-Pb` | `p` | 0.409 | 250,000 | 1000 |

`[R]` = intended for rifle use, `[P]` = intended for pistol use (explained in the docs). The key `p` for the pistol type was my own choice; the owner has not objected. History: originally a lead-free checkbox `lf` (0/1) with `V = (x/7000)/(0.409 - 0.086*lf)`, `z <= (300000 + lf*200000)*t/720`, `z >= 1800 + lf*400`; replaced by this table.

## 6. Inputs, defaults and ranges

| Input | Default | Range |
|---|---|---|
| Game animal / Game size (menus) | Whitetail Deer / Average (= 230 lb) | from `Game Weights.xlsx`; sizes Small / Average / Large; "User Weight" shown in both menus when the weight was typed/slid |
| Game weight w | 230 lb | 3–2200 |
| Twist t | 8 in/turn | 3–16 |
| Powder p | 43 gr | 3–125 |
| Muzzle brake b | 75 % | 0–100 |
| Recoil limit rl | 22 ft-lbs | 5–60 |
| Firearm weight f | 136 oz | 10–320 |
| Projectile type | `[R] Jacketed Cu-Pb` | table above |
| Ambient temp | 80 F | -40–120 |
| Altitude | 200 ft | 0–14000 |
| Marker point (weight, caliber, velocity) | 130 gr, 0.264 in, 2860 fps | axis ranges |
| Plane | hidden; normal axis default Caliber | menu labels: "Projectile Weight", "Caliber", "Velocity" |

Control order in the controls box (lil-gui): **Inputs** (open) → **Marker point / plane** (open) → **Display** (collapsed) → **View** (collapsed). Display holds: Solid opacity (0.35), Color by surface, Solid color, Show edges, Grid resolution (64), Show mesh, Show grid, Show axes/labels, **Show surface tooltips** (on). View holds zoom/pan/reset buttons.

The marker plane has no value slider: it sits at the marker point's coordinate on the chosen normal axis, and the part of the plane inside the solid is highlighted (same clipping machinery, surface slot 12).

Recoil limit slider sits after the muzzle-brake slider and before the firearm-weight slider.

### Game table
`GAME_TABLE = [[name, small, avg, large], ...]` between the `/*GAME-BEGIN*/ ... /*GAME-END*/` markers (38 animals; "Defense" was removed 2026-11-06; names such as "Red Fox / Gray Fox" and "Quebec/Labrador Caribou" exist; `GW_MIN = 3` (Rabbit Small), `GW_MAX = 2200` (Bison Large)). Matching of `ga` is forgiving (case, spaces and punctuation ignored). To change it: re-read the xlsx (`openpyxl`, `data_only=True`), regenerate both `GAME_TABLE` and the animal table in the docs, update the animal count text in the docs ("38 animals"), re-check `GW_MIN/GW_MAX` and the list of animals over 1250 lb mentioned in the docs caveat. The marker-delimited region is deliberately pure logic so it can be extracted and unit-tested in Node with mocks.

## 7. Dialogs on page load (order matters)

1. **License dialog** (`#licOverlay`): "Copyright (C) 2026 Dan Wilson" at top, then: "Ballistic Visualizer is an open-source tool licensed under the GNU Affero General Public License (GNU AGPL) v3, an open-source copyleft license. Any modification or redistribution must be distributed under the same license. The license agreement follows. Scroll to the bottom to agree to the license agreement." then the full AGPL v3 (in `<script type="text/plain" id="licenseText">`, hard returns removed, one blank line between paragraphs). **I Agree** is enabled only after scrolling to the bottom; if the license text is missing it stays disabled (fail-safe). Acceptance is stored in a cookie `cpf_license_accepted` = `agpl3-1|<timestamp>` (max-age 1 year, SameSite=Lax) **plus** a localStorage backup (file:// pages often ignore cookies). So the license reappears yearly.
2. **Notice dialog** (`#noteOverlay`, "Please Read Before Using the Tool", button **I Understand**), same look and feel as the license dialog. Shown on **every** page load, after the license (alone when the license was already accepted). Content = the visualizer-not-calculator message in section 1.
3. Then the interactive display.

Documentation overlay (`#docOverlay`) opens from a **Help / Documentation** link at lower right; a **Copy Link with These Settings** link sits just above it (section 9). The docs have sections: 1 What it is / limitations; 2 How to use (incl. legend, display settings, marker/plane, URL parameters, surface bubbles, projectile table); 3 How the sectional density, energy and recoil guidelines are computed (with references: Chuck Hawks, Burris Optics, the Rob Robinette recoil calculator link); 4 Limitations and caveats (bullet construction, legality, rough stability factor, rough expansion velocities, effective range at impact, weights above 1250 lb, Nathan Foster reading link).

## 8. Rendering approach ("Option B" solid) and surface bubbles

- The first version used one scalar field + marching cubes (jagged edges, rejected by the owner). Current method: **12 boundary surfaces**, indices 0–5 = box faces, 6–11 = equation surfaces (SD, recoil, stability, energy, RPM, expansion), slot 12 = marker-plane section. Each surface is meshed separately (box faces as grids; equation surfaces via marching cubes on their own constraint), then **clipped by the other 11 constraints**: triangles clearly inside are kept, clearly outside dropped, boundary triangles go through Sutherland–Hodgman clipping with bisection + Newton projection onto the exact intersection curve (`gridSurface`, `mcSurface`, `clipPoly`, `crossing`, `project`, `slowTri`, `emitTri`).
- Every constraint is dimensionless and bounded, ≤ 0 on the solid side (e.g. `(S - sd)/(S + sd)`), built in `makeCons()`/`buildFields()`.
- Transparency: back faces first, then front faces, `depthWrite: false`; per-surface colors with a legend; white edge lines mark clip curves. The legend lists only surfaces that actually have triangles. Legend labels (from `legendLabel`) carry the live values, e.g. "Minimum Energy guideline (1081 ft-lbs)", "Maximum Recoil limit (22 ft-lbs)".
- Surface colors (`SURF`): 6 SD 0x4da3ff, 7 recoil 0xff7b54, 8 stability 0x7ddc6f, 9 energy 0xc792ea, 10 RPM 0xffc247, 11 expansion 0x4fd6c8; box faces are muted greys/tans/teals; slot 12 (plane section) 0xffe45c.
- `OUT.tsi` records the surface index of each triangle (pushed wherever `OUT.counts[si]++` happens) so a ray hit's `faceIndex` maps to a surface (`triSurf`).
- **Surface bubbles** (v1.5.0): mouse hover (rAF-throttled raycast against `frontMesh`) or a touch tap shows `#tip`: color swatch + legend label, then `note` (box faces) or `issue` + `fix` (the six computed surfaces). Hidden on drag/wheel/leave; the tap bubble stays until the next tap/drag; `pointerleave` is ignored for touch (that was a real bug caught in testing). Toggle: Display → "Show surface tooltips" (`VIEW.tips`). The text lives in `const SURF_TIPS = [...]` (12 entries) generated from `SurfaceTips.html`; tokens `{S} {E} {rl} {zmax} {zmin} {w} {t} {type}` are substituted live.
- **Owner workflow for text edits:** the owner edits `SurfaceTips.html` / `Documentation.html` by hand, then asks for the merge. When merging docs, replace the app's docs block (`<h2 id="docHeading">` … last `</ul>` of `#docPanel`) but **keep the `#appVersion` line and bump it**; check the HTML is balanced and that numbers/equations were not accidentally changed (diff the numeric tokens).

## 9. URL parameters (all optional; unset ones keep defaults; numbers are clamped; unreadable values ignored)

| Param | Sets |
|---|---|
| `ga` | game animal (name, forgiving match) |
| `gs` | `small`/`average`/`large` (or `s`/`a`/`l`) |
| `w` | game weight 3–2200 lb (overrides `ga`/`gs`; menus show User Weight) |
| `t`, `p`, `b`, `rl`, `f`, `temp`, `alt` | twist, powder, brake % (0–100), recoil limit, firearm weight, temperature, altitude |
| `pt` | `j` / `b` / `c` / `p` (projectile type) |
| `pw`, `cal`, `vel` | marker weight, caliber, velocity |
| `marker` | 1/0 show marker point |
| `plane` | `weight` / `caliber` / `velocity` (shows plane) or `none` |
| `op` | solid opacity 0–1 |
| `cs` | color by surface 1/0 |
| `sc` | solid color, 6 hex digits |
| `edges`, `mesh`, `grid`, `axes`, `tips` | 1/0 display toggles |
| `res` | grid resolution 32–128 (rounded to a multiple of 8) |
| `cam` | camera `px,py,pz,tx,ty,tz` in scene units |
| `gui` | `0` hides the controls box |

**Copy Link with These Settings** (`settingsUrl()` + `copyText()`): builds a URL with every setting above (ga+gs, or w if User Weight; plane = `none` when hidden; `gui=0` only if the page was loaded with it), copies via `navigator.clipboard` with a textarea/`execCommand` fallback and a `prompt()` last resort; link text changes to "Link copied to clipboard" for 2 s. The link targets the same page file (`location.href` without query/hash), so it only works for people who can reach that file. A Node round-trip test (settings → URL → parse → URL) was stable for defaults and a fully customized state.

## 10. Code map (`BallisticVisualizer.html`, module script)

`GAME-BEGIN…GAME-END` game table/logic · `P`, `BULLET_TYPES`, `VIEW`, `MARK` defaults · URL parsing (`URLP`, `urlNum/urlBool/urlSet`, display + `cam` blocks) · `SURF` (12 surfaces + slot-12 color) · scene/camera/controls · `buildAxes()` · `makePhysics()` · `makeCons()` · `buildFields()` · clipping helpers · `faceSurface/gridSurface/mcSurface` · `legendLabel()` · `rebuildSolid()` · `applyAppearance()` · marker point/line/plane (`addPoint/addLine/addPlane/addPlaneSection`, `rebuildOverlay()`) · view helpers (`zoomBy/panBy/resetView`) · GUI construction (folders as ordered in section 6, `dirtySolid/dirtyOverlay` flags) · `SURF_TIPS` + bubble code · `settingsUrl()/copyText()` + link handler · `animate()`.
Other scripts: the license-dialog script and the notice-dialog script (plain `<script>`s before the module), the documentation open/close script.

## 11. Testing notes

- The 3D view needs the CDN; the original chat sandbox had **no network access**, so the real 3D page was never run there. The owner tested in his browser and confirmed the surfaces and tooltips work. In Claude Code (with network) just open the page and exercise it.
- What was tested without WebGL: game-selection logic by extracting the `GAME-BEGIN…END` region into Node with mocks (23 checks); dialog/overlay flow (license → notice → reload shows only notice) with Playwright over `file://`; the bubble logic with a stubbed Three.js layer (hover, miss, edge clamp, drag-hide, touch tap, tap-miss); the settings-URL round trip in Node; `node --check` on every extracted `<script>` (skip `importmap` and `text/plain`).
- Real-browser smoke test checklist for any change: page loads with no console errors; both dialogs appear in order; solid and legend render; moving each input changes the solid; marker/plane work; tooltips on hover; Copy Link produces a URL that reproduces the view; docs overlay opens and shows the right version.

## 12. History (condensed)

- 1.0.0 (2026-11-05) first numbered release: 12-surface solid (Option B), marker point and plane, projectile-type table, URL parameters, in-page documentation, AGPL v3 dialog.
- 1.1.0 renamed "Ballistic Visualizer" (file `BallisticVisualizer.html`). 1.1.1 license text reflowed.
- 1.2.0 game animal/size menus from `Game Weights.xlsx`, `ga`/`gs`, weight range 3–2200 lb, >1250 lb caveat.
- 1.3.0 minimum-energy equation replaced; "Defense" removed (38 animals).
- 1.4.0 "Please Read Before Using the Tool" notice. 1.4.1 license intro wording, favicon. 1.4.2 docs edited by owner (limit→guideline wording), legend/notice follow. 1.4.3 recoil wording; "Minimum Velocity for Expansion guideline" label.
- 1.5.0 surface bubbles (hover/tap) from `SurfaceTips.html`. 1.6.0 controls-panel reorder/collapse, tooltips toggle.
- 1.7.0 projectile types renamed with `[R]`/`[P]` prefixes and `[P] Jacketed Cu-Pb` added. 1.8.0 "Copy Link with These Settings" + display/camera URL parameters.

## 13. Open points / things to remember

- A first-time-visitor flow and the license cookie behaviour on `file://` rely on the localStorage backup; if a future change touches the license dialog, re-test both a fresh profile and a returning one.
- Energy and expansion guidelines are evaluated with muzzle velocity (no drag model). Adding a ballistic-coefficient/range model would be a larger feature the owner has not requested.
- Stability factor is a rough estimate (Miller-style); the docs say so.
- Possible future ideas (none requested): shareable link for hosted copies only matters once the page is hosted somewhere; touch-friendly bubble placement tuning if a bubble covers the point of interest.
- In the claude.ai session, writes to the Windows folder through the desktop bridge sometimes landed **stale** content on the first try (older file size/bytes); the fix was to verify by reading back and re-committing. That is a bridge quirk, not an app issue — in Claude Code, write the files directly.
