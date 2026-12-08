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
- **Modes:** `start(mode)` resets global state `S`. Modes: `practice` (guided steps `PSTEPS` with live checks), `exam` (timed, staged Part A drawing → Part B wiring, attempts, instructor grading with itemized feedback), `sandbox`, and `free` (post-exam exploration).
- **Grading:** `grade*()` functions return `{score, tests, allPass}`, rendered with `fbList`.

## INST-202 specifics

TBD: fill in once the practical's tasks, equipment, and marking scheme are known.
