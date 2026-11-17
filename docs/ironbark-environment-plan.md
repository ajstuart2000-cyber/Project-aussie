# Ironbark 2.0 — environmental graphics plan

Status: plan only. No prototype, no performance run, no screenshots.
Branch: `feature/ironbark-environment`, cut from committed `main` at `dcb3c7499620e59431b99e0665a458462b2a81ef` (2026-11-10, "[AI · Claude] Android Back button should pause the drive…").
Inspection date: 2026-11-17. A fresh `git fetch origin --prune` immediately before this branch was created did not add any Ironbark map, Career 7, or raised-road branch.

This document is the contract for the graphics upgrade. It does not change roads, physics, career, or saves.

## 0. What this upgrade is, and what it is not

Ironbark 2.0 dresses an existing world. It does not move roads, venues, missions, shops, or spawn points, and it does not rebuild the raised decks another agent is fixing.

Out of scope, permanently, for this work:

- Vehicle physics (`tyre2`, `surface` / `mapSurface` slope, `mapCollide` rules, ramps, gearing, steering tunes).
- Career progression and every `localStorage` key (`barra.career`, `barra.cev`, `barra.series`, `barra.garage`, `barra.settings`, and the rest listed in §3.6).
- Downloaded models or textures. Geometry is built in code. Textures are canvas-generated, matching `canvasTex` / `roadWear` already in `www/index.html`.
- Merging or deploying. The first code change after Claude's file lands stays behind a flag.

A more recent shared integration branch does exist and was **not** used as the base: `origin/test/merge-b15` at `70939453af2ec77d5575bffe8b8e4c3bf1cad5a5` (2026-11-12, "Test build: merge Project Aussie Build 15…"). It is ahead of `main` on cars, Barra audio, and the Gold Ring / Night Rounds career board. It still has no Ironbark map and no raised-road rewrite. Branching from `main` is deliberate so this plan does not sit on an unmerged test build.

## 1. Where Ironbark is built today

**It is not built anywhere in a pushed branch.**

Searched: every ref from `git show-ref`, `git log --all`, `git grep ironbark` across history, open and closed GitHub PRs, and GitHub issues. The only hit is a career **event name**, not a place:

- `origin/test/merge-b15`, `www/index.html` ~5690: `{id:'ironbark_time_trial', … name:'Ironbark Time Trial', venue:'Red Dirt Dragway', kind:'drag'}`.
- The Gold Ring Final requires that event id. Venue is the existing Red Dirt strip.

There is no `buildIronbark`, no `m_ironbark`, no Ironbark road polyline, and no Ironbark entry in `BUILD_MAP` or `MAP_NAMES`.

`BUILD_MAP` on `main` (`www/index.html` ~4932) is:

| Key | Builder | Kind | World origin |
| --- | --- | --- | --- |
| `m_perth` | `buildPerth` | roam | `{x:9000,z:0}` |
| `m_harbour` | `buildHarbour` | roam | `{x:-18000,z:0}` |
| `m_airfield` | `buildAirfield` | roam | `{x:0,z:18000}` |
| `m_wheatbelt` | `buildWheatbelt` | roam | `{x:18000,z:-18000}` |
| `m_hesi` | `buildHesi` | hesi | `{x:0,z:-18000}` |
| `m_zigzag`, `m_dale`, `m_kalamunda` | `buildTouge` | touge | per `TOUGE` |
| `m_wanneroo`, `m_collie` | `buildCircuit` | circuit | `{9000,9000}` and `{0,-9000}` |

Red Gum (the default circuit, drag strips, burnout pads) is not in `BUILD_MAP`. It is built at world origin when the module loads (`ribbon`, `wall`, `buildRamp`, `buildPad`, `buildSnakePit`, `buildStrip`).

Raised geometry that **does** exist on `main`, and that this work must not edit:

| System | Lines (main `www/index.html`) | What is raised |
| --- | --- | --- |
| `buildRamp` / `RAMPS` / `rampSurface` / `rampCollide` | ~1557–1593 | Burnout-pad approach decks. Height is `hAt(s)`, not a map road. |
| `buildPad` | ~1613–1667 | Pad decks with lineup height `H` and cosine fall `D`. |
| `buildSnakePit` | ~1671–1709 | Kwinana chute, comment: "retaining faces under the raised chute". |
| `mkRoad` | ~3565–3574 | Reads optional `pts[2]` into `R.Y`. Touge passes terrain height. Perth, harbour, wheatbelt, circuits, and hesi pass 2D points, so `Y` is 0. |
| Perth "bridges" | ~3850 | `roadWall` on Kwinana/Mitchell Fwy, the Causeway, and Graham Farmer Fwy where `isWater` is true. The carriageway ribbon stays at `R.Y` (flat). These are rails, not a raised deck. |
| Touge cutting | `buildTouge` ~4167–4183 | Terrain heightfield blended to `R.Y`. The road centreline is the layout. |

Claude's Ironbark raised-road fix is not in any of those functions on any pushed branch. Uncommitted work on another machine is not visible here. Treat every `R.Y` / `R.S` / ramp `hAt` as owned by that fix once it lands.

## 2. Current scenery architecture

The game is one file: `www/index.html` (~5400 lines on `main`). A classic script installs error handlers (~656). An import map (~672) points `three` at `www/vendor/three/build/three.module.js`. One `type="module"` script (~675 to end of body) owns the world.

There is no `www/js/` tree. New environment code should be the first one, loaded by that module, so it can be deleted without touching builders.

### 2.1 Lifetime

1. Renderer, `world`, sky, fog, sun, and Red Gum are created at import time.
2. `setMap(v)` (~3754) hides every `MAPS` group, calls `BUILD_MAP[v]()` the first time, then `mapClearRoads`, then shows the group and runs `mapTodHook`.
3. Built maps stay in `MAPS` for the session. `mapTex()` is a singleton (`mtex.done`).
4. Maps are parked thousands of metres apart. Camera far plane is 4000 (`PerspectiveCamera` ~974). The sky sphere is radius 3000 and is copied onto the camera each frame (~5370), so a far map is inside the sky and outside the far plane of the map you are driving. That is the current "streaming": one map resident, the others not drawn.
5. Each frame the sun shadow target follows the car (~5370). The shadow ortho is about 44–60 m across (`GFX.sc` 20–30, default ±22, far 160).

### 2.2 Road model (do not fork this)

`mkRoad(def, O)` samples a centripetal Catmull-Rom every ~2 m:

