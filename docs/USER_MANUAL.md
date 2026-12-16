# Vortex PT v3.0.0 — Engineering User Manual & Technical Guide

**Post-Tensioning CAD & Detailing Studio — Production Release v3.0.0**  
*Built for Post-Tensioning Structural Engineers, PT Contractors, and CAD Detailers*

---

## 01. Platform Overview & v3.0.0 Studio Interface
Vortex PT v3.0.0 is a native Rust/Tauri Fluent Desktop Studio paired with the autonomous Vortex PT Python Engine v3.0.0. It bridges finite-element post-tensioned design software (**Bentley RAM Concept** and **ADAPT-Builder**) directly to construction-ready **AutoCAD (.dwg / .dxf)** shop drawings, GA formwork plans, loading plans, minimum reinforcement layouts, and Excel fabrication schedules—with **zero host FEA license required** and 100% offline capability.

- **Navigation Rail (Collapsible via Hamburger icon):**
  - `Model`: 2D CAD Plan, Profile Viewer, Edit Mode & Inspector.
  - `GA Plan`: General Arrangement concrete plan & CAD Style Editor.
  - `Loading`: Area, Line & Point load plan + legend.
  - `Tables`: Cutting lengths, Chair summary & Project Takeoff.
  - `Rebar (BETA)`: ACI 318-25 Minimum Reinforcement & Kholy RFT dynamic blocks.
  - `3D`: Interactive 3D spatial viewport & Clash Auto-Solver.
  - `Settings`: 5-category engineering, CAD & license console.
- **Top Command Toolbar:** `Open`, `Reload`, `Export`, `Fit`, `Manual`, `Warnings` (amber badge), `Quick Settings`, `Edit`, `Save / Convert`, `All / Lat (X) / Long (Y)` filter, and Tendon Quick Search.
- **Command Palette (`Ctrl + K` / `Ctrl + P`):** Press anywhere to jump to workspaces, run commands, or locate any tendon.

---

## 02. Opening, Importing & Bidirectional Model Conversion
Vortex PT natively imports and converts between the industry's two leading PT design platforms:

- **Bentley RAM Concept (`*.cpt`, `*.cpt8`):** Direct native binary parsing of slabs, drop panels, sunken/inverted slabs, openings, columns, walls, beams, tendons, control points, jacks, loading plans, and rebar. Handles transverse beam steps, flat high-support invariants, and slanted edge collinear dimensions.
- **ADAPT-Builder (`*.adm` with `*.inb`/`*.inp`, or direct `*.inp`):** In ADAPT-Builder, run `File -> Export -> Generic Model (*.inp / *.inb)` into the same folder as your `.adm` file with the matching base name. Vortex PT extracts exact cross-sectional area (`Aps`), End 1 & End 2 elongations, and straight-span (`prof_type = 8`) flat elevations.
- **Save / Convert Structural Model (`Ctrl + S`):**
  - **Save Edited `.cpt` / Convert ADAPT -> RAM:** Writes edited tendons, profiles, and jacks back to native `.cpt` (preserving loads & strips) or converts ADAPT models to RAM Concept with optional FE Mesh Regeneration (`0.25–5.0 m` element size) or Rebuild from Scratch.
  - **Save Edited `.inp` / Convert RAM -> ADAPT:** Exports slabs, drops, openings, columns, walls, beams, tendon profiles, and optional Rebar & Mesh into an ADAPT Generic Exchange `.INP` file (`File -> Import -> Generic ADAPT File (.INP)`).

---

## 03. 2D Model Viewport, Layers & Interactive CAD Editor
- **Viewport Navigation:** Pan with Middle or Right Mouse drag; Zoom with Scroll Wheel toward cursor; press `Spacebar` or click **Fit** to zoom to slab extents; use the bottom-right **Overview Minimap** on large floor plates.
- **12 Drawing Layers:** Independently toggle `Slabs (Formwork)`, `Drop Panels / Caps`, `Slab Openings`, `Columns & Walls`, `Beams`, `Latitude Tendons`, `Longitude Tendons`, `Stressing Jacks`, `Chair Heights`, `Control Points Only`, `CAD Grid`, and `Collision Points` (UI-only clash markers).
- **Interactive CAD Edit Mode (`Edit` / `Done Editing`):**
  - Enters *Control Points Only* mode (hides intermediate chairs while editing and auto-recomputes chairs, elongations & QA on exit).
  - **5 CAD Tools:** `Select / Edit Control Point` (numeric Elevation mm, Station m, High/Low/Anchor), `Move Tendon` (drag or mm nudge), `Draw New Tendon` (configurable strands & Live/Dead ends), `+ High Point`, and `+ Low Point`.
  - **Precision Controls:** Master CAD Object Snap (`F3`: `END`, `MID`, `PER`, `INT`, `CEN`, `NEA`), Ortho Lock (`F8`), and Undo / Redo (`Ctrl + Z` / `Ctrl + Y`).

