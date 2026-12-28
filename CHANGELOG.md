# Changelog - Vortex PT

All notable changes to the **Vortex PT** Post-Tensioning Shop Drawing & Analysis Platform will be documented in this file.

---

## [4.1.1] - 2026-12-28

### Highlights: Pour Strip Pan-Box Fix, Dynamic Anchor Visibility, Block Sync & Rebar Refinements

### Added & Improved
- **Pour Strip vs. Pan Box Fix**: Auto-detects Pour Strip slabs and interactive Pour Strips / Construction Joints as temporary voids for Pan Box detection without changing slab area.
- **Unified Dynamic Anchor Block & Block Sync**: One dynamic block with per-end AutoCAD Visibility states via `acad.exe` COM (`LM:setdynpropvalue`), plus force-sync DXF caching and visibility discovery.
- **Tendon ID Placement**: Defaults to `LIVE > Slab Edge > Left (Lat) / Top (Long)` with matching edge alignment.
- **Rebar Refinements**: Shear wall column-equivalent ACI sizing, `1.5 m` clear-gap split threshold (`L >= 3.5 m`), cantilever `max(1.5*L_cant, L_int/5, 1.00 m)` back-span, wall-supported overhang downgrade to `INTERIOR`, and skipping trimmers up to `500 × 500 mm`.

---
## [4.0.1] - 2026-12-23

### 🚀 Highlights: Temperature Load Units (°C), Auto-Updater Fix, ADAPT Load Roundtrip & GA Plan Blocks

### Added & Improved
- **Temperature Load Unit (°C) (`core/models.py`, `core/adapt_inp_extractor.py`, `core/loading_plan_processor.py`, `export/adapt_inp_exporter.py`, `export/dxf_exporter.py`, `desktop/src/views/LoadingPlanView.tsx`)**:
  - Added `is_temperature_load_case()` detection across backend and frontend, mapping ADAPT subtype `3` and temperature/thermal case names (including user-named `Temp` cases) to `"temperature"`.
  - Displays `°C` (DXF `%%dC`) across Loading Plan canvas labels, hover tooltips, legend headers/columns, load audit, and load editor, and excludes temperature loads from gravity `kN`/`kN/m²` totals.
- **Auto-Updater Fix & Reliability (`installer.iss`, `core/updater.py`, `core/version.py`, `desktop/src/App.tsx`, `desktop/src/components/UpdateModal.tsx`)**:
  - Removed `/T` from `taskkill.exe` in `installer.iss` so the silent installer no longer kills the detached `apply_update.ps1` updater script before relaunching Vortex PT.
  - Upgraded same-AppId installs in-place cleanly (without self-uninstalling), cleaned stale `{app}\engine` and `{app}\_internal` folders, and added breakaway detached launching with dynamic registry `InstallLocation` relaunch.
  - Added pre-release-aware version comparison (`4.0.0-exp < 4.0.0 < 4.0.1`), transient SSL/network retries, and a manual **Open Installer Manually** fallback inside the Software Updates modal.
- **ADAPT-Builder Load Reading, Editing & Save-Back (`core/adapt_inp_extractor.py`, `core/adapt_adm_extractor.py`, `export/adapt_inp_exporter.py`, `engine_api/server.py`, `desktop/src/views/LoadingPlanView.tsx`)**:
  - Reads ADAPT 2019 nested `~DATA LOADS` blocks and ADAPT v19 `.ADM` binary load records with full `Fx/Fy/Fz/Mx/My` editing and official nested `.INP` save-back.
- **GA Plan AutoCAD Blocks & Column/Wall Classification (`core/ga_processor.py`, `export/dxf_exporter.py`, `desktop/src/components/GAStyleEditorModal.tsx`)**:
  - Groups columns, shear walls, and openings into dedicated AutoCAD blocks (`GA_COLUMNS_WALLS_CONT`, `GA_COLUMNS_WALLS_STOP`, `GA_COLUMNS_WALLS_PLANTED`, `GA_OPENINGS`) with accurate Stopped / Continuing / Planted classification.
- **Tab-Aware Export Defaults & Lat/Long Layer Sync (`desktop/src/components/ExportModal.tsx`, `desktop/src/App.tsx`)**:
  - Export dialog defaults match the active tab (GA Plan exports GA only, Shop Drawings exports shop drawings & schedules).
  - Top `All | Lat (X) | Long (Y)` buttons stay bidirectionally synced with sidebar `Latitude Tendons` / `Longitude Tendons` toggles.
  - Hidden P/A analytics & heatmap UI while keeping `core/engineering_analytics.py` dormant.

---

## [4.0.0] - 2026-12-21

### 🚀 Highlights: Rebar Quick Settings, Bar Cutting Length Mode, Custom `k * ts` Fix & ACI 318-25 Detailing Overhaul

### Added & Improved
- **Rebar Quick Settings & Custom `k * ts` Fix (`desktop/src/components/QuickSettingsDrawer.tsx`, `desktop/src/views/RebarView.tsx`)**:
  - Fixed the `Distribution Width` `Custom (k × ts)` selector in Rebar Studio so selecting it reliably displays the `k * ts` input field beneath it without snapping back.
  - Added **Distribution Width** (`ACI c + 3·ts`, `Extended c + 6·ts`, `Custom k * ts`) and **Bar Cutting Length Mode** directly inside the Rebar Quick Settings drawer.
- **Bar Cutting Length Mode — 12m Stock vs Calculated Nearest 100 mm (`core/min_rebar_generator.py`, `core/settings.py`, `engine_api/server.py`, `export/dwg_direct_rebar_engine.py`, `desktop/src/views/SettingsView.tsx`)**:
  - Added `min_rft_bar_length_mode` setting (`stock_12m` vs `calculated_100mm`) across backend, API, Quick Settings, Rebar Studio, and Settings.
  - `stock_12m` snaps bars to the zero-scrap 12 m stock ladder (`2400`–`12000 mm`).
  - `calculated_100mm` uses the calculated required cutting length rounded to the nearest `100 mm`, bounded by concrete envelope.
  - Generalized `L-BAR KHOLY RFT TOP` span alignment in `dwg_direct_rebar_engine.py` to support any `100 mm` multiple `>= 600 mm`.
- **ACI 318-25 Detailing Accuracy, Drop Panels & Exact Spans (`core/rebar_plan_analyzer.py`, `core/ga_processor.py`, `core/min_rebar_generator.py`)**:
  - Support boundary condition (Interior / Edge / Corner `l2`, `ts`, drop panel) strictly governs `A_s,min`; `c + 6·ts` distributes the exact same `A_s,min` over a wider band.
  - Added oriented MRR and support-relative drop panel detection for rotated drops and drop panels over large/elongated columns and shear walls.
  - Unified adjacent support span solver ignoring local interior shafts for exact directional spans.
- **Kholy RFT V4 Mesh Dynamic Block (`core/settings.py`, `export/dwg_direct_rebar_engine.py`, `export/dxf_rebar_exporter.py`)**:
  - Added safe AppData template auto-upgrade (with `.bak` backup) for `KHOLY RFT DYNAMIC BLOCK V4.dwg/.dxf`.
  - Automatically clears and hides `TOPMESH` after field update when disabled or below slab thickness threshold.
- **Updated `Vortex_RFT.cuix` Ribbon & Auto `FILEDIA` Restoration (`cad_plugin/VortexRFT.bundle/`, `core/autocad_discovery.py`, `export/dwg_direct_rebar_engine.py`)**:
  - Replaced `Vortex_RFT.cuix` with the latest ribbon package (with LAN UNC paths scrubbed from `LSPFiles.cui`) and bumped `PackageContents.xml` to `4.0.0`.
  - Automatically sets `FILEDIA = 0` during CUIX loading/installation (with `_.CUILOAD` fallback) and batch CAD scripts, then unconditionally restores `FILEDIA = 1` afterwards (including error handler and MNL guard).

---

## [3.0.4] - 2026-12-19

### 🚀 Highlights: Interactive CAD Distribution Grips, Global Delete Key & No-Tendon Top & Bot Rules

### Added & Improved
- **Interactive CAD Distribution-Length Grips (`desktop/src/views/RebarView.tsx`, `engine_api/server.py`, `core/models.py`)**:
  - Added draggable cyan stretch arrows at both ends of the distribution band (`DIM`), endpoint length grips, and center move grip with live 60fps preview, translucent zone rails, floating HUD, and exact mm display.
  - Fixed `api_rebar_update` (removed read-only `kholy_callout_t` assignment), added `dim_center`/`start`/`end` updates, automatic `autocad_bar_count` recounting, and fixed sidebar `FieldRow` draft/commit editing with `-200/-100/+100/+200 mm` buttons.
- **Global `Delete` Key Support in Edit Mode (`desktop/src/App.tsx`, `RebarView.tsx`, `LoadingPlanView.tsx`)**:
  - Pressing `Delete` now removes selected tendons/CPs (Model Edit Mode), rebar bars (Rebar View), or loads (Edit Loads mode), guarded against active typing inputs.
- **Loading Plan RAM-Style Edit Mode (`desktop/src/views/LoadingPlanView.tsx`)**:
  - Automatically hides CAD hatched overlays when entering Edit Loads or the `Loads Editor` tab, displaying full RAM framing (beams, walls, drop panels) and stacked raw loads with quick Load Case filtering and overlap cycling.
  - Clicking `Done Editing` (or switching back to `Legend`) recalculates CAD zones & hatches when dirty and restores CAD view.
  - Removed hardcoded occupancy Quick Load Presets (`Residential`, `Office`, `Parking`, etc.).
- **No-Tendon / Unstressed Area Rebar Rules (`core/min_rebar_generator.py`)**:
  - Facing core walls and single core faces without parallel PT tendons now emit `U-BAR` / `LU-BAR KHOLY RFT TOP & BOT` with `T16@150` Top & `T16@200` Bot.
  - Opening-shadow no-tendon upgrades updated to `T16-200-B`.
  - Non-core cable-free zones `> 1.60 m` emit `TOP & BOT` `T16@200` Top & `T16@200` Bot with improved gap detection, edge-strip filtering, and deduplication.

---

## [3.0.3] - 2026-12-18

### 🚀 Highlights: ACI 318 Min RFT & Span Parity, Kholy RFT V4 Mesh Zones & AutoCAD VortexRFT.bundle

### Added & Improved
- **ACI 318 Minimum Reinforcement & Span Accuracy (`core/rebar_plan_analyzer.py`, `core/min_rebar_generator.py`)**:
  - Removed the artificial 250 mm thickness floor for `A_s,min` calculations, added directional span (`L/5`) & tributary width (`l2`) analysis, fixed drop panel `A_cf` calculation, and enforced 100% Python-to-AutoCAD bar-count parity.
- **Kholy RFT Dynamic Block V4 (`templates/KHOLY RFT DYNAMIC BLOCK V4.dwg`, `export/`)**:
  - Adopted `KHOLY RFT MESH` V4 parameters with per-slab-zone mesh blocks, exact net `Slab_Area`, and independent Top/Bot diameter & spacing parameters.
- **AutoCAD `VortexRFT.bundle` Integration (`cad_plugin/VortexRFT.bundle/`, `installer.iss`)**:
  - Auto-installed by Setup with auto-loaded Ribbon & LISP tools, fixed `Top Bot Straight Bar` icon (`03_S_BAR_COMBO_TB.png`), and removed legacy `Auto Calculate` panel.