- `R.P[]` XZ positions (Y stored separately)
- `R.Y[]` elevation, `R.S[]` slope along the road
- `R.T[]` tangent, `R.L[]` left vector, `R.half` width, `R.cnt`, `R.seg`, `R.len`
- `R.wall`, `R.foot`, `R.sub`, `R.noLights`, `R.noCul`, `R.link`, `R.name`, `R.mat`

`roadRibbon` and `roadWall` emit one `BufferGeometry` mesh per call. `ribbonsAll` (~4576) draws every road plus a 3 m footpath ribbon when `R.foot`. `paveJunctions` (~3638) snaps crossings into one merged mesh, optional zebra `InstancedMesh`, and cul-de-sac discs. `mapSurface` (~3721) sets `car.y` and `car.slope` from the nearest sample. `mapCollide` (~3725) pushes the car off `R.wall`, road caps, `M.blocks`, water polygons, and `M.bounds`.

`mapClearRoads` (~3669) is the safety net: after dressing, anything whose footprint stands on a carriageway, skid pad, or turning circle is hidden or zero-scaled, including partner instances (tree crown with trunk, lamp head with pole). Flat decals under 0.22 m tall are spared. `userData.noClear` opts out. Collision boxes on the carriageway are dropped unless `y0 > 2.5`, `noClear`, or the footprint is huge.

**Rule for 2.0:** add props after `mapClearRoads`, or mark them `noClear` only when they are supposed to overhang the road (a gantry). Do not put bins, trees, or fences in a lane and expect the clear pass to be kind. Do not add `M.blocks` on a carriageway.

### 2.3 How a suburb is dressed today

Perth (`buildPerth`, ~3776–4154) is the reference for "Australian suburb", and it is still a kit of boxes:

- Ground: one 9800 m grass plane, plus colour-tinted patches (Kings Park, Langley Park, paving).
- Streets: hand polylines. `sub()` (~3830) builds South Perth / Como, Victoria Park, Mount Lawley, Subiaco, and Burswood grids. Those roads are flat, `R.sub = true`, `R.noLights = true`, some tagged `shops` or `apt`. Names are a rotating list of plant streets (`Angelo St` through `Swamp Oak Way`).
- Houses: axis-aligned footprints in `M.blocks`, then **one** `InstancedMesh` of `BoxGeometry` walls (`mtex.brick`, height 3.2) and **one** of a 4-sided cone roof (`mtex.roof`, red / grey / blue). No verandah, no driveway, no fence, no weatherboard, no Colorbond profile. Cap around 1800 on the arterials plus up to 3000 on `subR`.
- Shops: `boxesMesh` with `mtex.towers[4]` (a window facade), not a strip shop or milk bar. Awnings are a separate instanced slab.
- Servo: one hard-coded Canning Hwy canopy, red band, four posts, shop box (~3855). Wheatbelt roadhouse (~4863) is the same idea.
- Industrial: Kewdale / Welshpool grid, `mtex.shed` (corrugated wall texture on a box), docks, instanced containers and tanks, a chain of fence posts that are boxes, yard trucks (~3957–4013).
- Trees: `treesMesh` (~3596) — 6-side trunk cylinder + 3 flat-shaded icosahedron crowns, olive/grey-green, shared by every map. Palms and Norfolk pines are separate helpers. Not a eucalypt (no pale trunk, no hanging canopy, no bark ribbons).
- Grass shoulders: a tinted ground plane. Touge and circuits add a gravel ribbon. No dirt shoulder mesh on suburban streets.
- Power: Perth and the Wheatbelt place a pole cylinder and a crossarm. **No wires.**
- Lamps: `lampsMesh`, a pole plus a head box. Each call allocates its own `InstancedMesh` pair.
- Markings: baked into `mtex.lanes` (edge lines, double yellow, broken white) and `asphaltTex` (edges only). `mtex.plain` is unmarked and is what junctions use. Suburban `sub()` roads use plain `asphaltTex`, so a side street has edge lines from the texture and no centre line, no stop bar, no give-way, no street blade.
- Signs: `gantry` (start/finish and Hesi), skid-pad `bannerTex` boards, circuit brake boards. No street-name blades, no speed signs, no guide posts on suburban streets. Wheatbelt has timber fence posts and highway poles.
- Highway barriers: touge armco texture on a vertical ribbon; Hesi and Perth bridges use `mtex.conc` walls; circuits use a tyre-wall texture. No W-beam with posts, no wire-rope barrier.
- Venues: `buildCircuit` (~4225) adds kerbs, gravel traps, a grandstand box, brake boards, marshal huts, a pit-lane ribbon, a garage wall texture, six trucks, a crowd `InstancedMesh`, lamps, tyre stacks, and sheds. `buildStrip` paints the drag surface in the texture. Workshop **gameplay** is the garage scene (`buildGarage`, ~1412), an interior, not a street building.
- Clearance: `boxClear` / `boxRoadGap` keep footprints off roads, junctions, and pads. `mapClearRoads` is the second pass.

Harbour (`buildHarbour`) and Wheatbelt (`buildWheatbelt`) repeat the same helpers: `mapAdder`, `mapHouses`, `mapRandomBoxes`, `mapParked`, `kerbsideParked`, `lampsAlong`, `treesMesh`.

### 2.4 Atmosphere today

- Sky: one backside shader sphere (`SKY_FS`, ~1468). Horizon/zenith, sun disc, stars at night, FBM clouds, rain darkening. A second small sphere is PMREM-baked into `world.environment` by `bakeSkyEnv` whenever time-of-day changes.
- Fog: linear `THREE.Fog`. `TOD` (~1778) sets colour and near/far: day 320–2300, sunset 220–1700, dusk 150–1300, night 90–1200. `WX` scales those distances (rain pulls fog in to 0.42×).
- Sun: one directional light, PCF soft shadows, plus a hemisphere light. Exposure is ACES (`todExp`).
- Weather: 2600 rain line segments, lightning flash on the hemi, wet roughness on `ROADTEX` materials.
- Graphics presets (`GFX`, ~1821): `auto` / `ultra` / `high` / `perf` change pixel ratio (cap 2), shadow map 1024–4096, shadow extent, and bloom. `perfTick` drops pixel ratio when frame time exceeds ~21 ms. That is the phone budget the new scenery has to live inside.
- Night dressing: `mapNightMats` emissive windows and `mapLampMats` head colours, switched in `mapTodHook` (~3758).

There is no height fog, no dust haze layer, and no per-map atmosphere. Changing `world.fog` or `TOD` changes Red Gum and Perth together. Ironbark haze must be applied only while that map is current, and restored in `setMap` when leaving it.

