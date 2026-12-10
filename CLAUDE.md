# INST-202 Practical — project notes

3D bench simulators for SAIT INST-202 practicals, following the patterns of the sister project
`C:\Users\RyanP\AppData\Elec256Practical` (live at https://rpyaanng.github.io/Elec256Practical/).
Read `elec-256-final-practice-1.html` there as the reference implementation.

## Conventions to carry over from ELEC-256

- **One self-contained HTML file per simulator** (~150–170 KB each), plus an `index.html` landing page and `.nojekyll`. No build step; hosted on GitHub Pages.
- **Libraries:** three.js r128 from cdnjs + `OrbitControls.js` from `cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/`. Fonts: Barlow Condensed (display), IBM Plex Sans (body), IBM Plex Mono (readouts).
- **Look:** light "bench" palette via CSS custom properties (`--bench #c3ccd1`, `--paper #f6f7f5`, `--ink #1b2127`, `--jack #c42f27`, …). Full-screen `#stage` canvas with a top bar (brand, stage pills, timer chip) and floating `.panel.left` (guide/steps) and `.panel.right` (instruments/readouts).
- **3D bench:** devices are built from primitives; faces/labels are drawn onto canvas textures (`canvasTex`, `draw*Face`). Terminals are `addJack(id, label, parent, pos, normal, color)` entries in a global `JACKS` list with `JIDX` lookup. Picking via raycaster (`pick`), camera presets via `goView(k)`, WASD/QE camera movement, eased camera animation in the render loop.
- **Wiring:** user clicks two jacks to add a lead (`addLead`), with colour selection, undo/redo history, ≤2 plugs per jack.
- **Simulation:** nodal analysis — build a conductance matrix from leads, switch states and loads (`solveOnce`), solve with `gauss`, iterate until relay states settle (`settleCircuit`), current-limit on shorts. `recompute()` re-solves and refreshes 3D state, HUD and checklists after every change.
- **Modes:** `start(mode)` resets global state `S`. Modes: `practice` (rendered in the UI as **Tutorial** — a locked, slide-by-slide walkthrough `PSTEPS` (68 steps) / `PSTEPS_DW` (66 steps) where the user steps with **Next** / **Back** while keeping camera controls free; deterministically replays state via `applyTutorialState()`, highlights each calculation on `tankSVG(sc, hl)`, drives live Fluke 754 DPC and Emerson 475 menus/dialogs step by step, and fills & highlights every calibration sheet section and upscale/downscale row 1 by 1), `exam` (timed 90 min, random scenario, 2 instructor calls, no hints), `sandbox`, and `free` (post-exam exploration).
- **Grading:** `grade*()` functions return `{score, tests, allPass}`, rendered with `fbList`.

## INST-202 specifics

**The final practical:** calibrate a Rosemount 3051CD (range 2, ±250 inH2O) on a 5-valve manifold for a
**dry-leg level** application in 1.5 h. Students calculate LRV/URV/span in "W.C. as `h × RD` (H leg = transmitter-
below-tap + tap-below-LRV), convert the level tolerance (inches) to "W.C. and % of span, configure the 3051 with a
HART 475 (tag, inH2O, LRV, URV, damping, **linear**), take As Found at 0/25/50/75/100 % up then down, calibrate if any
point is out (zero trim → lower/upper sensor trim → analog output trim), take As Left down then up, and fill the
SAIT `Cal_Sheet-rev.2` (everything except As Found trial #2 and the supervisor signature).

**Bench equipment:** 2× 0–30 psi + 2× 0–15 psi regulators, 2 digital (Crystal XP2i) + 2 analog (0–30 psi) test gauges,
Fluke 754 DPC (loop power via SETUP, 250 Ω HART resistor), Fluke 700P04 (0–15 psig, ±0.05 % FS → ±0.2 "W.C.),
2 red + 2 black banana leads, 2 two-ended + 2 three-ended quick-connect hoses. Real 3051 saturates at 3.9 / 20.8 mA.

**Instructor's sig-fig rule:** be consistent. "W.C. values (inputs, tolerance, P04 accuracy) take **one decimal**;
mA values take **three decimals**. The grader enforces this.

**Worked practice example (student's own):** LIT-638, 18.5" + 10.8" leg, 142.7" level span, RD 1.16, ±1.0" level,
damping 0.4 s → 34.0–199.5 "W.C., span 165.5, ±1.2 "W.C. = 0.70 % = ±0.112 mA.

### `inst-202-final-practice-1.html` architecture (deviations from ELEC-256)

- No nodal solver: the loop is a single series circuit, so `evalElec()` uses union-find nets over leads
  (754 `f_ma` → `tx_p`, `tx_n` → `f_mcom`; 475 `h_p`/`h_n` across). `solvePneu()` uses union-find over pneumatic
  nodes (ports, hoses, manifold chambers `HC`/`LC`, `ATM`). Trapped volumes keep their pressure. Unplugged gauge,
  P04 and manifold ports vent, and so does any hose in use with an unplugged end; regulator outlets self-seal.
- Pneumatic ports: `addPort()` / `PORTS` / `PMAP`, hoses in `S.hoses` (`h2`, `h2b`, `h3a`, `h3b`), `clickPort()`.
- 3051 model: `makeTx()` gives sensor gain/offset (`sg`, `so`), trim (`tk`, `tc`), D/A (`a`, `b`, `dg`, `dof`), damping
  filter in `txTick()`. As Found errors are designed to be out of tolerance. `S.txAF` snapshot grades As Found.
- 754: `S.f`, `f754Key()`, `draw754()` (DOM canvas `#c754` doubles as the 3D screen texture). 475: `S.h`, `MENUS`
  (Device Dashboard tree), `METHODS` (zero/lower/upper/atrim/loopTest/rangeApply dialog sequences), `draw475()`
  on `#c475`. Config edits are staged in `S.h.pending` until SEND.
- Grading (/50): `gradeSetup` 12, `gradeConfig` 8, `gradeCal` 10, `gradeSheet` 20. Exam = random scenario
  (`randomSc`), 90 min, 2 instructor calls.

### Ametek PK II deadweight tester (alternative input standard)

- Chosen on the start overlay (`#stdSeg` → `stdChoice`, saved in localStorage) and copied to `S.std` (`'p04'` | `'dwt'`)
  by `start()`; `isDW()` gates everything. `applyStd()` shows `DWG` (3D model), `#dwSec` (right panel) and the PK II camera
  preset. In P04 mode the tester is hidden and its obstacles (`addObst(..., cond)`) are ignored by cable routing.
- PK II (PK2-304WC-SS, listed as `PK II`, 0–300 "W.C.): 4 "W.C. carrier + 10 plates (2×100, 50, 20, 2×10, 5, 2×2, 1 = 300 "W.C., `DW_PLATES`) → every whole number 4–304 "W.C.
  ±0.05 % of reading (evaluated at URV on the sheet). State `S.dw` {carrier, inlet, outlet 'off'|'open'|'vent', plates, pInt, sup, float, leak}.
  The weight carrier (open tube with a knurled seat ring at the bottom for the plates; seated, it hangs on the ceramic ball with
  the ball's crown showing in the tube mouth; stored, it sits sunk in a hole) starts off the ball. Stored plates sit on edge, sunk to their centre line. `dwToggleCarrier()` won't lift it while
  plates are on, `dwTogglePlate()` refuses plates until it's on, and `dwLoad()` is 0 without it. Plates are ring meshes
  (`DW_R` radius, `DW_THICK`, bore `DW_HOLE`) placed by `dwLayout()`, either stacked on the carrier flange or standing in slots.
- Pneumatics: ports `DWI` (supply) / `DWO` (outlet) plus internal node `DWS`. OUTLET OPEN joins DWO–DWS, VENT joins
  DWO–ATM, OFF seals the port. `dwTick()` ramps `pInt` to the plate load when INLET is on and the supply is at least load + 2 psi;
  then the weights float. The tick re-runs `solvePneu()` while it moves.
- Test points: the student picks whole numbers in LRV–URV (rising in rows 1–5, mirrored in rows 6–10). `rowInput(i)` reads them
  from the sheet (`dwRowVal`, falling back to `dwSuggest()`), and `rowReq(i)` = `reqFor(x)` = 4 + 16·(x − LRV)/span. Sensor
  trims are graded at the lowest/highest sheet point (`trimPt`), with the plate value entered. `gradeSetupDW` replaces the
  P04/regulator items (30 psi supply to INLET, OUTLET → MH, 754 measuring mA with the HART resistor). Tutorial mode uses
  `PSTEPS_DW` (66 steps) through `STEPS()`.