---

## [3.0.2] - 2026-12-16

### 🚀 Highlights: Automatic In-App Auto-Updater with Patch Notes & PDF-Only User Manual

### Added & Improved
- **Full In-App Auto-Updater (`core/updater.py`, `engine_api/server.py`, `desktop/src/App.tsx`, `desktop/src/components/UpdateModal.tsx`)**:
  - Automatic startup and periodic release checks against GitHub Releases.
  - Floating bottom-right update notification toast & toolbar pill displaying version comparison and full **Patch Notes**.
  - Automatic background in-app installer download with real-time progress (`MB / MB` and `%`) and detached silent install + automatic app restart.
- **PDF-Only User Manual (`desktop/src/App.tsx`, `installer.iss`, `vortex_engine.spec`)**:
  - Removed the HTML/Markdown manual modal; clicking `Manual`, pressing `F1`, or opening from Settings/Command Palette launches `Vortex_PT_User_Manual.pdf` directly.

---

## [3.0.1] - 2026-12-16

### 🚀 Highlights: Larger Default App Window & Top-Right Model Loading Progress Bar

### Added & Improved
- **Larger Default Window Startup (`desktop/src-tauri/tauri.conf.json`, `desktop/src-tauri/src/lib.rs`)**:
  - Vortex PT now opens maximized by default on startup, with a larger `1600×960` centered restore size when un-maximized.
- **Top-Right Model Loading Progress Bar (`desktop/src/App.tsx`, `desktop/src/index.css`, `engine_api/server.py`)**:
  - Added a Fluent progress bar in the top-right toolbar immediately to the left of the Tendon Search bar.
  - Polls `GET /api/model/load-progress` to display live model extraction, tendon/chair processing, QA validation, and workspace build progress (`0–100%`).

---

## [3.0.0] - 2026-12-15

### 🚀 Highlights: Native Rust/Tauri Fluent Desktop Studio, GA & Loading Plan Studios, Bidirectional Model Conversion & v3.0.0 User Manual

### Added & Improved
- **Rust/Tauri Fluent Desktop Studio (`desktop/`, `engine_api/`)**:
  - Replaced legacy Tkinter UI with a native Windows 11 Mica Alt Rust/Tauri shell paired with a React + TypeScript CAD Studio and FastAPI Python sidecar (`VortexPTEngine.exe`).
  - Seamless in-place upgrade preserving `%APPDATA%\VortexPT` settings, templates, and cloud/offline licenses.
- **General Arrangement (GA) Plan & Loading Plan Studios (`core/ga_processor.py`, `core/loading_plan_processor.py`)**:
  - Dedicated GA Plan workspace with concrete/member summaries, 11 toggleable GA layers, and an interactive **GA Style & Hatches Editor**.
  - Dedicated Loading Plan workspace extracting Area (`kN/m²`), Line (`kN/m`), and Point (`kN`) loads with hatched zones, legend, and layered DWG export.
- **Bidirectional RAM Concept / ADAPT Save & Conversion (`export/ram_cpt_exporter.py`, `export/adapt_inp_exporter.py`)**:
  - Save edited tendons, profiles, and jacks back to native `.cpt` or convert between RAM Concept (`.cpt`) and ADAPT-Builder (`.inp`).
- **CAD Edit Mode, Clash Auto-Solver & Rebar v2 (`core/clash_detection.py`, `templates/KHOLY RFT DYNAMIC BLOCK V4.dwg`)**:
  - Interactive CAD Edit Mode with object snaps (`F3`), Ortho (`F8`), Undo/Redo, 3D Spatial Viewport with 1-Click Clash Auto-Resolve, and updated Kholy RFT V4 dynamic block templates.
  - 3-Tier DWG Export pipeline, 2-line Fluent schedule column toggles, Duct Grout Volume `L (m³)`, and Site Stressing Report (`.xlsx`).
- **New v3.0.0 Illustrated User Manual (`user_manual.html`, `docs/USER_MANUAL.md`, `Vortex_PT_User_Manual.pdf`)**:
  - Rebuilt 14-chapter technical manual with v3.0.0 Studio screenshots bundled in the installer and accessible via `F1` / Manual modal.

---

## [1.6.0] - 2026-12-06

### 🚀 Highlights: Unified Fluent Desktop, Settings & UX Redesign, Rebar v2 Launch & Security Hardening

### Added & Improved
- **Settings & UX Redesign (`ui/settings_registry.py`, `ui/quick_settings_drawer.py`, `ui/settings_view.py`, `ui/command_palette.py`)**:
  - **Contextual Quick Settings Drawer (`Ctrl+Shift+,`)**: Slide-over drawer accessible from the toolbar in any workspace (`Model`, `Export`, `Schedules`, `Rebar`, `3D`) showing only the settings relevant to that view with instant apply.
  - **Global `Ctrl+K` Jump-to-Setting**: All settings are indexed in the Command Palette with engineering keywords (`dimrnd`, `grout`, `cgs`, `ljack`, `kholy`); selecting any setting jumps straight to its card and highlights it.
  - **Engineering Presets & Portable Office Profiles**: Added 1-click standards (`Kholy Standard`, `ACI 318 (US / Middle East)`, `BS 8110 / Eurocode 2`), `Export Profile (.json)` / `Import Profile (.json)`, and a **Live Detailing Preview** bar.
  - **Unified Shortcuts**: Added `Ctrl+1..5` for instant page switching and `Ctrl+,` for Settings.
- **Rebar v2 / Kholy RFT Official Launch (`ui/theme.py`, `ui/rebar_view.py`, `export/dwg_direct_rebar_engine.py`)**:
  - Removed `BETA` label and enabled `Go to 2D Rebar View` and `Auto-Draw Min RFT (Alt+R)` in Command Palette.
  - Removed hardcoded developer template paths and added graceful DXF fallback when AutoCAD DWG batch mode is unavailable.
- **Engine & Test Stabilization (`core/clash_detection.py`, `ui/cad_canvas.py`, `tests/conftest.py`)**:
  - Restored `check_chair_conflicts=True` default in `check_tendon_clashes` and unified `CHAIR_BAR_DUCT_CRUSH` threshold to `40.0 mm`.
  - Fixed RAM Concept chair tick visibility at overview zoom scales (`view_scale >= 1.0`).
- **UI Consolidation & Repo Hygiene**:
  - Retired `WinUI 3` duplicate frontend, `settings_view_legacy.py`, and ~55 root scratch/log files; unified build on `vortex_pt.spec`.
- **Cloud License Admin Security (`admin/app.js`, `docs/admin/app.js`, `tools/supabase_setup.sql`)**:
  - Removed exposed `service_role` key and hardcoded PIN from client-side JS; migrated admin dashboard to Supabase Auth + strict RLS.

---

## [1.5.8] - 2026-11-23

### 🚀 Highlights: AutoCAD Engine Compatibility & Shop Drawing Detailing

### Added & Improved
- **Universal AutoCAD Discovery & Headless DWG Conversion Engine (`core/autocad_discovery.py`, `export/dwg_exporter.py`)**:
  - Dynamically scans Windows Registry (`HKLM`, `HKCU`, `WOW6432Node`) across all installed AutoCAD editions (AutoCAD 2012 through 2028+, Architecture, Civil 3D, MEP, Mechanical, LT) and secondary drives (`C:`, `D:`, `E:`).
  - Employs universal native format defaults in AutoCAD script generation, eliminating invalid option errors on older AutoCAD versions (e.g. 2013-2017) and preventing unwanted `.dxf` fallback on Windows 10.
  - Implements automatic dual-engine execution: ultra-fast headless `accoreconsole` with seamless fallback to `acad.exe` batch mode.
- **Template Blocks Synchronization & Live Customization (`core/settings.py`, `ui/settings_view.py`)**:
  - Instant synchronization of custom blocks added or modified in AutoCAD (`blocks.dwg`).
  - Isolated temporary file cloning prevents file-lock and "in-use read-only" prompt hangs when template drawings are open in the AutoCAD GUI.
  - Added "Sync Blocks" button and custom template file path selector directly in CAD Settings.
- **Slab Chair Heights Summary Table (Unified Continuous Layout)**:
  - Fixed table splitting logic to strictly honor the `split_schedules_by_rows` setting (`export/dxf_exporter.py`).
  - When splitting is disabled, generates a single continuous unified vertical table instead of multi-column tiled sub-tables.
- **Duct Grout Volume Calculation**:
  - Grout volume per tendon and overall total is displayed in Liters with cubic meters in parentheses (`X.X L (Y.YYY m³)`).
  - Calculated and totaled across CAD shop drawings, Excel schedules, and UI cutting table view with total summary row.
- **Rebar Tab UI Polish**:
  - Rebar detailing tab cleanly hidden from UI and command palette while undergoing next-generation active development.

---

## [1.5.6] - 2026-11-12

### 🚀 Highlights: 3D Tendon Clash Detection & Local-Datum Cover Verification

### Added & Improved
- **3D Duct-to-Duct Clearance Engine (`core/clash_detection.py`)**:
  - Evaluates 2D polyline crossings (`intersect_segments`) and continuous absolute CGS elevations across Latitude, Longitude, and inclined/beam tendons using dynamic duct dimensions (monostrand 13 mm, 3-strand 20 mm, 4/5-strand 22 mm, beam 85 mm) with AABB spatial pruning for fast execution on large models.
  - Classifies 3D vertical clearances into `3D_DUCT_PENETRATION` (critical when $\Delta Z_{\text{clear}} < -5\text{ mm}$) and `DUCT_CONTACT_LAYERED` (advisory when $-5\text{ mm} \le \Delta Z_{\text{clear}} < 0\text{ mm}$).
- **UI-Only Collision Points Drawing Layer (`ui/cad_canvas.py`, `ui/app.py`, `ui/warnings_dialog.py`)**:
  - Added an interactive `Collision Points` layer toggle in Drawing Layers (OFF by default to prevent canvas slowdown on heavy models, and strictly excluded from CAD/DXF exports).
  - Toggle ON to highlight critical 3D duct penetration and chair-duct proximity markers directly on the plan canvas with hover tooltips, click-to-inspect details, and `Locate Clash` viewport zooming.
- **Chair-to-Duct Proximity & Support Horse Checks**:
  - Checks intermediate chairs against crossing lower ducts using 2D perpendicular segment distance (`<= 80 mm` exclusion envelope -> `CHAIR_DUCT_PROXIMITY`) without displacing chairs on drawings.
  - Recognizes crossing high-point chairs over columns (`<= 200 mm` -> `SHARED_SUPPORT_HORSE`) as informational rather than false errors.
- **Transverse CAD Chair De-Clashing (`export/dxf_exporter.py`)**:
  - Separates parallel corridor clearance (`550 mm` / `600 mm`) from transverse crossing chair proximity (`450 mm`) for cleaner DXF text placement.
- **Concrete Cover Verification (`core/validation.py`, `core/models.py`, `core/tendon_processor.py`)**:
  - Anchors cover checks to exact local member datums (`drop panel`, `sunken slab`, `up-panel`, local `soffit_elevation_mm` / `slab_thickness_mm`) and evaluates effective profile elevation (`max(elev, ch_h)`), eliminating false cover violation alarms.

---