### 2.5 Draw-call habits to keep, and habits to stop copying

Kept, because they are already cheap:

- One material library (`mtex`) shared by every map.
- `boxesMesh` merges static boxes into one geometry per material.
- `InstancedMesh` for repeated props (houses, trees, containers, zebras, parked cars).
- Maps built once.

Stop copying when the kit gets heavier:

- A new `InstancedMesh` per street of lamps (`lampsMesh` called in a loop). Batch by material, chunk by distance.
- One `InstancedMesh` for every house in the city. Three.js frustum-culls the whole mesh. A heavier house kit needs tiles of about 150–200 m so off-screen tiles drop out, and so only the tile near the car casts shadows.
- One-off `Mesh` per bus shelter, jetty, picnic roof, crane. Fine for a handful of landmarks. Not fine for every letterbox.
- `castShadow = true` on a city-wide tree mesh. The shadow camera only covers the car, but the instances still go through the shadow pass.

## 3. Asset and system inventory

### 3.1 Shared builders (the API 2.0 may call, and must not rewrite)

| Symbol | Role | Safe to call from env code? |
| --- | --- | --- |
| `canvasTex`, `rnd`, `bannerTex` | Procedural textures | Yes. Cache results on a module-level kit. |
| `mapTex` / `mtex` | Grass, bush, lanes, armco, brick, roof, shed, concrete, water, plain asphalt, paving, footpath, tower facades | Read. Add new materials beside it, do not mutate maps that `ROADTEX` tracks unless the wet-road pass should see them. |
| `mkRoad`, `roadRibbon`, `roadWall` | Road geometry | Read `R.*`. Do not call `mkRoad` for existing roads. A shoulder ribbon is allowed only as an extra mesh offset outside `R.half`, using the same `P/L/Y` samples. |
| `boxesMesh` | Merged static boxes | Yes, for props that are not per-instance coloured. Prefer `InstancedMesh` when colour varies. |
| `treesMesh`, `palmsMesh`, `pinesMesh` | Current vegetation | Leave in place when the flag is off. When the flag is on, hide the old instances inside the prototype tile and draw the new kit. Do not delete the functions. |
| `lampsMesh`, `glowMat`, `mapNightMats`, `mapLampMats` | Night emissives | New poles should push their lamp material into `mapLampMats` so `mapTodHook` still drives them. |
| `gantry` | Start gantries | Do not retarget. New signs are separate meshes. |
| `boxClear`, `nearAnyRoad`, `roadNear`, `inPolyRC` | Placement tests | Yes, read-only. |
| `mapClearRoads` | Lane sweeper | Run before dressing. Do not change its thresholds. |
| `paveJunctions` | Junction mesh | Do not rebuild. Paint stop bars as decals just outside the junction box. |
| `newMap`, `setMap`, `BUILD_MAP`, `MAP_NAMES` | Map registry | Claude owns any new key. Env code only reads `MAP` after build. |
| `applyTod`, `TOD`, `WX`, `SKY_FS` | Atmosphere | Wrap, do not replace the tables. See §5.5. |

### 3.2 Materials already in `mtex` (~3530–3564)

`grass`, `bush`, `lanes`, `armco`, `tyres`, `towers[6]` (day + emissive night), `brick`, `roof`, `shed`, `conc`, `water`, `plain`, `paving`, `foot`. Plus module-level `asphaltTex`, `kerbTex`, `wallTex`, `groundTex`.

Missing for the brief, so they are new kit textures (canvas, shared, repeat-wrapped, generated once):

- Weatherboard (painted lap siding, 2–3 colours).
- Brick veneer (already close to `mtex.brick`; a second seed is enough, do not replace the CBD brick).
- Colorbond roof (ribbed metal, low roughness, colours: surfmist, woodland grey, manor red, classic cream).
- Colorbond fence sheet (vertical ribs, ~1.8 m).
- Timber paling (vertical boards, gaps in the alpha or a grooved normal-less albedo).
- Pool fence (dark bars, alpha test, one texture).
- Concrete driveway (narrower joints than `mtex.conc`).
- Dirt shoulder (warm WA sand, reuse the speckle style of `groundTex`).
- Eucalypt bark (smooth pale patches over grey).
- Road paint atlas (white / yellow bars packed in one 256×64 texture, sampled by instanced UVs or by separate thin planes).

### 3.3 Geometry already instanced

House wall box, house roof cone, tree trunk, tree crown, palm trunk, palm fronds, pine trunk, pine tiers, lamp pole, lamp head, parked body, parked glass, pedestrian capsules, awnings, containers, tanks, fence panels, zebras, skid-pad barriers, crowd boxes, traffic cars. All of these stay. The new kit is additional and gated.

### 3.4 Collision and gameplay data on a map object

`M.roads`, `M.blocks`, `M.water`, `M.land`, `M.pads`, `M.junctions`, `M.bounds`, `M.startRoad`, `M.startI`, `M.startFlip`, `M.offMu`, `M.meet`, `M.CT` (city traffic), `M.parked`, `M.skidPads`, `M.tip`.

Env code may append a child `THREE.Group` named `env2`. It may append `M.blocks` only for solid things that already had a footprint (a replacement house on the same box). It must not change `startRoad`, `startI`, `offMu`, `bounds`, pad records, meet zones, or traffic spawn logic.

### 3.5 Renderer and frame budget knobs

| Knob | Value on `main` |
| --- | --- |
| Camera | 60° FOV, near 0.1, far 4000 |
| Pixel ratio | `min(devicePixelRatio, 2)`, then `GFX` and `perfTick` |
| MSAA | 4 samples on the composer target |
| Bloom | on unless `perf` or dynamic quality disables it |
| Shadow map | 1024 / 2048 / 4096, ortho half-extent 20 / 24 / 30 |
| Fog far | 1200–2300 before weather scale |
| Quality backstop | `perfTick` sheds resolution above ~21 ms/frame |

Target device: Samsung Galaxy S26 class (high-end Android WebView). Design for a sustained 60 fps at `GFX.high` (pixel ratio 1.5, 2048 shadows) with bloom on, and for `auto` to not have to fall to 0.6 pixel ratio because of scenery. Software GL (SwiftShader) numbers, when they are taken later, are relative only.

### 3.6 Save keys this work must not read or write