---

## 04. Parabolic Tendon Profiling & Chair Engineering
Selecting any tendon opens the bottom **Longitudinal Elevation Profile Dock**, plotting `LIVE JACK` -> `DEAD END`, centerline elevations (`CL`), `SOFFIT EL.`, slab depth, low/high chair tags (`L=` / `H=`), intersecting beam sections, and span dimensions.

- **Chair Height Governing Formula:**
  `Fabricated Chair Height = Tendon Centerline Profile (CGS) - Deduction Constant`
- **Rounding & Physical Clamp:** Rounds to `1`, `2`, `5`, `10`, or `25 mm` increments with a `20 mm` minimum physical clamp. Anchors are excluded from chair summary tables.
- **Datum & Beam Rules:** Supports `Top of Slab (CL *)` vs. `Bottom Soffit` anchor datums, `Vortex` vs. `ADAPT Native` chair sources, direct beam soffit referencing for Wide Beams (`> 500 mm`), stem deductions for Narrow Beams (`<= 500 mm`), and clean Beam Exit Transitions.

---

## 05. General Arrangement (GA) Plan & CAD Style Editor
- **Concrete & GA Summary:** Computes Net Slab Area (`m²`), Estimated Concrete Volume (`m³`), Continuing/Stopped Columns, Downstand/Inverted Beams, and Walls/Drops/Openings.
- **11 GA Plan Layers & Legend:** Toggle individual concrete members, structural labels, opening dimensions, and CAD grid alongside a collapsible GA Legend.
- **Interactive GA Style & Hatches Editor (`Edit GA Style`):** Live dark AutoCAD preview editor to customize all 12 structural element types (`slab_main`, `drop_panel`, `slab_inverted`, `slab_sunken`, `column_continuing`, `column_stopped`, `column_above`, `wall_continuing`, `wall_stopped`, `beam_downstand`, `beam_inverted`, `opening`)—ACI/Hex colors, linetypes, lineweights, hatch patterns & scales, `All Columns Stopped`, and annotation height/color.

---

## 06. Structural Loading Plan & Load Legend Studio
- Automatically extracts **Area Loads (`kN/m²`)**, **Line Loads (`kN/m`)**, and **Point Loads (`kN`)** across SDL, Live (U/R), and custom load cases.
- Displays hatched zones (e.g., `A1`, `A2`) and line loads (`L1`) with an interactive **Loading Plan Legend** summarizing SDL, Live, Area (`m²`), and Length (`m`). Concrete self-weight is excluded from superimposed values.
- Click **Export Loading Plan (.dwg)** to generate a layered AutoCAD drawing with hatches and tabular legend.

---

## 07. 3D Spatial Viewport, Clash Detection & Auto-Solver
- **3D Controls & Layers:** Presets (`Isometric`, `Top`, `Front`, `Side`, `Fit All`), interactive orbit/pan/zoom, XYZ gizmo, 10 color-coded layer chips, and `Locate in 2D Plan` from any selected tendon card.
- **3D Duct-to-Duct Clearance Engine:** Evaluates 2D crossings with continuous absolute CGS elevations and dynamic duct heights (13 mm monostrand, 20 mm 3-strand, 22 mm 4/5-strand, 85 mm beam). Flags `3D_DUCT_PENETRATION` and `TENDON_WEAVING_KNOT`.
- **Clash Inspector & Auto-Resolver:** Click any clash marker in 2D or 3D to run **1-Click Auto-Resolve** (enforces anti-weaving layer order and positive vertical clearance) or **Manual Elevation Adjust** (Nearest CP or Local Curve) with snapshot-based **Clash Undo**.

---

## 08. Engineering Compliance & QA Diagnostics
Every model is audited against **ACI 318-25**, **PTI 6th Edition**, and **Eurocode 2**:
- **Local-Datum Concrete Cover (`COVER_VIOLATION`):** Anchors top/bottom cover checks to local drop panels, sunken slabs, and up-panels, highlighting the exact station on the Profile Viewer.
- **Two Dead Ends Check:** Critical alert when both ends are blind dead-end anchors.
- **Two-Live & Single-End Length Thresholds:** Flags short two-live tendons (`TWO_LIVE_BELOW_MIN_LENGTH`) and long single-live tendons (`LONG_TENDON_REQUIRES_TWO_LIVE`) against `min_two_live_length_m` (default `35.0 m`).

---

## 09. Minimum Reinforcement Studio (Rebar BETA)
- **Auto-Draw Min RFT:** Generates ACI 318-25 top support mats over columns and walls snapped to the **12 m Stock Bar Ladder** (`2400` to `12000 mm`), automated **Opening Trimmer Bars**, and **Slab Fabric Mesh** (Bottom Mesh + Conditional Top Mesh by slab thickness).
- **Interactive Rebar Properties:** Edit any bar/mat across 11 **Kholy RFT** block types, diameters (`T10–T32`), count, spacing, length, hook/leg lengths, and rotation, or click `+ Add Bar`.
- **Export RFT to CAD:** Outputs AutoCAD DWG drawings using `KHOLY RFT DYNAMIC BLOCK V4.dwg` (with automatic DXF fallback).