## [1.5.5] - 2026-11-07

### 🚀 Highlights: Dynamic Two-Live & Single-End Stressing Length Threshold Alerts

### Added & Improved
- **Configurable Stressing Length QA Validation**:
  - Two-live end and single-live end validation rules dynamically check against the user-configured setting threshold (`min_two_live_length_m`).
  - Tendons shorter than the threshold with two live ends flag an advisory warning (`TWO_LIVE_BELOW_MIN_LENGTH`) recommending single-end stressing.
  - Tendons exceeding or equal to the threshold with a single live end flag an advisory warning (`LONG_TENDON_REQUIRES_TWO_LIVE`) recommending two-live double-end stressing to prevent excessive friction loss.
  - Tendons at or above the threshold with two live ends pass cleanly as normal.
- **Dynamic Settings Binding & Real-Time Recalculation**:
  - Setting changes in **Settings $\rightarrow$ Quality Assurance $\rightarrow$ Two-Live Tendons Length Threshold** auto-commit instantly and immediately re-evaluate model QA warnings.
- **Build & Deployment Tooling**:
  - Auto-discovery for Visual Studio Git in compilation and deployment scripts.

---

## [1.5.4] - 2026-11-05

### 🚀 Highlights: CAD Table Auto-Splitting (> 20 Rows), Outward Anchor Callout Offsets & Settings Persistence

### Added & Improved
- **CAD Drawing Table Auto-Splitting (> 20 Rows)**:
  - For all schedule tables in the drawing (cutting length tables and chair summary tables), if a table contains more than 20 rows, it automatically splits into side-by-side sub-tables horizontally with clean spacing.
  - Column headers are cleanly repeated on every sub-table for complete clarity.
  - The `TOTAL` summary row is placed only at the bottom of the final sub-table.
  - Outer sheet borders and title blocks dynamically expand to encompass all sub-table columns.
- **Outward Anchor END VALUE Callout Offsets (`END VALUE` / `CL 120*`)**:
  - Relocated anchor elevation callouts (`CL 120*` / `END VALUE`) outward along the longitudinal tendon vector away from the tendon span into the slab margin.
  - Shifted left for left anchors, right for right anchors, up for top anchors, and down for bottom anchors.
  - Completely eliminates text overlap and collisions with the first/last chair dimension lines (`1300`, `600`, `1050`).
- **Persistent Settings & Template Preservation**:
  - Resolved settings rollback issue across application restarts.
  - All parameter modifications in `SettingsView` auto-commit to AppData Roaming upon entry focus loss (`<FocusOut>`) and `<Return>`.
  - Added `WM_DELETE_WINDOW` lifecycle hook in `ShopDrawingApp` to guarantee full parameter flush on window close.
  - Protected against invalid or empty entry values with safe type fallbacks so user settings never roll back to factory defaults.
- **Direct, Robust Update Endpoints**:
  - Cloud update manifest and GitHub release endpoints consistently provide direct installer URLs without 404 errors.

---

## [1.5.3] - 2026-11-05

### 🚀 Highlights: ADAPT Chair Glitch Resolution, Integrated 2-Line Header Switches & Zero-Flicker Background Updates

### Added & Improved
- **ADAPT Chair Height Glitch & Straight-Span Parabola Fix**:
  - **Flat/Straight Tendon Elevation Invariant**: Fixed straight tendon spans (`prof_type = 8`) in ADAPT models where equal high points (e.g. 200 mm on left and 200 mm on right) previously jumped to 210 mm in intermediate chairs. Intermediate chairs along flat spans remain strictly collinear at 200 mm without rounding inflation.
  - **Missing ADAPT `prof_type = 8` Handler**: Included `prof_type = 8` in span processing, preventing straight tendons from accidentally falling through into 3-point reverse parabolas.
  - **Physical Profile Upper-Bound Capping**: Enforced strict mathematical envelopes so intermediate chairs along drooping/sagging spans can NEVER exceed the adjacent support high points ($h_1$ before low sag, $c_2$ after low sag, and $\max(h_1, c_2)$ overall).
- **Integrated 2-Line Column Header with WinUI 3 Toggles (`SchedulesView`)**:
  - Aligned column toggle switches directly beneath each column name in the table header, exactly matching user UI specification.
  - Line 1 displays the bold column name (`Tendon ID`, `Strands`, `Live Anchors`, etc.); Line 2 hosts an authentic `FluentToggleSwitch` (`[ (•) On ]` / `[ ( ) Off ]`).
  - 1-click toggles anywhere on the header card or switch.
  - All columns remain 100% visible in the application table (`displaycolumns = "#all"`), while toggles cleanly determine which columns are included in CAD Shop Drawing tables and Excel exports.
  - Synchronized horizontal scrolling between the custom 2-line header and data table rows.
- **Zero-Flashing Background Auto-Updates**:
  - Fixed `FluentInfoBar.set_message()` widget recreation loop, updating labels in place without destroying children and eliminating all screen flickering during update downloads.
  - Replaced disruptive top canvas banners with quiet status bar progress while downloading, presenting the clean 1-click "Restart & Install" prompt once verified.
- **Instant Window Backdrop Theme Activation**:
  - Fixed `SettingsView` backdrop theme dropdown to immediately save and apply `mica_style` (`Mica`, `Mica Old`, `Acrylic`, `Dark Solid`) in real time across all application surfaces.

---

## [1.5.2] - 2026-11-03

### 🚀 Highlights: AutoCAD Formwork Block Grouping, WinUI 3 Column Toggles & Theme Palettes

### Added & Improved
- **AutoCAD Formwork Block Encapsulation (`STRUCTURAL_FORMWORK_PLAN`)**:
  - All background plan elements (columns + hatches, main slabs, drop panels, up panels, openings, walls, and beams) are grouped into a single AutoCAD block (`STRUCTURAL_FORMWORK_PLAN`) on the `S-FORMWORK-BLOCK` layer for both single-plan and side-by-side exports.
  - Leaves tendons, tendon chairs, chair elevation text, stressing jacks, dead ends, pan boxes, and tendon ID blocks completely loose in model space, allowing draftsmen to window-select and copy tendons effortlessly.
  - Preserves internal entity layers, colors, and AutoCAD layer freeze/thaw functionality.
  - Controllable via Settings -> Export / Drawing Detailing -> "Group Formwork in AutoCAD Block".
- **WinUI 3 Column Export Toggles (`FluentToggleSwitch`)**:
  - Dedicated modern toolbar directly above the data table with authentic Windows 11 `FluentToggleSwitch` controls (blue capsule track, dark thumb, and "On" / "Off" text) for every column.
  - All columns remain 100% visible in the application's data table (`displaycolumns = "#all"`), while toggles cleanly control whether columns appear in exported CAD shop drawings, Excel (.xlsx), and CSV files.
  - Interactive table column headers and toggle cards allow instant 1-click toggling.
- **Window Backdrop Themes & Distinct Dark Palettes**:
  - Cleaned up backdrop theme dropdown options to exact, clean names: `Mica`, `Mica Old`, `Acrylic`, `Dark Solid`.
  - Implemented real theme palettes (`THEME_PALETTES`) with distinctive dark tints (`#20232A` for Mica, `#18191B` for Mica Old, `#1A202C` for Acrylic, `#121212` for Dark Solid) that visually update all frames and toolbars immediately upon selection.
- **Pure White Minimalist Vector Icons**:
  - Redesigned custom icons (`live_anchor.svg`, `dead_anchor.svg`, `pan_box.svg`) into clean, high-contrast monochrome white silhouettes matching the Fluent dark UI theme.
- **Zero-Flashing In-App Updates & Compatibility Download URLs**:
  - Throttled updater progress notification callbacks (>= 0.35s) and eliminated repacking loops during background download.
  - Added dual release asset links (both `VortexPT-Setup-...` and `VortexPT Setup...`) to prevent 404 errors regardless of URL format.

---

## [1.5.1] - 2026-11-03

### 🚀 Highlights: Table Export Customizer, Custom Vector Icons & Silent Updates

### Added & Improved
- **Table Export Filtering Synchronization**:
  - Turning OFF columns in the UI table screen cleanly excludes those columns from CAD Shop Drawing cutting schedule tables (.dxf / .dwg) and Excel export sheets (.xlsx).
  - Toggled column states are persisted across user sessions and synchronized directly with export engines.
- **Column Switch Controls & Interactive Headers**:
  - Column headers display live toggle status (`[● ON]` / `[○ OFF]`) with direct click-to-toggle capability.
  - Dedicated modern switch buttons beneath the table allow 1-click toggling, "All ON", and "Invert" operations.
- **Custom Vector Icons for Anchors & Pan Boxes**:
  - Distinct high-DPI vector icons and SVGs for Live Stressing Anchors, Dead End Anchors, and Pan Box Pocket Formers across settings cards and inspector panel.
- **Zero-Click Silent Auto-Update**:
  - Updates now install seamlessly in-place without installer setup wizard pages (`Next -> Next -> Finish`).
  - Runs `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /CLOSEAPPLICATIONS` via hidden background process that updates files and restarts `VortexPT.exe` in under 2 seconds.
- **3-Strand & 5-Strand Column Split in Chair Summary Tables**:
  - Both Live End and Dead End chair tables in CAD DXF drawings, Excel takeoff sheets, and UI tables now include dedicated `3-Strand (Pcs)` and `5-Strand (Pcs)` columns, accommodating physically wider 5-strand chairs.

---

## [1.5.0] - 2026-11-02

### 🚀 Highlights: Automatic In-App/Background Updater & Tables Tab Crash Fix

### Added & Improved
- **Automatic Background & In-App Updates**:
  - Automatically checks for new releases on startup and user command with CDN cache-busting timestamping.
  - Downloads the setup installer automatically in the background with real-time download speed and progress reporting.
  - Provides a single-click `🚀 Restart & Install` button that runs the installer and restarts smoothly without requiring manual browser downloads.
- **Schedules & Tables Screen Crash Fix**:
  - Resolved `_tkinter.TclError: Invalid column index` crash when opening structural models and switching between tabs in the Schedules & Takeoff view.
  - Safely coordinates `displaycolumns` across dynamic schedule table configurations.

---

## [1.4.9] - 2026-11-02

### 🚀 Highlights: Table Customization, Single-Side Tendon ID & Chair Table Separation

### Added & Improved
- **Table Export Customization (Column Toggles)**:
  - Added interactive toggle buttons beneath each column in the Schedules & Tables screen.
  - When open (checked), columns are actively displayed and exported to Excel (.xlsx) and CSV (.csv).
  - When closed (unchecked), columns are hidden from display and cleanly omitted from export files.
  - User column visibility selections are persisted per schedule tab across application sessions.
  - Includes batch "Select All" and "Invert" buttons.
- **Single-Side Tendon ID Block Placement**:
  - Tendon ID bubbles (`Vortex-BT-ID` / `BLOQUE1`) are placed on exactly one side of each tendon.
  - Left end for horizontal / Latitude tendons (smaller X coordinate) and Above end for vertical / Longitude tendons (larger Y coordinate).
  - Can be at either Live end or Dead end, oriented along tendon inclination.
  - Opposite live ends preserve stressing wedge casting and elongation annotations without duplicating the ID bubble.