From `main`: `barra.settings`, `barra.names`, `barra.mybuilds`, `barra.mybuild`, `barra.garage`, `barra.buildIdx`, `barra.touch`, `barra.dragBest*`, `barra.dragGhost*`, `barra.rollBest*`, `barra.meetBest`, `barra.best`, `barra.bestSect`, `barra.ghost`, `barra.sprintBest`, `barra.judged`, `barra.mbest.*`, `barra.mdrift.*`, `barra.hesiBest`, `barra.career`, `barra.series`.

From `origin/test/merge-b15` only (not on `main`, but Career 7 will likely extend it): `barra.cev` and any new career-progress key. Do not add `barra.env2` or similar. The flag is a URL query or a source constant, never settings storage.

## 4. Plug-in for Claude's incoming file

Claude is expected to push a new file (or a new section) that **defines Ironbark**: road centre lines, elevations including the raised roads, junctions, venues, shops, spawns, and Career 7 hooks. As of this plan that file is not on `origin`. Its path is not guessed here. The environment module talks to it through one adapter so a rename does not spread through the kit.

### 4.1 Adapter

New file, owned by this work, not by Claude: `www/js/env/ironbark-source.js`.

It exports one function, `loadIronbarkSource()`, which returns `null` until the upstream file exists, and otherwise a normalised snapshot:

```js
{
  id: 'm_ironbark',          // whatever key Claude registered
  map: M,                    // the live map object from MAPS[id]
  roads: [/* existing R objects, not copies of P/Y */],
  raised: [/* {road, i0, i1} index ranges, or roads with R.raised */],
  spawn: { road, i },        // M.startRoad / M.startI, read-only
  venues: [],                // pads / strips / circuits Claude marked
  workshops: []              // exterior anchors if Claude marked them
}
```

Resolution order, so we can cope with whichever shape lands:

1. If the module they push has a named export (`IRONBARK`, `buildIronbark`, `default`), import it dynamically and call it only if `BUILD_MAP` does not already contain the map. Prefer letting their `BUILD_MAP` entry build it. Do not build the roads twice.
2. If they only patch `www/index.html` (`BUILD_MAP.m_ironbark = buildIronbark`), the adapter does not import a map file. It reads `MAPS[id]` after `setMap`.
3. If they attach metadata (`R.raised = true`, `R.kind = 'street'|'highway'|'industrial'|'venue'`, `M.envAnchors`), the adapter copies those flags onto the snapshot. If they do not, the adapter **derives** raised ranges: a run of samples with `|R.S| > 0.02` or `max(R.Y) - min(R.Y) > 0.35` over the road, plus any road whose name matches `bridge|overpass|ramp|flyover|viaduct` once we see real names. Derived ranges are a fallback, not a second opinion that overrides an explicit `R.raised`.

The adapter never writes `R.P`, `R.Y`, `R.T`, `R.L`, `R.S`, `R.cnt`, `pts`, `M.startI`, or `M.blocks` that it did not itself add.

### 4.2 Where the hook sits in `www/index.html`

Keep the edit to `www/index.html` as small as possible, at the **bottom of the module** (after `BUILD_MAP` and `setMap` exist, beside the existing `window` export). Do not insert lines into `buildPerth`, `mkRoad`, `mapSurface`, or `setMap`'s body. Those are the functions a raised-road fix is most likely to patch.

Sketch (flag default **off**):

```js
const ENV2 = false || /(?:\?|&)env2=1(?:&|$)/.test(location.search);
const _setMap = setMap;
setMap = function (v) {
  _setMap(v);
  if (!ENV2 || !MAP || MAP.userDataEnv2) return;
  import('./js/env/ironbark-env.js').then(m => m.dress(MAP, THREE)).catch(e => console.warn('env2', e));
};
```

`dress` sets `MAP.userDataEnv2 = true` so toggling maps does not dress twice. It no-ops unless `MAP.id` is the Ironbark id from the adapter. Other maps stay byte-for-byte as built.

`?env2=1` is the runtime switch. `ENV2 = false` is the source default so a WebView that drops query strings stays on the old look. Do not store the flag in `barra.settings`.

Dynamic `import()` keeps the kit out of the parse of `index.html` when the flag is off, and keeps the hook a handful of lines at the end of the file.

### 4.3 Dress order

1. `setMap` has already run `BUILD_MAP` and `mapClearRoads`.
2. `dress` asks the adapter for the snapshot. If `loadIronbarkSource()` returns null, it logs once and draws nothing.
3. It creates `MAP.G`'s child group `env2`.
4. It picks tiles (§7) and builds instanced kits into that group.
5. It does not call `mapClearRoads` again. Placement uses `boxClear` / `nearAnyRoad` so a prop cannot land in a lane. A second clear would also be unsafe if Claude's raised-road meshes are still settling.

### 4.4 What "building on" the file means

| Claude provides | Env 2.0 does |
| --- | --- |
| Road samples `P/T/L/Y/S`, widths, names | Reads them. Shoulders and markings are offset from `L` and lifted by `Y[i]`. |
| Which spans are raised | Those spans are excluded from the prototype and from any prop that assumes a flat verge. Later phases may dress them using `Y[i]`, still without editing the span. |
| Junctions and pads | Decals stop at `M.junctions[].bx*` and `M.pads`. |
| Spawn `startRoad` / `startI` | Camera bookmarks for screenshots are offsets from that spawn, not new spawns. |
| Venue / workshop anchors | Exterior dressing is parented to those anchors. |
| Career 7 event list, `barra.cev` | Ignored. A venue id used by career is only a coordinate. |

If the incoming file is a data module (polylines) and the builder stays in `index.html`, the same adapter wraps the built `M`. The kit does not parse a second copy of the polylines.

## 5. Proposed systems (the five focus areas)

All of these live under `www/js/env/`. Suggested split:

| File | Owns |
| --- | --- |
| `ironbark-source.js` | Adapter in §4. |
| `ironbark-env.js` | `dress`, flag bookkeeping, tile pick, atmosphere apply/restore. |
| `kit.js` | Shared geometries and materials, created once. |
| `houses.js` | Lot grammar. |
| `roadside.js` | Trees, grass, dirt, poles, wires, bins, letterboxes, guide posts. |
| `roads.js` | Markings, barriers, signs. Extra meshes only. |
| `venues.js` | Circuit / strip / workshop exteriors. |
| `atmosphere.js` | Haze uniforms scoped to the active map. |

No file imports career, physics, or the store.

### 5.1 Suburbs, shops, industrial

A lot is a deterministic function of `(roadIndex, sampleIndex, side, seed)`, so the same street always rebuilds the same houses. Seed from the existing `rnd()` LCG, not `Math.random`.

