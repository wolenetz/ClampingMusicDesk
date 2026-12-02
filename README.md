# **Clamping Music Desk for On-Stage Keyboard Stand**

## Project Overview

A 3D-printed clamping music desk that can be assembled in multiple configurations (single-riser, dual-riser, full/low-profile, extra-tall) to hold sheet music or books. It attaches to an "On-Stage" WS8550, WS8540 or similar 30mm square tube crossbar keyboard stand.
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

### What's New in v2

Since v1.0.0, the project has been rebuilt using build123d with these key improvements:

| Feature | v1 (OnShape) | v2 (build123d) |
|---------|--------------|----------------|
| **Lower clamp** | Wide profile | Narrower design—faster prints, less material |
| **Upper desk height adjustment** | Dual cam locks on side runners | Single central cam lock with wide dovetail indexing rack |
| **Multi-desk support** | N/A | Optional riser-to-riser braces (~24cm spacing) |

### Project Structure
```
├── src/fs/                 # V1 (legacy) OnShape FeatureScript sources
│   ├── l_clamp.fs               # L-Clamp parts
│   ├── riser_stem.fs            # Riser stem parts  
│   ├── music_desk_3a_single.fs  # Single riser lower desk
│   ├── music_desk_3a_dual.fs    # Dual riser lower desk
│   ├── music_desk_3b.fs         # Upper sliding desk
│   ├── page_clamps.fs           # Page clamp parts
│   └── upper_desk_cam_lock.fs   # Clamps upper desk to lower desk
├── src/py/                 # vNext (current) build123d Python sources
│   ├── narrow_clamp.py          # Part 1A & 1B - Narrow L-clamp variants
│   ├── riser_stem.py            # Part 2A & 2B - Riser stem parts
│   ├── music_desk_3a.py         # Combined single/dual lower desk logic
│   ├── music_desk_3b.py         # Part 3B Upper Desk with central cam lock indexing
│   ├── page_clamps.py           # Part 4 - Page clamping system
│   ├── upper_desk_cam_lock.py   # Part 5A & 5B - Cam locking mechanism
│   ├── riser_brace.py           # New: Riser-to-riser brace for multi-desk setups
│   ├── bd_helpers.py            # Helper utilities for FreeCAD Python panel
│   └── vscode_show.py           # OCP-based visualization helper
├── renders/                # Rendered STEP/STL outputs from build123d scripts
├── .devcontainer/          # VSCode devcontainer config
├── .github/workflows/      # GitHub Actions workflows
│   └── convert-printing-guide.yml  # Converts PrintingGuide.md to Printables HTML
├── PrintingGuide.md        # Print & assembly guide (automatically updates PrintingGuide-printables.html)
└── UsefulPrompts.md        # AI prompt library for build123d model validation and modification
```

- Current development uses build123d Python in `src/py/`. Legacy OnShape files are preserved in `src/fs/` for reference.

## Getting Started

### Prerequisites
| Tool | Minimum Version | Notes |
|------|-----------------|-------|
| **build123d** python | 0.10.0+ | STEP/STL generation from Python scripts |
| **FreeCAD** optional | 1.0+ | Local visual inspection |
| **vscode + ocp_vscode** | Latest release | Local visual inspection in vscode |
| **OrcaSlicer** | Latest release | https://github.com/OrcaSlicer/OrcaSlicer |
| **Prusa CORE One** | – | Ensure firmware is up-to-date |
| **Git** | 2.x | For cloning and version control |

### Local Development Setup (Recommended)

#### Option A: Using DevContainer (build123d, optionally also FreeCAD)

1. Setup a container with at least build123d and vscode devcontainer extension. FreeCAD is optional, and frankly, resolving all the dependencies (build123d, X/wslg TK* libs, OCP, FreeCAD, etc) took quite a bit and I would probably just skip FreeCAD if I had to do it again.
2. Clone the repo: `git clone https://github.com/wolenetz/ClampingMusicDesk.git`
3. Open in VS Code with Dev Containers extension, or use Docker directly
4. Run Python scripts from `src/py/` to generate STEP/STL outputs
5. Verify geometry using FreeCAD's Python panel, ocp_vscode, or the provided helpers:
   ```bash
   python narrow_clamp.py  # Generates this file's outputs into ../../renders/
   ```

#### Option B: Standalone build123d
1. Install build123d: `pip install build123d`
2. Run scripts directly from `src/py/`:
   ```bash
   cd src/py && python narrow_clamp.py
   ```
3. Inspect outputs in `../../renders/`

### Development Workflow (build123d)

1. Create feature branch from `main`
2. Edit Python files in `src/py/`
3. Run scripts to generate STEP/STL outputs
4. Inspect generated files using:
   - `vscode_show.py` – OCP-based visualization
   - FreeCAD's Python panel with `bd_helpers.py` utilities
5. Validate geometry before export (watertight, manifold solids)
6. Slice with OrcaSlicer and print on Prusa CORE One
7. Update PrintingGuide.md with any changes
8. Commit and submit pull request.

### Legacy v1 (OnShape) Workflow

For reference only—v1 uses OnShape FeatureScript from `src/fs/`:
1. Open OnShape project and link FeatureScript files from `src/fs/`
2. Export STL for each part (see PrintingGuide.md)
3. Slice with OrcaSlicer, print on Prusa CORE One

### Printing Guide Note
- Changes to `PrintingGuide.md` will automatically update `PrintingGuide-printables.html` for use in the model description on Printables.com.
- Any such asynchronous changes may require a later pull to get the updated result from GitHub.

## References
- **build123d 0.10.0+ docs** - https://build123d.readthedocs.io/en/v0.10.0/
- **FreeCAD Python Panel** – https://www.freecad.org/
- **OrcaSlicer** – https://github.com/OrcaSlicer/OrcaSlicer
- **Prusa CORE One Manual** – https://manual.prusa3d.com/

---

## License

This project is released under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license.