- **Separate 3-Strand & 5-Strand Dead-End Chairs (Optional)**:
  - Added optional setting to split dead-end chairs into distinct summary tables:
    - `DEAD END CHAIRS (3-STRAND) SUMMARY TABLE`
    - `DEAD END CHAIRS (5-STRAND) SUMMARY TABLE`
  - Integrated across CAD DXF/DWG shop drawings, Excel takeoff exports, and the UI tables screen.

---

## [1.4.8] - 2026-10-31

### 🚀 Highlights: Edge Beam Anchor Hotfix (`b_toc`), Horizontal Category Navigation, Small-Screen Responsive Layout & WinUI 3 Dark Mode

### Fixed & Improved
- **Edge Beam Anchor Extraction (`b_toc`)**: Resolved `NameError: name 'b_toc' is not defined` when extracting RAM Concept models containing tendons with anchors placed in exterior edge beams protruding outside slab polygons.
- **Top Category Navigation Rail**: Replaced nested inner sidebar with sleek horizontal category segmented pills across Chairs, Strands, CAD Blocks, Schedules, QA, and System.
- **Small-Screen Responsive Layout**: Reclaimed 248px horizontal width and enabled adaptive text wrapping so numeric inputs are never cut off.
- **Windows 11 HDR Support**: Authentic WinUI 3 dark mode backdrop under HDR displays.

---

## [1.4.5] - 2026-10-31

### 🚀 Highlights: Directional Plan Layers, Vortex-BT-ID Default Block & 64-Bit Clean Upgrades

### Added & Improved
- **64-Bit Program Files Installation**:
  - Configured Inno Setup 64-bit architecture (`ArchitecturesAllowed=x64compatible`, `ArchitecturesInstallIn64BitMode=x64compatible`) installing directly to `C:\Program Files\Vortex PT`, avoiding unnecessary 32-bit administrator permission prompts.
- **Automated Silent Upgrade Uninstallation**:
  - Installer automatically checks registry (`HKLM64`, `HKLM32`, `HKCU`) for prior versions and uninstalls them silently before writing new binaries.
  - Persistent user settings (`%APPDATA%/VortexPT/settings.json`) and customized block drawings (`%APPDATA%/VortexPT/templates/blocks.dwg`) remain preserved.
  - Factory template restores in Settings seamlessly pull updated default blocks from the new release into user templates.
- **Directional CAD Export Layers (Plan X vs Plan Y)**:
  - Export CAD drawings with dedicated `*-X` (Latitude) and `*-Y` (Longitude) layers for chairs, control points, dimensions, tags, jacks, and dead ends:
    - Control Points: `S-PT-CHAIRS-HIGH-X` and `S-PT-CHAIRS-HIGH-Y` (Color 3, green)
    - Intermediate Chairs: `S-PT-CHAIRS-INT-X` and `S-PT-CHAIRS-INT-Y` (Color 30, orange)
    - Chair Remainder Dimensions: `S-DIM-CHAIRS-X` and `S-DIM-CHAIRS-Y` (Color 4, cyan)
    - Spacing Dimensions: `S-DIM-SPACING-X` and `S-DIM-SPACING-Y` (Color 4, cyan)
    - Tendon Tags & ID Blocks: `S-PT-TAGS-X` and `S-PT-TAGS-Y` (Color 1, red)
    - Stressing Jacks: `S-PT-JACKS-X` and `S-PT-JACKS-Y` (Color 2, yellow)
    - Dead Ends: `S-PT-DEAD-ENDS-X` and `S-PT-DEAD-ENDS-Y` (Color 1, red)
- **New Default Tendon ID Block 'Vortex-BT-ID'**:
  - Updated default tendon ID bubble block to `Vortex-BT-ID` and `Vortex-BT-ID_L` with automated template synchronization and backward compatibility.
- **Clean Title Bar**:
  - Removed redundant version number from the main window title bar for a modern, distraction-free interface.

---

## [1.4.4] - 2026-10-27

### 🚀 Highlights: Drop Panel & Beam Formwork Governance & Intersecting Beam Anchor Alignment

### Added & Improved
- **Drop Panel Formwork Governance**:
  - In RAM Concept, standard beams (`mesh_as_slab=False`) do not participate in 2D slab meshing priorities; the deeper soffit (drop panel formwork) governs formwork and tendon chairs (e.g. Tendon Y-44 high chairs in a 1000mm drop panel with a 700mm beam calculate profile 937mm, high chair 930mm).
  - If `mesh_as_slab=True`, mesh priorities are compared first.
- **Intersecting Beams Anchor Alignment**:
  - When multiple beams intersect at an anchor (e.g. longitudinal 2500x700 beam and transverse 300x900 edge beam), the tendon rests on the longitudinal beam that the tendon actually runs inside (|Δθ| <= 35°), rather than the transverse beam.
  - Anchor callout and chair height are correctly measured from the longitudinal beam formwork (e.g. Tendon X-149: top cover `CL 75*`, bottom chair 625mm in 700mm beam, rather than 825mm).
- **Accurate Anchor Top & Bottom Covers**:
  - Fixed negative top cover clamping bug where tendon anchors in drop panels or beams were incorrectly clamped to `CL 15*`. Cable at Z = -175mm in 1000mm drop panel now outputs exact top cover `CL 175*` and chair height 825mm.
- **ProfileViewer Beam Alignment & Analytical Parabola Continuity**:
  - ProfileViewer cross-section sampling now prioritizes longitudinal beams aligned with the tendon tangent, preventing perpendicular edge beams from overriding longitudinal band beams in the cross-section view.
  - Fixed dense analytical parabola generation (`dense_profile_pts`) so tendon profile curves ascending from anchors towards high points (e.g. Tendon X-113) use the true absolute CGS world coordinates, eliminating inverted curvature and TOC clamping artifacts.

---

## [1.4.3] - 2026-10-26

### 🚀 Highlights: Directional Elongation & Material Takeoffs, Slab Rate Controls & Chair Summary CAD Toggle

### Added & Improved
- **Directional Subtotals Beneath Elongation & Cutting Length Tables**:
  - Beneath every directional Cutting Length / Elongation table (for X / Latitude and Y / Longitude), full directional takeoffs are rendered in both CAD and Excel.
  - Directional totals include:
    - **Total Number of Strands** in that direction (`TOTAL NO. OF STRANDS (LATITUDE / LONGITUDE)`)
    - **Total Number of Anchors** in that direction (`TOTAL NO. OF ANCHORS (LATITUDE / LONGITUDE)`)
    - **Total Number of Wedges** in that direction (`TOTAL NO. OF WEDGES (LATITUDE / LONGITUDE)`)
    - **Total Strands Weight & Duct Lengths** (20x50 and 20x70) for that direction
  - In CAD, embedded directly beneath the respective directional schedule table with matching grid styling.
  - In Excel, populated on the dedicated Latitude and Longitude sheets beneath the table `TOTAL` row.
- **Combined Grand Totals (Longitude & Latitude All Together)**:
  - In CAD: Automatically places a unified `COMBINED TOTALS (LONGITUDE & LATITUDE ALL TOGETHER)` block beneath both tables summarizing all tendon runs, strands, anchors, wedges, duct lengths, and total strand weight across the entire project.
  - In Excel: Added to each directional sheet and rendered as a comprehensive `DIRECTIONAL SUMMARY COMPARISON (LATITUDE vs LONGITUDE vs ALL)` matrix on the combined schedule sheet.
- **Optional Slab Area, PT & Tendon Rates Export**:
  - Added `include_slab_area_and_rates` setting (`core/settings.py`, `config/settings.json`).
  - Added WinUI 3 toggle switch to both the CAD Export Dialog (`ui/export_dialog.py`), the Modern Export View (`ui/export_view.py`), and Settings Dialog / View (`ui/settings_dialog.py`, `ui/settings_view.py`).
  - When disabled, slab area, PT rate (kg/m²), tendon rates (m²/kg and m²/ton), and the slab schedule table are cleanly omitted from both CAD takeoff blocks and Excel workbooks.
- **Optional CAD Chair Summary Table Toggle**:
  - Added `include_chair_summary_table` setting (`core/settings.py`, `config/settings.json`).
  - Added toggle switch to CAD Export Dialog, Modern Export View, and Settings Dialog / View.
  - When disabled, the embedded Slab Chairs, Live End Chairs, and Dead End Chairs summary tables are omitted from the CAD shop drawing layout while preserving all other drawing entities.

---

## [1.4.2] - 2026-10-21

### 🚀 Highlights: Above-Indicator Chair Text Layout & Auto-Clash Resolution

### Added & Improved
- **Precision Above-Indicator Chair Text Layout**:
  - Implemented custom chair text placement rules for both orthogonal and angled tendons.
  - **Longitude Tendons**: Horizontal tick mark perpendicular to tendon, elevation text strictly at 0° rotation placed directly above the indicator (+Y) with a 50 mm offset.
  - **Latitude Tendons**: Vertical tick mark perpendicular to tendon, elevation text rotated 90° along the tendon, offset strictly to the left of the indicator (-X) by 50 mm, keeping text cleanly within its corridor and preventing overlaps in dense tendon bands.
- **Intelligent Chair Clash Detection**:
  - In 'Beside' placement mode, chair text automatically promotes to the above-indicator layout only when interference occurs with adjacent cables (spacing $\le 550\text{ mm}$) or neighboring chairs (proximity $\le 600\text{ mm}$), while preserving clean 'Beside' placement everywhere else.
- **Continuous Interior Tendon Spacing Dimensions**:
  - Fixed subgroup boundary condition ensuring full collinear dimension chains across interior tendon corridors in DXF export.
- **Dynamic Tendon ID Custom Attribute Height Support**:
  - Properly applies custom tendon ID text heights to block attributes in exported drawings.

---

## [1.4.1] - 2026-10-20

### 🚀 Highlights: Unified ADAPT Import, Export Elongation Persistence & Dynamic Block ID Scaling

### Added & Improved
- **Unified Top-Bar ADAPT Report Import**:
  - Consolidated ADAPT report importing into a single action beside Fast CAD Export in the top command bar.
  - A single upload simultaneously refreshes the 2D CAD plan, profile elevation viewer, inspector properties panel, schedule tables, and export datasets.
  - Removed duplicate import button from schedule table screen.
- **Full Export Elongation Persistence**:
  - Fixed export issue where exported AutoCAD drawings (DWG/DXF) and tables reverted to theoretical values instead of preserving imported ADAPT elongations.
  - Both CAD drawings and takeoff schedules strictly retain imported ADAPT values.
- **Dynamic Tendon ID Block Scaling**:
  - Removed manual text height override from Settings.
  - Tendon ID bubble blocks (`BLOQUE1`) take attribute text heights directly from the template DWG definition or scale naturally with bubble ID size (`tag_bubble_radius_mm`).

---

## [1.4.0] - 2026-10-16

### 🚀 Highlights: Beam Exit Transition Chairs, High-Speed Model Caching & Full User Manual Redesign

### Added & Improved
- **Beam Exit Transition Chairs**:
  - Fixed chair elevations immediately beyond beam boundaries to reference slab soffit formwork (e.g. 150mm chair in 280mm slab).
  - Profile viewer cross-section dots sit precisely on the cable trajectory.
- **Ultra-Fast Model Caching**:
  - Persistent SHA-256 disk cache loads models in 0.05s instead of 35s.