House kit, all instances of a few geometries:

- Body: box, scaled per lot. Material either weatherboard or brick veneer (two `InstancedMesh` groups, `setColorAt` for paint variation within the texture).
- Roof: a low gable (extruded prism or a scaled cone is too European; use a `BufferGeometry` prism, 12 tris) with a Colorbond rib texture. Hipped roofs are a second geo, used on a minority of lots.
- Verandah: a thin roof slab plus two posts, street side, only when the lot faces the road (`side` and `R.L`).
- Door and window: not geometry. A small atlas on the wall material, UV-shifted per instance if we add an `instanceUv` attribute; otherwise two albedo variants and accept repeated facades inside a tile. Prefer the atlas. One 512² texture covers the wall types.
- Driveway: a concrete plane from the kerb (`R.half + 0.4`) to the verandah, Y from the road sample, not a new collision box.
- Garage door: a rectangle on the driveway end of the body, atlas only.

Footprints stay inside the lot depth already used by `mapHouses` (about 10–16 m, set back `R.half + 12` to `+ 30`). Where Claude's map already placed a house block, the new mesh uses that block's `x0,z0,x1,z1` and does not grow it. Where the map has no houses yet, new blocks match that size and go through `boxClear`. The prototype (§7) only dresses a few lots, it does not re-block the city.

Fences, instanced, on the front lot line only in the prototype (side and rear fences in a later phase):

- Colorbond panel, 1.8 × 2.4 m, the common side and rear fence.
- Timber paling, same module, different material.
- Pool fence, alpha-tested bars, only on lots flagged by the seed (about 1 in 8), set back so it does not cross the driveway.

Shops, only on roads tagged `shops` or whose name Claude marked retail. Do not invent a new commercial street.

- Strip shop: wider box, parapet, verandah awning continuous across 2–4 tenancies, painted signs from `bannerTex` with original names (no real brands). A milk bar is one tenancy with a smaller front and a side door.
- Servo: keep Claude's forecourt position if one exists. Dressing is the canopy edge, price board (original), bowsers as instances, and a concrete apron that does not extend into `R.half`. If no servo anchor exists, do not drop a new one on a racing line. The prototype does not need a servo.

Industrial, only on roads tagged industrial or inside a yard polygon Claude provides:

- Shed: `mtex.shed` is already corrugated. Add a gable roof prism and a roller door atlas instead of a bare box.
- Tilt-up warehouse: taller box, vertical panel lines in the texture, a dock leveller. Reuse `boxesMesh` for the shell and instances for awnings and bollards.

None of these replace `M.blocks` entries that career or traffic might be using as landmarks. New blocks, if any, are additive and outside the carriageway.

### 5.2 Trees, verges, poles

Eucalyptus, one shared trunk geometry and one canopy:

- Trunk: cylinder, 7 sides, tapered, pale bark texture, height scale 8–16 m. Lean a few degrees in the instance quaternion so they are not telephone-straight.
- Canopy: 2–3 flattened ellipsoids (scaled spheres, 8×6 segments), grey-green, hanging past the trunk. That is the read of a gum at game distance. Do not use the current icosahedron trio inside the dressed tile.
- LOD: near tile uses the two meshes. Mid tile (past ~90 m) uses trunk plus one canopy. Far tile (past ~180 m, and anything beyond fog far) is not built. Shadow casting only on the near tile.

Verges:

- A dirt ribbon from `R.half` to `R.half + 2.2`, Y = `R.Y + 0.01`, one `roadRibbon`-style mesh per dressed road, material `dirt`.
- A grass ribbon outside that, to the fence line, or a ground decal patch per lot if the road bends too hard for a single ribbon (use the ribbon first; it is one draw).
- Do not change `M.offMu`. Dirt is visual. Grip stays whatever the road query already returns.

Poles and wires:

- Stobie-style pole: two concrete outer faces and a steel web, approximated by three thin boxes (outer, outer, centre), instanced. Crossarm as now.
- Wires: one `THREE.LineSegments` (or a single thin ribbon mesh) per tile, catenary of 4 points between consecutive poles. Not one object per span. No collision.
- Guide posts: white box with a red reflector, instanced, highway only, outside the shoulder, spacing ~40 m. They are the Wheatbelt post idea with a reflector, not a new physics barrier.
- Letterboxes and wheelie bins: two tiny instances on the nature strip, driveway side. Visual only, no `M.blocks`, so `mapCollide` does not grow a kerb of invisible cubes.

Hide the legacy `treesMesh` instances whose XZ falls inside a dressed tile (scale those instances to 0, the same trick `mapClearRoads` uses). Leaving both kits stacked will shimmer and waste triangles.

### 5.3 Highways, markings, barriers, signs, intersections

The carriageway mesh Claude (or `roadRibbon`) already built stays. Markings are extra decals at `Y + 0.03`, polygon-offset, so they do not z-fight the asphalt.

- Edge lines and a broken centre line as instanced quads along `T`, skipped where `M.junctions` covers the sample (the junction mesh is already unmarked `mtex.plain`, which is correct).
- Double white barrier line only on roads wider than ~12 m or tagged highway. Suburban streets get a broken centre or nothing, matching a quiet Australian street.
- Stop bar and give-way triangle on the approach sample just outside each junction box, not through the middle of the intersection.
- Arrows are phase 3, not the prototype. One atlas cell, instanced.

Barriers, highway tiles only, outside `R.half + shoulder`:

- W-beam: a repeating rail mesh (a bent strip, ~20 tris per 4 m) instanced, posts instanced. This replaces the "vertical texture ribbon" look of `mtex.armco` where the flag is on. Do not delete the old ribbon if it is also a collision wall (`R.wall`). The visual rail sits just outside the collider.
- Concrete median barrier only where a median already exists (dual carriageway). Do not invent a median; that would change the racing line.

Signs, instanced post plus a canvas board, original wording only:

- Street blades at intersections, text from `R.name` if Claude named the road. If the name is empty, skip the blade rather than inventing a suburb name that fights the map.
- Speed numerals on highways, a small set (60 / 80 / 100 / 110) chosen from road width, not from a new gameplay limit.
- Chevron boards on the outside of bends where `|turn|` over 30 m is large. Placement reads `R.T` and does not move the road.

Intersections: do not call `paveJunctions` again. Add the stop bar, the street blades, and a kerb return decal (a quarter ring) outside the paved polygon.

### 5.4 Venues and workshop exteriors

Read anchors from the adapter. If Claude has not marked them, detect by the existing conventions and dress in place:

