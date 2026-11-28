# Key Changes Since v1.0.0 (78 commits)

## Summary Overview
Since v1.0.0, the project has undergone a major migration from OnShape FeatureScript to build123d Python-based CAD modeling, with numerous design improvements and new features added.

---

## Major Architecture Change: Technology Stack Migration

### Ported from OnShape FeatureScript to build123d (Commit dfe7ff1)
- **Complete translation** of all Parts 1-5 from OnShape FeatureScript (v2411) to parametric Python using build123d builder mode
- Preserved exact coordinates, print-in-place orientations, fastener clearances (M3/M4), and dovetail tolerances
- Key technical implementations:
  - Enforced `align=None` on sketches to preserve exact FeatureScript sketch-plane local coordinates
  - Mapped OnShape planes to build123d right-handed frames for 1:1 vertex translation
  - Added STEP assembly and individual STL export targets under `__main__` blocks

### New Development Tools & Workflow (Commits 30-45, 74)
- **bd_helpers.py** (`src/py/bd_helpers.py`) - Utility functions for build123d development in FreeCAD's Python panel
- **vscode_show.py** - OCP-based view utility for inspecting models locally without cloud dependencies
- **devcontainer.json** (`.devcontainer/`) - Docker container setup for debugging build123d scripts in FreeCAD environment
- Moved verification artifacts from `ai_scratchpad/` to dedicated `/renders/` folder and later reorganized into `src/py/ai_scratchpad/`

---

## Key Design Improvements Over v1 (Commit bbfb3a8)

### Lower Clamp Redesign (Commits e5cedf8, 63-70, 76)
- **Narrower L-clamp** replaces legacy wide model - faster prints, less material usage
- Updated Part 1A/1B geometry with refined upper clamp structure and narrower width
- Added narrow lower cradle rear arm version (fabb925)
- Fillet fixes to prevent spine collision (ea98172)

### Central Dovetail System Enhancements (Commits 46, 30-31, 34-37, 53-56)
- **Central female dovetail receiver** added to Part 3A-Single and 3A-Dual Lower Desks
- **Central wide male dovetail** on Part 3B Upper Desk with single cam lock indexing grooves:
  - New central male dovetail at X=0mm, ~84mm total width (vs ~18mm side runners)
  - Side runners at X=±75mm remain smooth for backward compatibility
  - Central wide dovetail has 45-degree V-groove indexing rack every 2.5mm from Z=10-122.5mm
  - Single central cam lock engages this new central rack for height adjustment

### Cam Lock System Improvements (Commits 30-36)
- Increased clearance for cam lever rotation in C-clamp
- Further increased C-clamp ear strength through multiple iterations
- Fixed C-clamp side trunnion holes for attaching to lower desk central guide receiver
- Thickened central guide receiver walls from ~7.4mm to ~10.4mm for M3x10 bolt seating

### Riser & Upper Desk Refinements (Commits 5, 8, 61)
- Fixed riser dovetail receiver on dual desk (wedges now have proper receivers)
- Added webbing to connect upper desk central dovetail structure
- Wider, filleted riser pad at base of riser peg (Fixes issue #7)

---

## New Features & Parts Added

### Multi-Desk Alignment Riser Brace (Commit 876c82a)
- **Part: `riser_to_riser_brace_24cm`** - Optional brace connecting two desks' risers at ~24cm spacing
- Fastens with 2× M4 × 10mm screws per brace
- Enables stable multi-desk configurations

### Riser Stem Updates (Commits 63, 77)
- Wider, filleted riser pad at base for improved stability
- Corrected export filenames for narrow clamp variants

---

## Codebase Organization Changes

### File Structure Evolution
**Initial port structure:**
```
src/py/
├── l_clamp.py (Part 1A & 1B)
├── riser_stem.py (Part 2A & 2B)
├── music_desk_3a_single.py (Part 3A-Single)
├── music_desk_3a_dual.py (Part 3A-Dual)
├── music_desk_3b.py (Part 3B Upper Desk)
└── upper_desk_cam_lock.py (Part 5A & 5B)
```

**Current structure:**
```
src/py/
├── narrow_clamp.py      # Part 1A & 1B - Narrow L-clamp variants
├── riser_stem.py        # Part 2A & 2B - Riser extensions
├── music_desk_3a.py     # Combined single/dual lower desk logic (merged from separate files)
├── music_desk_3b.py     # Part 3B Upper Desk with cam lock indexing
├── page_clamps.py       # Part 4 - Page clamping system
├── upper_desk_cam_lock.py  # Part 5A & 5B - Cam locking mechanism
├── riser_brace.py       # New: Riser-to-riser brace for multi-desk setups
├── bd_helpers.py        # Helper utilities for FreeCAD Python panel
└── vscode_show.py       # OCP-based visualization helper
```

### Rendering & Output Organization (Commits 21-22, 51)
- Initial output to `/renders/` folder
- Later consolidated into `src/py/ai_scratchpad/` for build123d verification artifacts (.png, .step exports)
- Python source files remain directly in `src/py/`

---

## Documentation Updates (Commits 3, 14, 59, 60)

### README.md Evolution
- Added v2 WIP notice indicating documentation still needs updates
- Updated technology references from OnShape to build123d
- Clarified project structure for Python-based development workflow
- Noted that verification artifacts should be placed in `src/py/ai_scratchpad/`

### PrintingGuide.md Updates (Commits 7, 8, 10, 16, 19)
- Added "Improvements over v1" section documenting:
  - Narrower lower clamp design
  - Improved cam-lever latch and guides for easier height adjustment
  - Technology stack migration notes
- Included source location information (like v1.0.1 patch)
- Added riser brace to printing guide

### License Addition (Commit f34f248)
- **CC BY-NC-SA 4.0** license added to project

---

## Build & Verification Improvements

### Slicer Settings Alignment (Commits 16, 19)
- Updated printing guide based on actual print results
- Added source location info matching v1 documentation style

### Code Quality Fixes (Commits 35, 48, 72-73)
- Fixed fillets in both single and dual desk Python models
- Corrected Y-notch positioning and width calculations
- Differentiated clamp width vs depth concepts throughout codebase
- Made horizontal compression gap cuts precise without affecting arm geometry

---

## Statistics Summary

| Category | Count |
|----------|-------|
| Total commits since v1.0.0 | 78 |
| New files added | ~25 (renders, Python sources, config) |
| Files modified | ~30+ |
| Major new parts | Riser brace, narrow clamps, central dovetail system |
| Technology migration | OnShape → build123d complete |

---

## Key Takeaways for README Update

The README should reflect:
1. **Technology**: Now using build123d Python (not OnShape)
2. **New parts**: Riser brace, narrow clamps, improved cam lock system
3. **Central dovetail**: Single central indexing rack with cam lock height adjustment
4. **Improved printability**: Narrower clamps = faster prints, less material
5. **Multi-desk support**: Optional riser-to-riser braces for ~24cm spacing
6. **Local development**: FreeCAD + devcontainer setup available