- **CAD Canvas 60 FPS Performance**:
  - Precomputed anchor jog map and viewport spatial culling for chairs eliminate all pan/zoom lag.
- **Windows Taskbar Restore Fix**:
  - Eliminated taskbar restore freeze when minimizing modal dialogs.
- **Redesigned User Manual (v1.4)**:
  - Clean executive PDF manual with WhatsApp direct support (+20 155 222 8306) and detailed customization guides.

---

## [1.3.5] - 2026-10-13

### 🚀 Highlights: Hybrid Formwork Datum Coherence & Interface Node Precision

### Added & Improved
- **Hybrid Tendon Interface Node Datum Coherence**:
  - Eliminated formwork datum elevation mismatches at transition nodes between slab spans and interior deep beams (e.g. Tendon `Y-54` in `LEVEL 04.cpt`).
  - Interface nodes between slab and beam spans dynamically synchronize their reference soffit datum (`sof_node`) with the local formwork used for profile height calculations.
  - Profile curves remain 100% continuous strictly within concrete (`Z <= 0.0mm`) without artificial elevation spikes above top of slab.
  - Restored true field chair heights in adjacent slab spans (`250, 260, 270, 290`) and interior deep beams (`340, 220, 140, 90`).
- **Anchor Soffit Datum Synchronization**:
  - Aligned anchor control point soffit elevations with their exact RAM Concept node definitions, ensuring full geometric harmony with thickened slab and drop panel priorities.
- **Multi-Model Regression Testing & Quality Assurance**:
  - Verified 100% test pass rate across 176 automated test suites and multi-story tower models (`LEVEL 04.cpt`, `5TH-FL.cpt`, `09-KHI-1107-33TH-34TH-FL.cpt`, `01-KHI-PODUIM FL.cpt`).

---

## [1.3.4] - 2026-10-13

### 🚀 Highlights: Anchor Slab Datum & Priorities, Local Span-by-Span Formwork, and AutoCAD Template Block Preservation

### Added & Improved
- **Anchor Slab Datum & RAM Concept Slab Priorities**:
  - Anchors located within overlapping slabs or drop panels strictly respect RAM Concept slab priorities and node soffit elevations.
  - Eliminated erroneous distant span probing that picked up adjacent typical slabs over the anchor's actual thickened slab or drop panel (e.g. Tendon `Y-8` dead end anchor in a 400mm thickened slab with 200mm elevation now outputs `CL 200*` top cover and `CL 200` chair height rather than `CL 20*`).
  - Added node soffit verification matching RAM Concept's exact internal anchor soffit elevation (`soffit_mm`).
- **Local Span-by-Span Formwork (Hybrid Tendons)**:
  - Transitioned from global tendon-level classification to local span-by-span / segment resolution.
  - Tendons traversing both flat slab spans and interior deep beams dynamically adapt their formwork datum per span (`is_station_beam_tendon` and `is_node_beam_tendon`).
  - Deep beam sections accurately take the beam soffit as formwork datum, while slab segments strictly preserve the slab soffit.
- **Template DWG/DXF Block Preservation & Auto-Sync**:
  - Fixed user template seeding in `%APPDATA%\VortexPT\templates`: custom blocks and dimension styles added by users in AutoCAD to `blocks.dwg` are never overwritten by factory defaults on application restart.
  - Added background AutoCAD `accoreconsole` synchronization (`sync_template_dwg_to_dxf`) to automatically convert modified `blocks.dwg` to `blocks.dxf`.
  - App block and dimension pickers instantly recognize and display user-defined blocks and dimstyles directly from AutoCAD drawings.

---

## [1.3.3] - 2026-10-13

### 🚀 Highlights: Column-Beam Framing Corridor Precision & Slab Tendon Soffit Integrity

### Added & Improved
- **Column-Beam Framing Corridor Precision**:
  - Enforced transverse beam corridor filtering when checking whether framing beams extend into column boundaries. A framing beam extends to the column center strictly within its physical beam width corridor (`perp_dist <= half_width + 0.05m`).
  - Tendons crossing large columns lateral to narrow framing beams (e.g. Tendon `Y-53` in `5TH-FL.cpt`) now strictly preserve the slab formwork datum (275mm slab, soffit -275mm) rather than adopting a distant 200mm framing beam's soffit (-800mm).
  - Completely resolved false high profile spikes (e.g. 700mm / 735mm instead of 210mm) and eliminated false minimum cover violation alerts.
- **Slab Tendon Formwork Integrity**:
  - Maintained slab formwork soffit precedence for slab tendons crossing transverse downstand beams, preventing spurious plunging into beam stems while retaining true beam depths for dedicated beam tendons.

---

## [1.2.0] - 2026-10-04

### 🚀 Highlights: Flat Support & Transverse Beam Profile Fidelity, Elimination of Low Chairs Between High Supports

### Added & Improved
- **Flat Profile & Transverse Beam Transition Fidelity**:
  - Fixed a critical profiling bug in `eval_at_station` where tendon segments with linear raw RAM Concept elevations (such as straight horizontal tendon segments crossing transverse beams or support bands) were erroneously forced through a curved reverse parabola (`calc_reverse_parabola`).
  - Added detection of linear elevation progressions and identical global vertical coordinates (`abs(z1 - z2) < 2.0mm`), ensuring straight and flat horizontal tendon runs maintain a constant horizontal elevation across the entire span.
- **Elimination of Low Sag Chairs Between High Points**:
  - Fixed an issue where tendons crossing transverse beams (e.g. Tendons X-95 and X-97) generated intermediate chairs of `40mm` and `140mm` dipping far below the low point between two adjacent high points ($H=157\text{mm}$).
  - Guaranteed that intermediate chairs in flat high support spans maintain their full high chair height ($\approx 155\text{mm}$), ensuring complete consistency across all parallel tendons (e.g. matching Tendons X-94 and X-96).
- **Regression Suite Expansion**:
  - Added comprehensive test coverage in `tests/test_v120_flat_support_beam_crossing.py` verifying that flat tendon spans crossing transverse beams into slabs never dip or produce false low chairs.

---

## [1.1.9] - 2026-10-04

### 🚀 Highlights: Reverse Parabola Stepping Fix & Monotonic Intermediate Chair Bounding

### Added & Improved
- **Reverse Parabola Intermediate Chair Stepping**:
  - Eliminated a double-deduction datum conversion bug during intermediate chair stepping between an edge beam anchor and the span low point.
  - Calculated common datum stepping elevations directly using control point profile elevations (`pe_a` and `pe_b`), preventing reverse parabola stepping from collapsing to 0.0mm and ensuring intermediate chairs smoothly transition along a true reverse parabola.
- **Edge Beam Connecting Slab Resolution**:
  - Enhanced `get_anchor_slab_geom` to probe along the tendon corridor into the span (up to 1.5m) and match the beam's top-of-concrete (TOC), ensuring slab tendon anchors at perimeter/step beams reliably select the connecting floor slab rather than adjacent drop or sunken slab areas.
- **Strict Low Point Chair Bounding**:
  - Enforced a structural lower bound guaranteeing that intermediate chairs on descending spans to a low point (or ascending spans from a low point) can never dip below the span low point chair height.

---

## [1.1.8] - 2026-10-04

### 🚀 Highlights: Dead End & Anchor Formwork Soffit Normalization & Vertical Midpoint Fix

### Added & Improved
- **Dead End & Anchor Soffit Formwork Normalization**:
  - Fixed an issue where slab tendon anchors near perimeter edge beams inherited raw beam-soffit-relative profile elevations (e.g. 300mm in a 450mm beam) while being plotted against the slab soffit (-300mm), erroneously placing the anchor at the very top of the concrete slab (+0.000).
  - Explicitly mapped slab tendon anchor profile elevations (`profile_elevation_mm`) and chair heights (`chair_height_mm`) to the slab formwork datum ("like the beam is not here"), ensuring an anchor with `CL=150` in a 300mm slab is rendered at the exact vertical center of the slab (150mm from soffit, 150mm from TOC).
- **Coordinate Space Synchronization in Profile Viewer**:
  - Corrected elevation transformation in `get_cp_cgs_and_soffit` so that all concrete soffit references and beam soffits are strictly normalized relative to the tendon's local reference TOC (`ref_toc`), preventing +150mm coordinate shifts in raised slabs and split-level models.
  - Spliced anchor point hardware badges (`DEAD END` / `PAN BOX` / `LIVE JACK`) directly to `get_cp_cgs_and_soffit` output so badges perfectly track the anchor circle.
- **Continuous Parabolic Profiling**:
  - Ensured that the profile curve starts smoothly from the mid-depth anchor elevation and smoothly cascades down to intermediate chairs (135mm, 100mm, etc.) without vertical kinks or plunges.

---

## [1.1.7] - 2026-10-04

### 🚀 Highlights: Bulletproof RAM Concept Process Launcher & Headless/GUI Fallback

### Added & Improved
- **Bulletproof RAM Concept Process Launcher**:
  - Environment sanitization: Stripped PyInstaller runtime leakage (`PYTHONPATH`, `PYTHONHOME`, `_MEIPASS2`, and `_internal` DLL paths) and configured `NO_PROXY` exemptions for local server communication.
  - Standard handle isolation: Explicitly supplied `stdin=subprocess.DEVNULL` to avoid low-level C runtime initialization failures in windowed GUI environments.
  - Explicit working directory: Guaranteed `Concept.exe` starts with its own folder as `cwd` to ensure proper loading of Qt configs, translation files, and licensing libraries.
- **Responsive Process Polling & Diagnostic Reporting**:
  - Replaced Bentley's default non-blocking pipe loop with a robust, thread-safe queue reader matching string EOF sentinels.
  - Active process polling: Immediately catches process exits and captures stderr output instead of hanging for 120 seconds.
- **Headless to GUI Server Automatic Fallback**:
  - Transparently attempts headless `-apiServer` mode first; if headless licensing credentials fail or the service exits, automatically retries in `-apiServerWithGui` mode to leverage the user's active desktop Bentley session.
- **Clean Process Termination & Cleanup**:
  - Multi-process registry tracks all spawned Concept processes and terminates them cleanly upon model extraction completion or app exit.
- **Shortcut WorkingDir Targeting**:
  - Added explicit `WorkingDir: "{app}"` to Inno Setup shortcuts so the application always launches with its installation folder as the working directory.

---

## [1.1.6] - 2026-10-03

### 🚀 Highlights: RAM Concept Engine Extraction Robustness, 2/3 : 1/3 Viewport Split, File-Lock Recovery

### Added & Improved
- **RAM Concept Model Extraction Robustness**:
  - Isolated extractor lifecycle: Each model load initializes a fresh, clean `ConceptExtractor` instance rather than sharing a mutable singleton.
  - Locked-File Snapshot Recovery: Added transparent fallback to create a temporary snapshot copy when the selected `.cpt` model is already open and locked by RAM Concept GUI, preventing "Sharing violation / File in use" extraction failures.
  - Engine Startup Timeout Headroom: Increased headless `Concept.start_concept` timeout from 60s to 120s to ensure reliable initialization during Bentley licensing checks and heavy model loading.
  - Safe Session Cleanup: Restored original HTTP session hooks in `finally:` block and explicitly closed connection pools to avoid Windows socket exhaustion and stale connection reuse.