- A skid pad already has `sign`, `barrier`, `lamps` from `skidPad`. Env 2.0 adds a scrim of gum trees and a Colorbond toilet block **outside** `r`, not a new barrier on the pad.
- Drag strips keep their textures. Extra dressing is a return road fence, a tower with an original name board, and a pit shade sail, all outside the lane boxes `buildStrip` already collides.
- Circuits keep kerbs, walls, and the pit ribbon. Replace the flat garage texture with a row of tilt-up pit doors (atlas) on the **same** wall mesh transform, and add a tyre-stack instance row that does not move `M.blocks`.
- Workshop exterior: if a career or shop anchor exists in the world (a building the player drives to), dress its street face with a roller door, a mezzanine window, and a fenced hardstand. The garage **interior** (`buildGarage`) stays as it is. Do not move the turntable.

If no anchor exists yet, this system waits. Do not drop a workshop on a guessed coordinate.

### 5.5 Atmosphere

Scoped to the active Ironbark map, restored when `setMap` leaves it:

- A slight warm haze: multiply fog near/far by about 0.9 / 1.05 and lerp fog colour a few percent toward the dirt shoulder colour. Store the previous fog on the map and put it back.
- A large, faint dust sheet: one horizontal plane or a second low-frequency term in a **cloned** sky material used only while this map is visible. Do not edit `SKY_FS` in `index.html` in the first prototype. Cloning the material and adding a uniform is a later phase; the prototype uses fog only, because fog is already per-scene and cheap.
- Do not change sun direction, shadow extent, bloom, or `TOD` table entries. Those are global and would change Red Gum screenshots and night racing.
- Do not add a second directional light.

The prototype's atmosphere change is the mild fog tweak only, still behind `env2=1`, still restored on exit.

## 6. Performance strategy and budgets

### 6.1 Rules

- Shared geometry and materials in `kit.js`. No per-house `CanvasTexture`.
- `InstancedMesh` for every repeated prop. `boxesMesh` only for unique shells (one warehouse).
- One wire `LineSegments` per tile, not per span.
- Tiles of ~160 m. Build the tile the car is in and its eight neighbours. Freeze the rest (visible false, `castShadow` false). Update the set when the car crosses a tile boundary, not every frame.
- LOD distances: full 0–90 m, mid 90–180 m, none past 180 m or past the current fog far, whichever is closer.
- Shadow casters: houses, trunks, and barriers in the centre tile only. Bins, wires, markings, grass ribbons do not cast.
- `frustumCulled` left on. No `frustumCulled = false` except the sky, which already opts out.
- Texture budget: 512² RGBA canvas textures, generated once. Aim for ≤ 12 new textures (~12 MB uncompressed GPU, less on the device). Reuse `mtex` where it already matches.
- No new `EffectComposer` pass.
- Prototype must not allocate in the frame loop. No per-frame `setMatrixAt` except if a later phase animates something, and nothing in phase 1 does.

### 6.2 Budgets

Numbers are caps for the **delta versus flag off**, on device, at the prototype camera. SwiftShader counts from a later headless run will be higher and are only for comparing off versus on.

| | Prototype tile (phase 1) | Full Ironbark, populated, one neighbourhood in view (phase 2–3) | Hard ceiling, any view |
| --- | --- | --- | --- |
| Extra draw calls | ≤ 25 | ≤ 70 scenery draws in view | 140 extra |
| Extra triangles submitted | ≤ 80k | ≤ 350k in view | 600k in view |
| Extra geometries | ≤ 20 unique | ≤ 40 unique | 60 |
| Extra textures | ≤ 8 | ≤ 12 | 16 |
| Extra JS heap after dress | ≤ 25 MB | ≤ 80 MB | 120 MB |
| Materials | ≤ 16 | ≤ 24 | 32 |
| Shadow casters | centre tile only | centre tile only | never city-wide |

Draw-call breakdown for the prototype, so the cap is checkable:

| Draw | Count |
| --- | --- |
| House walls, roofs, verandahs | 3 |
| Fences (Colorbond, paling, pool) | up to 3 |
| Driveways | 1 |
| Dirt shoulder + grass | 2 |
| Gums (trunk, canopy) | 2 |
| Poles + wires | 2 |
| Bins, letterboxes, guide posts | 2 |
| Markings (edges, centre, stop bar) | 2 |
| One street blade, one sign | 2 |
| **Total** | **≤ 19**, under the 25 cap with spare for a fog-only change (0 draws) |

Triangle sketch for that tile (instances × geo):

- 8 houses × (box 12 tris + gable ~16 + verandah ~10) ≈ 300
- 40 fence panels × 12 ≈ 500
- 8 driveways × 2 ≈ 16
- 2 verge ribbons ≈ 400 (depends on samples; a 120 m street at 2 m is ~60 quads per ribbon)
- 25 gums × (trunk ~42 + canopy 2× ~100) ≈ 3.5k near; mid LOD drops a canopy
- 8 poles × ~36 + one wire line ≈ 300
- props and markings ≈ 1k

The prototype is intentionally far under the triangle cap. The cap exists so phase 2 cannot "just instance the whole suburb at full LOD".

### 6.3 How phase 1 will be measured (not done in this change)

When the prototype exists, run headless Chromium (Playwright) with WebGL, flag off and flag on, same camera, same map, warmup 60 frames, sample 180 frames:

- `renderer.info.render.calls`, `triangles`, `renderer.info.memory.geometries`, `textures`
- mean frame time and FPS from `performance.now` around `requestAnimationFrame`
- `performance.memory.usedJSHeapSize` when the browser exposes it (Chromium does)

Park the car with a query (`?env2=1&shot=1` or a `window` hook) so the run does not depend on driving. Do not add that hook to the save file.

Software rendering (SwiftShader) is the likely CI path. Report it as relative. A GPU run is the one that can be compared to the S26.

Pass condition for phase 1: flag-on draw-call delta and triangle delta inside the table above, and mean frame time no worse than +15% versus flag off on the same software renderer. If the software renderer is already under 20 fps with the flag off, the pass condition is the delta caps only, and the report says so.

### 6.4 Quality preset interaction

`perfTick` already sheds pixel ratio. The kit does not get its own quality ladder in phase 1. If phase 2 breaks the +15% frame-time budget at `GFX.high`, the response is fewer shadow casters and a shorter LOD near distance, not a new settings key.

## 7. Prototype (phase 1) — specified, not built

Build this only after `loadIronbarkSource()` returns a map.

### 7.1 Which stretch, and why

One flat suburban block, not a highway and not a venue.