---

## 10. Fabrication Schedules, Column Toggles & Material Takeoff
- **5 Interactive Sub-Tabs:** `Cutting Lengths (Combined)`, `Latitude Direction (X)`, `Longitude Direction (Y)`, `Chair Heights` (with `3-Strand` & `5-Strand` columns), and `Project Takeoff` (`m²/kg`, `m²/ton`, `kg/m²`, anchors). Double-click any tendon row to locate it on the 2D Plan.
- **2-Line Fluent Column Export Toggles:** Switches beneath each header (`Invert Toggles`, `All ON`) stay visible in the UI while controlling exported Excel and CAD schedule columns.
- **Grout & Site Stressing Report:** Computes duct grout volume in `L (m³)` and exports the **Site Stressing & Chair Execution Report (.xlsx)** with ACI/PTI `±7%` field elongation tolerance bounds.

---

## 11. Fast CAD Export Center & AutoCAD Production Standards
- **Unified Export Modal:** Choose `Shop Drawing`, `Design Drawing`, or `RFT Minimum (BETA)` and batch-export CAD DWG, Separate X/Y Plans (or Side-by-Side Dual Plan), GA Plan + Legend, Loading Plan + Legend, Excel Schedules, and Site Stressing Report.
- **Universal AutoCAD Discovery:** Detects AutoCAD 2012–2028+ (`accoreconsole.exe` with `acad.exe` fallback).
- **Shop Drawing Standards:** `STRUCTURAL_FORMWORK_PLAN` block encapsulation, directional `*-X`/`*-Y` layers, dual dimension styles (`PT_LONGITUDINAL_DIMS`, `PT_SPACING_DIMS`), outward anchor `CL *` callouts, auto-splitting CAD tables (`> 20 rows`), and single-side slope-aligned Tendon ID blocks (`Vortex-PT-ID-PTP`, `Vortex-BT-ID`, `BLOQUE1`).

---

## 12. Quick Settings, Preferences & Persistent Templates
- **Contextual Quick Settings Drawer:** Context-aware slide-over panel tailored to your active tab with instant apply.
- **5-Category Settings Console:** `Chairs & Detailing`, `Strands & QA`, `CAD & Output`, `Rebar (BETA)`, and `System & License` (51+ parameters, `Mica Alt` / `Mica` / `Dark Solid` backdrops).
- **AppData Template Isolation:** Custom blocks and `settings.json` live in `%APPDATA%\VortexPT\templates\`, protected from installer overwrites. Includes `Edit in AutoCAD`, `Sync Blocks`, `Open Folder`, and `Reset Defaults` (with timestamped backup).

---

## 13. Hardware-Locked Cloud Licensing & Silent Auto-Updates
- **Cloud Licensing:** Paste `VTX-CLOUD-...` in `Settings -> System & License` to activate and bind to your workstation hardware. Use **Sync License** for 1-click remote renewals, work offline for up to **30 days** via signed DPAPI lease, or activate air-gapped workstations with `VTX2-...` offline keys.
- **Silent Auto-Updates:** Background updater checks GitHub Releases, downloads quietly, and upgrades in-place via **Restart & Install** without touching AppData customizations.

---

## 14. Keyboard Shortcuts, Strand Specifications & Support
| Shortcut | Action | Context |
| :--- | :--- | :--- |
| `Ctrl + K` / `Ctrl + P` | Open Global Command Palette | Global |
| `Ctrl + O` | Open RAM Concept (`.cpt`) or ADAPT (`.adm` / `.inp`) | Global |
| `Ctrl + S` | Open Save / Convert Structural Model | Global |
| `F3` / `F8` | Toggle CAD Object Snaps (`F3`) / Ortho (`F8`) | 2D Edit Mode |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo Control Point & Tendon Edits | 2D Edit Mode |
| `Spacebar` / `F` | Fit Floor Plate to Viewport | 2D / GA / Loading |
| `Esc` | Clear Selection & Close Panels | Global |

### Standard Strand Specifications (ASTM A416 Grade 270)
- **0.5" (12.7 mm):** Area `98.7 mm²`, Weight `0.775 kg/m`, `Ep = 195,000 MPa`, `Ppu = 183.7 kN`, `0.80 fpu = 147.0 kN`.
- **0.6" (15.2 mm):** Area `140.0 mm²`, Weight `1.102 kg/m`, `Ep = 195,000 MPa`, `Ppu = 260.7 kN`, `0.80 fpu = 208.6 kN`.

### Direct Technical Support
- **WhatsApp Direct Support:** `+20 155 222 8306` (`https://wa.me/201552228306`)