- **Default 2/3 Drawing Space : 1/3 Section Area Viewport Layout**:
  - Configured center paned window to allocate 2/3 of vertical space to CAD canvas / drawing area and 1/3 to the tendon profile viewer / cross-section dock.
  - Responsive layout preservation on window maximize and resize events unless manually adjusted by the user.
- **Diagnostic Error Reporting**:
  - Automatically captures and logs full extraction tracebacks to `model_extraction_error.log` in the application root directory for immediate diagnostic visibility.
  - Updated user-facing error dialogs to reference the diagnostic log file.

---

## [1.1.4] - 2026-10-02

### 🚀 Highlights: Precision Control Point Alignment, Continuous Slab Step Datums, Elimination of Phantom Double Control Points

### Added & Improved
- **Continuous Baseline Reference Datum Across Slab Steps**:
  - Replaced discontinuous individual slab polygon soffit subtraction in `ConceptExtractor` with a continuous baseline reference datum transitioning linearly between segment endpoints.
  - Eliminated artificial elevation spikes across slab depressions and steps, preventing false crest detection and distorted curve geometry.
- **Node Extremum and High/Low Classification Precision**:
  - Implemented direct neighbor extremum evaluation for tendon nodes, ensuring authentic crests (e.g. intermediate high point at 135 mm over slab steps) are strictly classified as HIGH points (`chair = 128 mm`) rather than misclassified as low points (`122 mm`).
- **Guarded Internal Crest and Sag Detection**:
  - Protected monotonic sloping spans connecting high to low nodes (or low to high nodes) from triggering phantom internal control points (e.g. 203/230 mm), guaranteeing that control points are strictly anchored to authentic design nodes.
- **Anchor Beam Top Cover & Slab Formwork Chair Deduction**:
  - Automatically identifies anchors terminating in edge beams with RAM elevations measured from beam soffits (e.g. 745 mm in 800 mm beam). Calculates exact top cover from the beam surface ($800 - 745 = 55\text{ mm} \implies \mathbf{CL\ 55^*}$), eliminating clamped `CL 0*` and negative `CL -55*` callouts.
  - Automatically deducts the beam drop ($\text{beam\_depth} - \text{slab\_th}$) for slab chairs on the drawing, allowing intermediate chair stepping to remain strictly in the normal slab range (40 mm – 245 mm) and eliminating spurious $595\text{ mm}$ and $345\text{ mm}$ chairs.
- **Transverse Beam Crossing Profile Fidelity in Profile Viewer**:
  - Slab tendons crossing over transverse deep beams (e.g. $400\times 1200$) preserve their continuous slab formwork datum rather than adding slab chair heights to deep beam soffits, eliminating 1-meter rollercoaster dips into beam stems.
  - End anchor beam cross sections are accurately detected and rendered in the 2D cut.

---

## [1.1.3] - 2026-10-02

### 🚀 Highlights: Precision Beam Transverse Containment, ADAPT Drop Panel Prioritization & Seamless Cross Sections, Straight Tendon Constant Cover Fidelity

### Added & Improved
- **Strict Transverse Beam Containment**:
  - Enforced exact rectangular containment transversely in `BeamModel.contains_point` with zero tolerance dilation (`max(0.0, tolerance_m)`).
  - Tendons and control points running adjacent or parallel to beam faces are strictly preserved in their slab formwork context, eliminating false containment that previously caused profiles to plunge into beam stems, violate cover, and corrupt tendon arc lengths.
- **ADAPT-Builder Drop Panel Prioritization & Geometry Continuity**:
  - `ConceptModelData.get_cross_section_at` prioritizes drop panels over up-panels regardless of base slab offset, ensuring drop panels on split-levels or sunken floors are accurately classified as `DROP` and rendered with their full drop depth.
  - Profile Viewer region transition logic detects thickness, elevation, and label changes, rendering separate, distinct badges (`SUNKEN SLAB`, `SLAB`, `DROP`) rather than merging drop panels into adjacent slabs.
  - End cantilever spans (e.g. Tendon Y-19 Span 3) and live jack anchors (e.g. 200 mm) remain cleanly contained within drop panels (e.g. `DROP T=400`) all the way to the slab edge.
- **ADAPT Straight Tendon Profile Fidelity**:
  - Straight spans with equal top covers (`cov1 == cov_end`) maintain constant top cover relative to local slab surfaces across floor steps, providing constant chair heights in flat floor zones (e.g. `165 mm` in 230 mm slabs) matching ADAPT design models and CAD shop drawings.
- **Dual Control Point Annotations in Profile Viewer**:
  - Profile Viewer displays physical fabrication chair heights at tendon support circles alongside top cover annotations above TOC, matching CAD callouts and fabrication schedules.

---

## [1.1.2] - 2026-10-02

### 🚀 Highlights: Exact Rectangular Beam Boundaries, Elimination of Spurious Intermediate Peaks, Preserved 3D Tendon Profile Fidelity

### Added & Improved
- **Exact Rectangular Beam Geometric Containment**:
  - Eliminated transverse dilation tolerances (`tolerance_m = 0.10` and `0.30`) and semicircular capsule end-caps in `BeamModel.contains_point`.
  - Tendon control points located immediately beside beam boundaries (e.g. at $X = 50.669\text{ m}$ [elevation 175], $X = 57.810\text{ m}$ [elevation 225], and $X = 60.459\text{ m}$ [elevation 215]) strictly reference floor slab formwork datums rather than plunging down into deep beam stems.
  - Profile Viewer cross-section rendering terminates beam hatches strictly at the physical concrete face, ensuring top concrete cover is preserved and eliminating artificial downward dips.
- **Elimination of Spurious Internal Crest Peaks**:
  - Prevented intermediate segment elevation spikes from generating false internal crest points (e.g. `196`) that previously replaced authentic design control points (`215`).
  - Monotonic and reverse parabolic tendon paths approaching end anchors preserve authentic design nodes (`CL 150*`, `215`, `225`), ensuring true 3D cable integration, pristine fabrication chair schedules, and accurate CAD shop drawing plan annotations.

---

## [1.1.1] - 2026-10-02

### 🚀 Highlights: Stressing Jack Tail Elongation Deduction ($L_{\text{jack}}$), ASTM A416 Strand Calibration

