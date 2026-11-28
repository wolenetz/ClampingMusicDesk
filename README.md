# **Clamping Music Desk for OnStage Keyboard Stand**

## Project Overview

A 3D-printed clamping music desk that can be assembled in multiple configurations (single-riser, dual-riser, full/low-profile, extra-tall) to hold sheet music or books. It attaches to an "OnStage" brand keyboard stand.
The current version (v2+) uses build123d Python-based CAD modeling for local development with FreeCAD and ocp_vscode visualization.

### Renders Published At:

- Printables.com
    - [v1](https://www.printables.com/model/1906901-clamping-music-desk-for-onstage-keyboard-stand-v1) (legacy OnShape version)
    - [v2](https://www.printables.com/model/1929274-clamping-music-desk-for-onstage-keyboard-stand-v2) (current build123d version)
- Thingiverse.com
    - [v2](https://www.thingiverse.com/thing:7441869)

### Key Technologies
- **build123d** – Python-based parametric geometry for current development
- **FreeCAD + ocp_vscode** – Local CAD visualization and verification
- **OrcaSlicer** – open-source slicer (used for layer height, infill, etc.)
- **Prusa CORE One** – the 3D printer used for the clamping music desk

### What's New in v2 (vs. OnShape v1)

Since v1.0.0, the project has been rebuilt from scratch using build123d with these key improvements:

| Feature | v1 (OnShape) | v2 (build123d) |
|---------|--------------|----------------|
| **Lower clamp** | Wide profile | Narrower design—faster prints, less material |
| **Upper desk height adjustment** | Dual cam locks on side runners | Single central cam lock with wide dovetail indexing rack |
| **Riser base pad** | Standard | Wider, filleted for improved stability (fixes issue #7) |
| **Multi-desk support** | Not available | Optional riser-to-riser braces (~24cm spacing) |

#### Major v2 Improvements:

- **Narrower L-clamp**: Replaces legacy wide model—reduces print time and material usage while maintaining strength
- **Central dovetail system**: Part 3B Upper Desk now features a ~84mm-wide central male dovetail with 45-degree V-groove indexing rack (2.5mm pitch) for smooth height adjustment via single cam lock
- **Improved riser receivers**: Dual-riser lower desk has proper wedge receivers; upper desk central dovetail includes structural webbing
- **Enhanced cam lock strength**: Increased ear thickness, better lever clearance, and thickened guide receiver walls (7.4mm → 10.4mm) for M3x10 bolt seating

### Project Structure
```
├── src/fs/             # V1 (legacy) OnShape FeatureScript sources
│   ├── l_clamp.fs           # L-Clamp parts
│   ├── riser_stem.fs        # Riser stem parts  
│   ├── music_desk_3a_single.fs  # Single riser lower desk
│   ├── music_desk_3a_dual.fs    # Dual riser lower desk
│   ├── music_desk_3b.fs         # Upper sliding desk
│   ├── page_clamps.fs           # Page clamp parts
│   └── upper_desk_cam_lock.fs   # Clamps upper desk to lower desk
├── src/py/             # vNext (current) build123d Python sources
│   ├── narrow_clamp.py      # Part 1A & 1B - Narrow L-clamp variants
│   ├── riser_stem.py        # Part 2A & 2B - Riser extensions
│   ├── music_desk_3a.py     # Combined single/dual lower desk logic
│   ├── music_desk_3b.py     # Part 3B Upper Desk with central cam lock indexing
│   ├── page_clamps.py       # Part 4 - Page clamping system
│   ├── upper_desk_cam_lock.py  # Part 5A & 5B - Cam locking mechanism
│   ├── riser_brace.py       # New: Riser-to-riser brace for multi-desk setups
│   ├── bd_helpers.py        # Helper utilities for FreeCAD Python panel
│   └── vscode_show.py       # OCP-based visualization helper
├── src/py/ai_scratchpad/  # Build123d verification artifacts (.png, .step exports)
├── renders/               # Rendered STEP/STL outputs from build123d scripts
├── .devcontainer/         # Docker container for debugging build123d in FreeCAD
├── .github/workflows/     # GitHub Actions workflows
│   └── convert-printing-guide.yml  # Converts PrintingGuide.md to Printables HTML
├── PrintingGuide.md       # Print & assembly guide (automatically updates PrintingGuide-printables.html)
└── UsefulPrompts.md       # AI prompt library for build123d model validation and modification
```

- Current development uses build123d Python in `src/py/`. Legacy OnShape files are preserved in `src/fs/` for reference.

## Getting Started

### Prerequisites
| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| **build123d** python | 0.10.0+ | STEP/STL generation from Python scripts |
| **FreeCAD** | 1.0+ | Local visual inspection via ocp_vscode |
| **OrcaSlicer** | Latest release | https://github.com/OrcaSlicer/OrcaSlicer |
| **Prusa CORE One** | – | Ensure firmware is up-to-date |
| **Git** | 2.x | For cloning and version control |

### Local Development Setup (Recommended)

#### Option A: Using DevContainer (FreeCAD + build123d)
The project includes a devcontainer configuration for debugging build123d scripts inside a FreeCAD-based Docker container:

1. Clone the repo: `git clone https://github.com/wolenetz/ClampingMusicDesk.git`
2. Open in VS Code with Dev Containers extension, or use Docker directly
3. Run Python scripts from `src/py/` to generate STEP/STL outputs
4. Verify geometry using FreeCAD's Python panel or the provided helpers:
   ```bash
   python narrow_clamp.py  # Generates renders/ and ai_scratchpad/ outputs
   ```

#### Option B: Standalone build123d
1. Install build123d: `pip install build123d`
2. Run scripts directly from `src/py/`:
   ```bash
   cd src/py && python narrow_clamp.py
   ```
3. Inspect outputs in `renders/` or `ai_scratchpad/`

### Development Workflow (build123d)

1. Create feature branch from `main`
2. Edit Python files in `src/py/`
3. Run scripts to generate STEP/STL outputs → placed in `ai_scratchpad/` for verification
4. Inspect generated files using:
   - `vscode_show.py` – OCP-based visualization
   - FreeCAD's Python panel with `bd_helpers.py` utilities
5. Validate geometry before export (watertight, manifold solids)
6. Slice with OrcaSlicer and print on Prusa CORE One
7. Update PrintingGuide.md with any changes
8. Commit and submit pull request

**Note:** Build123d verification artifacts (*.png, *.step) belong in `src/py/ai_scratchpad/`. Only Python source files should be placed directly in `src/py/`.

### Legacy v1 (OnShape) Workflow

For reference only—v1 uses OnShape FeatureScript from `src/fs/`:
1. Open OnShape project and link FeatureScript files from `src/fs/`
2. Export STL for each part (see PrintingGuide.md)
3. Slice with OrcaSlicer, print on Prusa CORE One
4. Note: v1 is preserved for reference; new development uses build123d

---

## What's New Since v1.0.0

### Technology Stack Migration
- **Complete port** from OnShape FeatureScript to build123d Python (78 commits since v1.0.0)
- Added `bd_helpers.py` for FreeCAD integration and `vscode_show.py` for local OCP visualization
- Devcontainer setup enables debugging build123d scripts in a FreeCAD Docker environment

### Design Improvements
- **Narrower clamps**: ~50% reduction in clamp width—faster prints, less material
- **Central cam lock system**: Single central indexing rack (84mm wide) replaces dual side locks for smoother height adjustment
- **Riser-to-riser braces**: Optional `riser_brace.py` part enables multi-desk configurations at ~24cm spacing
- **Improved structural integrity**: Thickened guide receivers, webbing on upper desk dovetail, filleted riser pads

### New Parts Added
| Part | Description |
|------|-------------|
| `riser_to_riser_brace_24cm` | Connects two desks' risers at ~24cm spacing (2× M4 × 10mm screws) |
| Narrow L-clamp variants | Updated Part 1A/1B with reduced width and refined geometry |

### Documentation & Licensing
- Added `UsefulPrompts.md` – AI prompt library for build123d model validation
- CC BY-NC-SA 4.0 license applied to the project
- PrintingGuide.md includes "Improvements over v1" reference section

### Printing Guide Note
- Changes to `PrintingGuide.md` will automatically update `PrintingGuide-printables.html` for use in the model description on Printables.com.
- Any such asynchronous changes may require a later pull to get the updated result from GitHub.

## References
- **build123d 0.10.0+ docs** - https://build123d.readthedocs.io/en/v0.10.0/
- **FreeCAD Python Panel** – https://www.freecad.org/
- **OrcaSlicer** – https://github.com/OrcaSlicer/OrcaSlicer
- **Prusa CORE One Manual** – https://manual.prusa3d.com/
- **UsefulPrompts.md** – AI prompt library for build123d model validation and modification

---

## License

This project is released under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license.