Selection, in order:

1. Roads with `R.kind === 'street'` or, if kind is absent, `R.half <= 6` (a 10–12 m local street) and not `R.link`.
2. Reject any road the adapter marked raised, and any road whose own `Y` range exceeds 0.25 m.
3. Reject any sample within **80 m** (XZ) of a raised range, including raised ranges on other roads. "Adjacent" includes the street that feeds a ramp.
4. Prefer a road that has a junction near its middle, so the prototype can show a stop bar and a street blade without dressing the whole intersection's other arms.
5. Take a 120 m run of samples (about 60 steps) on one side plus the opposite verge. Eight house lots, not the whole suburb.

Record the chosen `road.name`, sample index range, and a camera pose (standing on the carriageway, 1.6 m eye height, looking along `T` and slightly toward the houses) in a comment at the top of `ironbark-env.js` once it is real. That pose is the before/after pair for later screenshots.

Why this and not a known `main` street: the mission is Ironbark. Perth's Como / South Perth `sub()` grid (flat, between Mill Point Rd and Canning Hwy, away from the Narrows and the Causeway) is the closest existing analogue and is useful as a **pattern reference** for lot size. It is not the prototype site. Dressing it would touch `buildPerth`, which is unrelated to Claude's file and easy to conflict with for no benefit.

If the incoming map has no street that passes the tests, do not relax the 80 m rule. Stop and report that the raised-road layout covers every residential sample. That is a dependency, not a reason to dress a ramp.

### 7.2 What the prototype includes

- 8 houses: mix of weatherboard and brick veneer, Colorbond gable, street verandah on the ones that face the road, concrete driveway.
- Front fences only: mostly Colorbond, two paling, one pool fence.
- Dirt and grass verges along that 120 m.
- About 20–25 instanced gums, none in the lane (`nearAnyRoad` margin 4 m).
- Poles and a single wire line along the street.
- Letterboxes and wheelie bins, no collision.
- Edge line, broken centre line, one stop bar at the junction end if a junction is in range, one street blade.
- Mild fog tweak while this map is active.
- Legacy trees inside the tile zero-scaled so the new gums replace them visually.

### 7.3 What the prototype leaves out

Raised-road dressing, highway barriers, servo, industrial sheds, venue and workshop exteriors, chevrons, a new sky shader, rain changes, and any `M.blocks` that would narrow the carriageway. Guide posts only if the chosen road is wide enough to read as a highway; otherwise they wait for phase 3.

## 8. Phased rollout

| Phase | Ships | Gate |
| --- | --- | --- |
| 0 | This plan. | Done when the doc is on `feature/ironbark-environment`. |
| 1 | Adapter, flag, one suburban tile (§7), fog tweak, headless off/on measurement, screenshots. | Source file landed. Budgets in §6.2 hold. |
| 2 | Same kit on every flat Ironbark street, tiled and LOD'd. Hide legacy trees per tile. | Frame-time delta at `GFX.high` within 15% on device or, failing a device, the draw/triangle caps. |
| 3 | Highway markings, W-beam, guide posts, signs, intersection decals. | No change to `R.wall` behaviour. A drive down a raised road still uses Claude's deck. |
| 4 | Venue and workshop exteriors, only at adapter anchors. | Anchors exist. Pads and pit lanes still clear. |
| 5 | Atmosphere beyond fog (cloned sky haze). | Restores cleanly when leaving the map. Red Gum fog unchanged. |

Each phase is separately flag-gated. Phase 1's flag turns on the tile only. Later phases check the same flag plus a phase constant in `ironbark-env.js`, defaulting to phase 1 until that phase is accepted. No URL is required beyond `env2=1`.

## 9. Risks

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Claude's file shape is unknown | Dressing the wrong object would either no-op or double-build roads. | Adapter with an explicit null. No second `mkRoad` of their polylines. |
| Raised-road fix edits `mkRoad` / `roadRibbon` / `mapSurface` | A shoulder ribbon copied from today's `roadRibbon` could miss a new vertex layout (superelevation, split decks). | Shoulders sample `R.P/L/Y` only. If those arrays change meaning, update the reader, do not vendor a fork of `roadRibbon`. |
| `mapClearRoads` deletes new props | It already zero-scales instances that touch the lane, and partner meshes within 10 m. | Dress after the clear. Keep props outside `R.half`. Do not pair unrelated instances in one parent with matching counts (the partner heuristic). |
| New `M.blocks` change how the car bounces | `mapCollide` treats every block as a wall. | Prototype props are visual. Houses only reuse existing footprints. |
| InstancedMesh is one cull volume | A city-wide house mesh will miss the LOD and shadow goals. | Tile from the start, even in the prototype (one tile is just the degenerate case). |
| Wires as separate objects | Thousands of draw calls. | One line geometry per tile. |
| Alpha-tested pool fences and tree cards | Overdraw on a phone, especially with MSAA and bloom. | Fences are opaque ribbed sheets. Pool fence is rare. Canopies are solid meshes, not alpha cards. |
| Fog and wet-road traversal | `applyWet` walks every mesh. Extra materials must set roughness high enough, or set `userData` so the wet pass does not pick up fences. | Mark kit materials `userData.r0` intentionally or keep roughness ≥ 0.6 so behaviour matches current roads. Do not put kit materials in `ROADTEX` unless they are the new marking-free shoulder and should look wet. |
| `index.html` merge conflict | The file is the whole game. | Hook is a wrapper at the bottom, not a patch inside builders. See §10. |
| Feature flag stripped by the WebView | Query strings sometimes do not survive. | Default off in source. A one-line constant flips it for a test build without a save migration. |
| Career 7 uses a building as a trigger volume | Dressing that building's exterior could move a trigger if we replace the mesh and the trigger was the mesh. | Do not replace Claude's meshes. Add a child group. Do not touch trigger code. |
| Texture upload hitch on first visit | Canvas textures stall the first `dress`. | Generate the kit at first `env2` load, before the tile, and keep it for the session. |

## 10. Merge-conflict hotspots with Claude's area

Line numbers are `main` at `dcb3c74` and will drift. They are the regions, not a patch.

Highest risk if both edits land in `www/index.html`:

| Region | Lines | Why Claude is likely to touch it | What this work does instead |
| --- | --- | --- | --- |
| `mkRoad`, `roadRibbon`, `roadWall` | 3565–3587 | Raised decks, superelevation, under-deck skirts. | No edit. Read the arrays. |
| `mapSurface`, `mapCollide`, `mapNear` | 3717–3734 | Cars must stick to raised `R.Y` and not fall through. | No edit. |
| `setMap`, `BUILD_MAP`, `MAP_NAMES` | 3754–3757, 3526, 4932 | Registering `m_ironbark` and building it. | Do not add the map. Wrapper after `setMap` at the bottom of the module. |
| `mapClearRoads` | 3669–3705 | Raised meshes getting deleted as "on the road", or clear rules for decks. | No edit. Dress after it. |
| `buildRamp`, `buildPad`, `buildSnakePit` | 1557–1710 | Existing raised decks at Red Gum / Kwinana. | No edit. Not Ironbark, but the same author is fixing raised roads and may pass through here. |
| `applyTod`, `TOD`, sky shader | 1466–1496, 1778–1792 | Unlikely for Career 7, possible if raised roads include a lighting bug. | No edit in phase 1. Atmosphere is a restore-able fog write from the env module. |
| Career block and `barra.cev` | `main` career is ~4972. On `test/merge-b15` the event board is ~5673–5750, including `ironbark_time_trial`. | Career 7. | No edit. The event name is not the map. |
| `store` / `barra.settings` | 686–698, 5145–5167 | New career or settings rows. | No new keys, no new settings row. |

Lower risk:

- `buildPerth` suburb block (~3828–4016). Do not touch. It is the visual reference, not the site.
- `treesMesh` (~3596). Leave the function. Zero-scale instances from the env module.
- Garage interior (~1412). Leave it.

Files that should be new, so they cannot conflict unless Claude picks the same path:

- `www/js/env/ironbark-source.js`
- `www/js/env/ironbark-env.js`
- `www/js/env/kit.js`
- `www/js/env/houses.js`
- `www/js/env/roadside.js`
- `www/js/env/roads.js`
- `www/js/env/venues.js`
- `www/js/env/atmosphere.js`

If Claude's incoming file is also under `www/js/`, the adapter imports it. Do not write into their file. If they choose `www/js/env/` themselves, move the kit to `www/js/env2/` rather than editing their tree. This plan assumes they will **not** use `www/js/env/`, because that path does not exist on `main` today.

`origin/test/merge-b15` touches `www/index.html` in the career and car-shop regions (~618 insertions). Rebasing this branch onto that test build later conflicts only if the phase 1 hook is placed in those regions. The bottom-of-module wrapper avoids the career insertion. It can still conflict on the final `window` export if both sides append there. Keep the wrapper **above** that export and small.

## 11. Dependency and conflict notes

### 11.1 Visible pushed branches

| Ref | Tip | Relevance |
| --- | --- | --- |
| `main` | `dcb3c74` | Base of this branch. World code surveyed above. |
| `origin/test/merge-b15` | `7093945` | Newest shared game-content branch. Career board (Gold Ring, Night Rounds), eight-car test content, tilt steering, vibration. Contains the string Ironbark only as a Red Dirt drag event. No Ironbark map, no raised-road API. Not the base of this branch. |
| `origin/claude/xr6-carby-plates` | `e72377f` | Car shop and XR6 Carby. No world. |
| `origin/carby-sound-test` | `b769e31` | Handling and audio. No world. |
| `origin/ai/claude/issue-4-…` | `959a549` | Back button, already merged as #5. |
| Other `fix/*` and `infra/*` | various | Automation and CI. No world. |

No open PR adds a map or a scenery module (open PRs at inspection: #16 carby-sound-test, #15 XR6 Carby).

### 11.2 Not visible

Uncommitted work and any branch that has not been pushed are invisible. That includes the Career 7 and Ironbark raised-road edits described in the task if they exist only in another working tree. The regions in §10 are the likely collision sites **because** that is where raised roads and career already live, not because those edits were read.

### 11.3 What the prototype and the plan depend on

Depends on Claude:

- A built Ironbark map object with stable `R.P`, `R.T`, `R.L`, `R.Y`, `R.S`, `R.half`, `R.cnt`.
- An explicit raised-span flag, or elevations good enough for the 0.25 m / 80 m test in §7.
- Stable spawn indices so a screenshot camera can be reproduced.
- For phases 4, venue and workshop anchors. Phase 1 does not wait on those.
- Career 7 must not be required to load the map. If their map is only constructed from a career event, the adapter should still be able to call the same builder the event uses, without writing `barra.cev`. If the map cannot be built without career boot, that is a blocker to report, not something to fake by starting a career save.

Does not depend on Claude:

- Kit geometry, materials, tile LOD, fog wrapper, and the flag. They can be written against a stub snapshot, but they should not be committed as a prototype until the real map exists. A stub would risk dressing the wrong place and would violate "one existing area of Ironbark".
- The decision to keep roads, physics, career, and saves untouched.

Conflicts to avoid when their branch is merged later:

- Do not both wrap `setMap`. If they replace `setMap`, call `dress` from the adapter at the end of their builder instead, still guarded by `ENV2`. One of those two, never both.
- Do not both add `www/js/env/`.
- Do not treat `ironbark_time_trial` on the b15 career board as a world coordinate. It is a drag at Red Dirt. Dressing Red Dirt because of that name would collide with Career 7's event venue and with `buildStrip`.
- Do not "fix" raised roads in the env kit (no skirts, no extra collision, no rewritten `hAt`). If a deck looks wrong, that is their bug.

### 11.4 Integration branch note

`origin/test/merge-b15` is the newer integration line for career and cars. This plan is based on `main` on purpose. When phase 1 starts, rebase or merge **only** if Ironbark itself landed on a descendant of b15. Do not drag the car-audio test build into the environment branch just to see Career 7's event names. Those names are not coordinates.

## 12. Ready to build once the file lands

1. Read the new file and fill in the real module path inside `ironbark-source.js`. Confirm whether Ironbark is a `BUILD_MAP` key or a side file.
2. Add the `setMap` wrapper at the bottom of `www/index.html` (§4.2). Default off.
3. Implement `kit.js` plus the phase 1 slice of `houses.js`, `roadside.js`, `roads.js`, and the fog-only `atmosphere.js`.
4. Run the §7 selector. Record the road name and sample range. If nothing passes, stop.
5. Measure flag off versus on (§6.3) and take the before/after shots from the recorded camera.
6. Do not open a merge. Keep the flag off by default.

Nothing in this change implements that list. No prototype code was written.

## 13. Confirmation

This change adds only this document. It does not modify `www/index.html`, physics, career, or saves. It does not check out, commit to, rebase, or push any branch except `feature/ironbark-environment`. It does not merge and does not deploy.