### Added & Improved
- **Stressing Jack Internal Tail Elongation Deduction ($L_{\text{jack}}$)**:
  - Added engineering option in calculation settings (`enable_jack_elongation_deduction`) to deduct elastic elongation inside the stressing jack tail from recorded gross elongation:
    $$\Delta L_{\text{jack}} = \frac{P_{\text{target}} \cdot L_{\text{jack}}}{A_p \cdot E_p}$$
  - Calibrated for ASTM A416 Grade 270 strands:
    - Standard 12.7 mm (0.5"): $A_p = 98.7\text{ mm}^2$, $E_p = 195{,}000\text{ MPa}$, $f_{pu} = 1860\text{ MPa}$ ($P_{pu} = 183.6\text{ kN}$).
      - At 75% load ($137.7\text{ kN}$): 7.16 mm (7.2 mm) per 1.0 m jack tail.
      - At 80% load ($146.9\text{ kN}$): 7.63 mm (7.6 mm) per 1.0 m jack tail.
    - Standard 15.2 mm (0.6"): $A_p = 140.0\text{ mm}^2$, $E_p = 195{,}000\text{ MPa}$, $f_{pu} = 1860\text{ MPa}$ ($P_{pu} = 260.4\text{ kN}$).
  - Fully adjustable jack tail length $L_{\text{jack}}$ (default 1.00 m, common ranges 0.80 m – 1.20 m).
  - Automatically applied per live stressing end (1 deduction for single-end stressing, 2 deductions for double-end stressing, 0 for dead ends).
  - Populates both gross and net elongation fields across tendons, schedules, CSV exports, UI tables, and CAD general notes (Note 6).

---

## [1.1.0] - 2026-10-01

### 🚀 Highlights: RAM Concept Profile Fidelity, Edge Beam Anchor Formwork Separation, ADAPT Cantilever Profile Resolution

### Added & Improved
- **RAM Concept Profile Fidelity**:
  - In RAM Concept models, native profile elevations and reverse parabolas retain their exact values (e.g. 230 mm high points, 300 mm cantilever/anchor elevations) without intermediate shifts or clamping.
  - Sourced true local soffit coordinates along segments directly rather than linear ramp interpolation between dissimilar node soffits (e.g., beam -300 mm vs slab -150 mm).
  - Profile Viewer displays exact design control points (`CL=300`, `H=230`, `L=45`) and smooth curvature matching RAM Concept without dips or kinks.
- **Edge Beam Formwork Deduction Separation**:
  - When an anchor terminates inside a deep edge beam (e.g. 450 mm beam on 300 mm slab), the 150 mm formwork drop deduction is applied exclusively to the drawing plan text callout (`CL 150*`) and fabrication chair tables.
  - The cross-section curve and profile elevation remain strictly at 300 mm structural profile height.
- **ADAPT-Builder Cantilever Profile Resolution**:
  - Fixed cantilever profile inflection detection (cantilever down vs cantilever up) to preserve smooth downward tendon profiles to end anchors.

---

## [1.0.9] - 2026-09-30

### 🚀 Highlights: RAM Concept Beam Deduction for Slab Tendons, ADAPT Bottom Chair Height Fidelity, Control Point Rounding Integrity

### Added & Improved
- **RAM Concept Beam Deductions for Slab Tendons**:
  - For slab tendons spanning across floor slabs, chairs strictly stand on slab or drop panel formwork, never inside the beam stem.
  - Profile points in or near beam corridors are referenced to the slab soffit ("like the beam is not here").
  - When profile elevation in RAM Concept exceeds slab/drop thickness because it was referenced to a deeper beam soffit, the program automatically deducts $(D_{\text{beam}} - T_{\text{slab/drop}})$. On Tendon X-37 in `1ST-FL.cpt`, profile elevation correctly yields 175 mm (with 168 mm high chair) instead of false 1145 mm / 745 mm beam readings.
- **ADAPT-Builder Bottom Chair Height Fidelity**:
  - In tables, schedules, takeoff, and profile viewer, end anchor chair heights are strictly taken as-is from ADAPT (100 mm on X-36), while top cover asterisk callouts (`CL 200*`) are preserved for CAD drawing plan when top datum is selected.
- **Structural Control Point Rounding Integrity**:
  - Increment rounding (`round_chair_increment_mm`) is strictly restricted to intermediate spacing chairs; anchors, high crests, and low sags remain exact structural elevations.

---

## [1.0.8] - 2026-09-30

### 🚀 Highlights: Exact Net Floor Slab Area Union, ADAPT Soffit Endpoint Chair Heights, Collinear Aligned Interior Tendon Spacing Dimensions

### Added & Improved
- **Exact Geometric Net Floor Slab Area (ADAPT & RAM Concept)**:
  - Implemented exact multi-polygon boolean union (`shapely.ops.unary_union`) across all floor slabs with opening hole subtractions.
  - Resolves double-counting of sunken slabs, up-panels, and drop panels (e.g. for `TYPE-G-FIRST.INP`, area accurately reduced from 1810.74 m² to 1443.31 m², matching the ADAPT floor area report to the decimal place).
- **ADAPT-Builder Soffit Endpoint Chair Heights**:
  - Start and end anchor chair heights in schedules, tables, and cross-section profiles are strictly measured from the bottom formwork soffit ($h = \text{slab\_th} - \text{cgs\_top}$, e.g. 100mm chair on a 300mm slab with 200mm top cover).
  - Drawing plan anchor annotations show calculated top cover (`CL {cov}*`) when top datum is selected or bottom height (`CL {h}`) when bottom datum is selected.
- **Collinear Aligned Interior Tendon Spacing Dimensions**:
  - Replaced scattered, zigzagging dimension strings with 2-3 clean, aligned straight dimension lines perpendicular across tendons.
  - Dimension cut lines are positioned strictly between high and low points in open space to completely eliminate collisions with chair callout text.
  - Ray-casting connects dimensions cleanly to slab and opening edges at both ends, and short tendons are fully captured.

---

## [1.0.7] - 2026-09-30

### 🚀 Highlights: ADAPT-Builder Exact Endpoint Chair Heights & Clean Elevation Profile View

### Added & Improved
- **ADAPT-Builder Direct Endpoint Reading**:
  - In ADAPT-Builder models, start and end anchor elevations are read directly as-is from ADAPT without incorrect top-cover deductions (e.g. 100mm anchor chair remains 100mm, not 200mm).
  - The continuous tendon elevation profile, schedule tables, cross-section viewer, and max chair metrics now match ADAPT 100%.
- **CAD Drawing Plan Datum vs Formwork Soffit**:
  - Drawing plan anchor annotations show calculated top cover (`CL {cov}*`) when top datum is selected or bottom height (`CL {h}`) when bottom datum is selected, while chair schedules always reference the bottom soffit.
- **Cross-Section Profile Clarity**:
  - Direct display of exact anchor chair heights with live/dead status badges and directional arrows matching ADAPT's graphical tendon window.

---

## [1.0.6] - 2026-09-29

### 🚀 Highlights: Control Points Protected from Rounding, RAM Concept Edge/Middle Beam Deductions, ADAPT Dynamic Endpoint Datum Callouts

### Added & Improved
- **Profile Control Points Strictly Protected from Rounding**:
  - The chair height increment rounding setting (`round_chair_increment_mm`, e.g. round to nearest 5 or 10mm) is strictly restricted to in-between (intermediate) chairs.
  - Profile control points (anchors, high crests over supports, and low sags) are never rounded by `round_inc`. They receive only their precise engineering deductions (`high_chair_deduction_mm`, `low_chair_deduction_mm`) and standard integer rounding, preserving exact structural cable profiles.
- **RAM Concept Edge Beam and Middle Beam Formwork Deductions**:
  - In RAM Concept models where slab tendons terminate into or cross edge beams or middle beams, profile elevations referenced from deep beam soffits (e.g. 1000mm) are adjusted by deducting the beam depth exceeding slab thickness (`beam_depth - slab_th`, e.g. 1000 - 250 = 750mm).
  - Profiles and chair heights are measured directly from the floor slab formwork soffit ("as if the beam is not here"), preventing artificial high chair elevations at perimeter slab anchors and transverse beam crossings.
  - Dedicated longitudinal beam tendons running inside beam stems preserve their full beam elevations.
- **ADAPT Drawing Endpoint Annotation Datum & Bottom-Referenced Schedules**:
  - ADAPT-Builder model extraction dynamically reflects the user's `anchor_calculation_datum` preference on CAD drawing plans: `CL {cov}*` when calculated from top cover, and `CL {h}` without asterisks when calculated from bottom formwork.
  - In-app tables, Excel takeoff exports, and DXF sheet schedules always measure anchor chair heights strictly from the bottom formwork soffit.

---

## [1.0.5] - 2026-09-29

### 🚀 Highlights: End Anchor Tables Strictly Bottom-Referenced, Zero ADAPT Cover False Warnings, 1:1 Custom Block Scale, Viewport Dominance & Modern Dark Scrollbars

### Added & Improved
- **End Anchor Chairs in Tables Always Bottom-Referenced (Soffit Datum)**:
  - Users can select whether anchor annotations on the CAD drawing are measured from top (`CL 125*`) or bottom (`CL 125`).
  - In all schedules and tables (Excel export, in-app Schedules tab, DXF sheet schedule table), anchor chair heights are strictly measured from the bottom formwork soffit, regardless of the drawing annotation datum setting.
- **Eliminated ADAPT Cover Warning False Positives**:
  - Fixed concrete cover validation for ADAPT-Builder models by evaluating profile elevations against absolute formwork soffit and TOC coordinates with tendon local datum resolution.
  - Eliminated 170 false positive cover violation alerts on valid ADAPT models while retaining rigorous checks for genuine cover deficiencies.
- **True 1:1 Custom End Block Scale**:
  - Replaced legacy forced 100x block scaling with exact 1:1 insertion scale in all directions (Scale X: 1.0, Y: 1.0, Z: 1.0) when users load custom DWG/DXF anchor blocks.
- **Dominant CAD Model Workspace & Constrained Properties Width**:
  - Restructured main application layout so the CAD workspace is the dominant central viewport with responsive stretch controls, preventing the Element Properties panel from over-expanding on fullscreen.
- **Compact Profile Section Viewer & Invisible Scrollbar**:
  - Reduced vertical height of the cross-section viewer to maximize the CAD canvas. Made the horizontal scrollbar invisible while maintaining smooth mouse wheel and click-and-drag panning.
  - Synced Profile Viewer cross-section orientation with the CAD plan layout (tendons starting on the right in plan start on the right in section view).
- **Modern Fluent/WinUI 3 Dark Scrollbars**:
  - Replaced native Windows classic scrollbars across all tables, views, and dialogs with custom Fluent/WinUI 3 styled dark scrollbars.

---

## [1.0.4] - 2026-09-28

### 🚀 Highlights: Persistent 'Update Now' Button, Inverted ADAPT Downward Offset Geometry & Zero Tendon Elevation Violations

### Added & Improved
- **Permanent 'Update Now' Button & Layout Resilience**:
  - Resolved missing/clipped update button: packed action button bar (`side="bottom"`) before center expanding elements, ensuring the button is never pushed off-screen by long release notes or Windows DPI display scaling.
  - Made the update dialog comfortably resizable (`520x420`, min `480x360`) with word-wrapping release summary notes.
  - Guaranteed the `Update Now` button is always active and accessible: allows one-click update when a new version is detected, and allows re-downloading or reinstalling the latest production build at any time even when up to date.
- **ADAPT-Builder Downward Offset Sign Inversion & Slab Containment**:
  - Corrected generic `.INP` offset parsing where positive offset represents downward distance from story reference plane: sunken slabs now correctly drop to negative TOC, aligning bottom soffits flush with adjacent main slab formwork.
  - Edge/boundary slabs with deep soffits classified as drop panels (`priority = 20, is_drop_panel = True`).
  - Synchronized Profile Viewer tendon datum (`cgs_elev = pe_val - ref_toc`), eliminating false out-of-slab elevation violations (reduced from 69 to 0 across all tendons).

---

## [1.0.3] - 2026-09-28

### 🚀 Highlights: Full ADAPT-Builder Beam & Elevation Cross-Section Reconstruction, Strict Anchor Topology Guarantee, Direct ADAPT Chair Support & Universal Tendon Spacing Dimensions

### Added & Improved
- **ADAPT-Builder Beam Extraction & Level-Aware Elevation Cross-Section Reconstruction**:
  - Fully parsed and loaded downstand and upstand concrete beams from ADAPT-Builder `.INP` files (`~DATA BEAM ... ~END_DATA BEAM`), converting them to native `BeamModel` entities with exact width, depth, and top elevation offsets.
  - Eliminated incorrect flat slab cross-sections: downstand beams (e.g. 700mm deep downstand beams under Tendon 66 / X-4) and upstand beams are now faithfully rendered in the 2D Elevation Profile Viewer with true formwork soffit drops.
  - Implemented level-aware soffit and top-of-concrete (TOC) sampling across drop panels, sunken slabs, and raised panels/plinths, removing inverted and distorted profile geometry.
- **Strict Anchor Topology Guarantee & Direct ADAPT Chair Extraction**:
  - Fixed control point vs endpoint bug where interior chairs were falsely labeled as anchors and end anchors were labeled as chairs.
  - Tendon start and end points are now strictly guaranteed as `anchor` points (`CL *`), while all interior supports are guaranteed as `high` chairs, and midspan sags as `low` chairs (0 interior false anchors across 100% of tendons).
  - Directly extracts and respects ADAPT parabolic drape control points and chairs, while seamlessly applying the app's user-configured deductions (`low_chair_deduction_mm`, `high_chair_deduction_mm`) and rounding increments (`5mm`, `1mm`, `10mm`).
  - Enhanced 2D Profile Viewer title to display both sequential mark and original ADAPT model label (e.g., `TENDON X-4 (Tendon 66)`).
- **Universal Tendon Spacing Dimensions**:
  - Re-architected `_add_tendon_spacing_dimensions` with orientation angle clustering: tendons with differing inclinations (0°, 30°, 45°, 60°) are grouped into distinct angle clusters.
  - Station lines are formed strictly perpendicular to local tendon vectors, creating clean chained aligned dimensions along perimeter formwork edges.
  - Added short tendon bridging: perimeter dimension chains bridge across setback tendons to maintain continuous formwork measurement, while dedicated local pair dimensions accurately locate internal anchorage points.
  - Configurable engineering parameters in settings: `spacing_dim_angle_tol_deg` (2.0°), `spacing_dim_clearance_mm` (150mm), `spacing_dim_anchor_clearance_mm` (600mm), and `short_tendon_threshold_mm` (1500mm).

---

## [1.0.2] - 2026-09-28

### 🚀 Highlights: Full CAD Dimension Style Fidelity & Native 0.18 Text Height Preservation, Automatic Startup Update Search & Resilient Template Sync

### Added & Improved
- **CAD Dimension Style Fidelity & Native Text Height (0.18) Preservation**:
  - Eliminated unwanted dimension text height defaults (2.5) when exporting AutoCAD DWG/DXF drawings.
  - Dimension styles imported from CAD templates (`blocks.dwg`, `blocks.dxf`, `KHOLY TENDONS.dwg`, `KHOLY TENDONS.dxf`, or custom user templates) strictly preserve their native text height (`dimtxt = 0.18`), arrowheads (`dimasz`), overall scale (`dimscale`), precision (`dimdec`), and rounding increments (`dimrnd`) without alteration.
  - Ensured `Kholy Tendons DIm` and all template dimension styles retain their exact 0.18 text height and styling parameters.
  - Implemented case-insensitive dimension style resolution across modelspace and block tables.
  - Removed destructive `(setvar "DIMSCALE" 1.0)` during DWG conversion to safeguard custom template dimension scales.
  - Fixed DWG-to-DXF template synchronization to reliably detect and recompile updated `.dwg` block definitions without prompt blocking.
- **Automatic Startup Cloud Update Search**:
  - The application automatically initiates a background update search upon application launch as soon as the main window is revealed.
  - Checks the official GitHub repository releases and `version.json` manifest silently in a dedicated background worker thread.
  - Instantly presents a non-intrusive, interactive Fluent InfoBar banner alerting the user when a newer release is published, complete with a direct 🚀 **Update Now** one-click action dialog.

---

## [1.0.1] - 2026-09-27

### 🚀 Highlights: Laptop & Small Screen Optimization, Warning Pill Fix, Welcome Card Text Wrapping & GitHub Auto-Update Integration

### Added & Improved
- **Toolbar Warning Pill Badge Clipping Fix**:
  - Re-positioned `btn_warnings` into the primary viewport & QA cluster (`after=self.btn_manual`), preventing it from ever being pushed against the right boundary or clipped by the search box.
  - Enhanced `FluentButton` canvas rendering to strictly bound the WinUI 3 pill rounded rectangle inside visible canvas dimensions, eliminating abrupt right-edge truncation.
  - Added safety margin to `req_w` measurement to ensure warning and error text never crowds button borders.
- **Empty State Welcome Card Text Wrap Fix**:
  - Bound subtitle description inside `_draw_empty_state()` with an explicit `width=card_w - 60` wrap boundary, guaranteeing text never overflows outside the hero card container on any resolution.
  - Dynamically scaled the decorative PT parabolic tendon curve illustration and action button to fit gracefully within the card across compact and widescreen displays.
- **Laptop & Small Display Screen UI Optimization**:
  - Added responsive window launch sizing: automatically detects display dimensions and fits within 1366x768, 1280x720, and 1080p scaled laptop screens without taskbar clipping.
  - Decreased minimum window size from `(1080, 700)` to `(920, 560)` for maximum versatility on mobile workstations.
  - Compacted the main command bar: streamlined button padding, 28px height, compact 140px search box, and ergonomic `["All", "Lat (X)", "Long (Y)"]` direction filter.
  - Adjusted default sidebar and inspector panel widths to 245px and 255px (with 210px minsize), giving up to 100px more horizontal workspace to the 2D CAD canvas.
  - Reduced center paned vertical minsize thresholds (`canvas: 200px`, `profile: 140px`) to prevent vertical viewport distortion on 768p displays.
- **Automatic GitHub Cloud Update Integration**:
  - Corrected cloud update manifest repository URL to `https://raw.githubusercontent.com/abdelrhmn1elkoly/VortexPT/main/version.json`.
  - Added resilient fallback to GitHub's official REST Releases API (`api.github.com/repos/abdelrhmn1elkoly/VortexPT/releases/latest`), providing real-time update detection even if raw CDN caches are propagating.
  - Added silent background startup check in a dedicated daemon thread: automatically notifies users via an InfoBar banner with a direct `"Update Now"` launcher when a new production release is published on GitHub.

---

## [1.0.0] - 2026-09-26

### 🚀 Highlights: Production 1.0.0 Release, AutoCAD Dimension Style Customization, Selectable Design Markers & Flexible Chair Rounding

### Added & Improved
- **AutoCAD Dimension Style Customization & Native Property Preservation**:
  - Automatically scans and imports dimension styles (`Kholy Tendons DIm`, `2D1`, `100`, `DIM-100`, `Standard`, etc.) directly from CAD template files (`blocks.dxf`, `KHOLY TENDONS.dxf`, `blocks.dwg`).
  - **Zero Destructive Overrides**: Removed forced override properties on imported dimstyles, allowing AutoCAD to render dimensions with 100% fidelity to the native style definition—including text height (`dimtxt`), arrowheads (`dimasz`), extension line extensions (`dimexe`), extension line offsets (`dimexo`), dimension gap (`dimgap`), and dimension rounding (`dimrnd`).
  - Added **"AutoCAD Dimension Style"** setting card with interactive dropdown picker in Settings Section 2.
- **Design Drawing Hexagon Marker Block Customization**:
  - Made the high/low profile point marker block fully customizable in Settings (defaulting to `"Kholy point"`).
  - Users can now select any custom block definition from the template library (e.g. `Kholy point`, `_TagHexagon`, or custom firm blocks) with an interactive block picker in Settings Section 2.
  - Safe import ensures user-customized CAD blocks retain their native orientation and geometry without unintended deletion.
- **Configurable Chair Height Rounding Increments**:
  - Added user-selectable chair height rounding increment in Settings Section 4 (`PT Anchors & Chairs`).
  - Supports standard construction increments: **5 mm (Standard)**, **1 mm (Exact)**, **10 mm**, **2 mm**, and **25 mm (1 inch)**.
  - Chair heights calculated across all tendon profile evaluation engines (RAM Concept and ADAPT-Builder) dynamically snap to the chosen increment.
- **Dual Bentley RAM Concept Engine Support (2024 & 2023)**:
  - Full automated runtime binding for RAM Concept 2024 and 2023 with version fallback and user preference control.
- **Direct PDF Technical Manual Integration**:
  - Instant access to `Vortex_PT_User_Manual.pdf` from the WinUI 3 command bar, keyboard shortcut `F1`, and Settings.
- **Official Production Release**:
  - Version incremented to **1.0.0** across all modules, cloud manifests, test suites, and Inno Setup installer.

---

## [0.9.7] - 2026-09-26

### 🚀 Highlights: Bentley RAM Concept 2023 & 2024 Dual-Engine Support & Direct PDF User Manual Access

### Added & Improved
- **Bentley RAM Concept 2023 & 2024 Dual-Engine Architecture**:
  - Added comprehensive native support for **RAM Concept 2023** alongside **RAM Concept 2024** without requiring third-party plugins or manual API configuration.
  - **Dynamic Engine Discovery & Version Resolution**: Automatically scans system program directories and Windows Registry (`HKCU\Software\Bentley\Engineering\Concept\Integration`) to discover all installed RAM Concept engines (2024, 2023, 2025, and custom installations).
  - **Seamless Runtime API Binding**: Dynamically isolates and activates the matching `ram_concept` Python API (`v23.0.1` or `v24.0.2`) on the fly, eliminating module cache collisions and version mismatch exceptions.
  - **Intelligent Auto-Switching Fallback**: If an engine (e.g. RAM Concept 2023) encounters a model file saved in a newer format ("Error: This file was not written by RAM Concept"), the extractor automatically switches to RAM Concept 2024 without interrupting user workflow.
  - **Configurable Engine Preference**: Added setting `ram_concept_version` in `SettingsView` allowing users to choose `"Auto-Detect (2024 / 2023)"`, `"RAM Concept 2024"`, `"RAM Concept 2023"`, or custom `Concept.exe` paths, displaying live detection summaries.

- **Direct PDF User Manual Integration**:
  - Replaced the in-app plain text/HTML documentation dialog with immediate launch of the official technical publication **`Vortex_PT_User_Manual.pdf`** in the system's default PDF viewer (Adobe Acrobat, Edge, Chrome, etc.).
  - Added a dedicated **"Manual"** command button with document icon on the primary WinUI 3 command toolbar.
  - Added global keyboard shortcut **`F1`** to instantly open the PDF manual from anywhere in the application.
  - Added **"Open User Manual (PDF)"** action card in Settings under General & Interface.
  - Fully bundled `Vortex_PT_User_Manual.pdf` inside PyInstaller standalone distribution and Inno Setup installer.

- **Packaging & Delivery**:
  - Updated PyInstaller specification `vortex_pt.spec` to bundle the complete PDF manual in both `docs/` and root distribution paths.
  - Updated Inno Setup installer definition `installer/VortexPT.iss` to build `VortexPT-Setup-0.9.7.exe`.

---

## [0.9.6] - 2026-09-26

### 🚀 Highlights: Rotated Slab Direction Clustering & RAM Concept-Style Sequential Renumbering

### Added & Improved
- **ADAPT-Builder Rotated Slab Direction Clustering**:
  - Replaced naive Cartesian `dx >= dy` tendon direction classification with a mathematical 2-axis circular 4-angle clustering algorithm.
  - Successfully detects principal grid orientations for any building rotation angle (e.g. 43.4° / 133.4° in angled basement slabs like `BASEMENT-PART-P`).
  - **Zero Direction Mixing**: Completely prevents transverse tendons from polluting the Longitude plan, and longitudinal tendons from polluting the Latitude plan.
  - Preserves distinct orthogonal tendon groups (e.g. 38 Latitude transverse tendons and 17 Longitude tendons in `BASEMENT-PART-P`).

- **Sequential RAM Concept-Style Tendon Numbering**:
  - Automatically renumbers ADAPT tendons identically to RAM Concept's convention:
    - **Latitude Tendons**: Renumbered sequentially as `X-1, X-2, X-3, ..., X-N`.
    - **Longitude Tendons**: Renumbered sequentially as `Y-1, Y-2, Y-3, ..., Y-M`.
  - Calculates physical transverse spacing order across the slab via orthogonal normal-vector projections ($\vec{P}_{\text{mid}} \cdot \vec{n}$).
  - Automatically detects model numbering direction covariance to maintain natural structural layout ordering from bottom-to-top and left-to-right.
  - Eliminates gaps, missing numbers, and duplicate tendon labels imported from legacy ADAPT models.
  - Seamlessly updates `ContinuousTendon.mark`, `tendon_number`, `strand_tag` (`"3S"`, `"4S"`), `span_set`, `layer_name` (`"ADAPT Latitude Tendon"`, `"ADAPT Longitude Tendon"`), tendon segments, and chair dimension records.

- **Seamless ADAPT-Builder Model Import**:
  - Automatically identifies and reads the companion Generic Model (`.inp`) beside the selected `.adm` database or inside backup directories.
  - Retained strict file dialog filtering (`.cpt` and `.adm`) to prevent accidental raw text file selection.

- **Automated Verification**:
  - Added test suite `test_rotated_building_direction_clustering_and_renumbering` in `tests/test_adapt_inp_extractor.py`.
  - Verified full DXF export and Excel takeoff schedule generation for rotated buildings.

---

## [0.9.5-beta] - 2026-09-22

### Added
- **Native Self-Measuring CAD Spacing Dimensions**:
  - Dynamic dimension lines between chair points directly on the CAD drawing.
  - Automatic collision avoidance and text offset along tendon drapes.
- **Configurable Strand Unit Weight**:
  - Added customizable strand unit weight in settings dialog (`0.785 kg/m` for 12.7mm, `1.100 kg/m` for 15.2mm).
- **Unified Pan Box CAD Block**:
  - Standardized internal dead/live pocket block insertion (`PAN`).
- **Cloud Update Verification**:
  - Integrated update checker and version dialog against GitHub releases.

---

## [0.9.4] - 2026-09-15

### Added
- **ADAPT-Builder `.INP` Generic Model Parser**:
  - Direct import of geometry, slab thicknesses, drop panels, columns, openings, and tendons.
  - Three-point reverse parabola drape curve evaluation.
  - Calculation of elongation, jacking forces, and friction/wobble losses.

---

## [0.9.0] - [0.9.3] - 2026-09-01

### Added
- **Bentley RAM Concept API Integration**:
  - Direct extraction of `.cpt` structural models.
- **Interactive 2D CAD Vector Canvas**:
  - Smooth pan/zoom, layer visibility filters, coordinate inspector, and click-to-inspect.
- **2D Tendon Drape Profile Viewer**:
  - Cross-sectional profile viewer with high/low chair heights, inflection points, and TOC/soffit datum.
- **AutoCAD DXF Shop Drawing Generator**:
  - Standard CAD layering, border sheets, title blocks, and embedded tendon schedules.
- **Excel & CSV Takeoff Schedules**:
  - Multi-sheet workbook with PT tendon schedule, chair height tables, and material takeoffs.
