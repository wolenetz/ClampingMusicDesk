## Clamping Music Desk for On-Stage Keyboard Stand

### Summary

Heavy-duty clamping music desk, book holder, and tablet stand designed for **30mm square tubing**, specifically tailored for the **On-Stage WS8550** (and compatible with **WS8540** T-stands or similar 30mm square-tube keyboard stands). Features a quick-release cam-lever height adjustment, adjustable page clamps, and improved upper desk guides over v1.


**OrcaSlicer & Prusa CORE One Print Guide**

### Improvements over v1

- Lower clamp is much narrower (faster prints, less material)

- Improved cam-lever latch and guides should ease setting the desired upper desk height.

- Added a brace part for improved alignment of adjacent desks.

*Behind the scenes, I switched from OnShape to build123d/OCP/ocp_vscode to speed further design iterations of this and other models. Local AI was not good enough yet to significantly help design coding work, as I discovered during this process, though I tried many variations.
I labeled v1 and v2 as having AI assistance: I used cloud AI (gemini argon) for the initial v1 drafts and the conversions of OnShape featurescript to build123d python at the start of v2 work. Much of that has been manually updated in v2.*

### Source location

- Hosted on my github:

    - [v2.0 release](https://github.com/wolenetz/ClampingMusicDesk/tree/release/2.0)

### OrcaSlicer Settings

- **Printer:** Prusa CORE One (250 x 220 x 270 mm)

- **Materials:**

    - **PETG:** Part 1A OnStage L Clamp Top Saddle Cap and Spine (recommended), Part 4 springs, Part 5A cam lock yoke

    - **PLA+ / Tough PLA:** All other parts

        - *If you plan to use this in a warm/hot environment, don't use PLA.*

- **Layer Height:** 0.20 mm (or 0.30 mm for speedier prints) (0.4 mm nozzle)

- **Perimeters (Walls):** 8 walls (on upper and lower desk parts, 3-4 walls prints faster)

- **Top / Bottom Shells:** 8 Top / 8 Bottom (on upper and lower desk parts, 1-2 bottom and 3-4 top prints faster)

- **Infill:** 40% Cubic  

- **Brim:** 25 mm outer brim for all parts. Set brim-object distance to 0.0. Bed peeling can be a problem otherwise.

- **Infill Rotation:** Rotate the infill to match part rotation when applicable for improved strength.

### Part Orientation & Support

| Part | Face | Rotation | Supports |
|------|------|----------|----------|
| Part 1A | Flat top face | 0° or multiple of 90° | Yes (*On build plate only*) |
| Part 1B | Flat bottom face | 135° | Yes (*On build plate only*) | |
| Part 2A | Back face | 135° | Yes (*On build plate only*) |
| Part 2B | Back face | 135° | Yes (*On build plate only*) |
| Part 3A | Flat bottom face | 140° | Yes (Tree/Organic, *On build plate only*) |
| Part 3B | Flat top edge | 140° | Yes (Tree/Organic, *On build plate only*) |
| Part 4A | Flat side face | Any | Optional |
| Part 4B1 | Flat side face | Any | Yes (*On build plate only*) |
| Part 4B2 | Flat top surface | Any | Yes (*On build plate only*)|
| Part 4C | Flat side face | Any | Optional |
| Part 5A | Flat bottom face | Any | Yes (*On build plate only*)|
| Part 5B | Flat side face | Any | Optional |
| Riser-to-Riser Cross Brace | Bottom face | 40.5° (STL already rotated) | Optional |

### Hardware & Assembly

#### Configuration Options

- **Standard Single-Riser Setup:** Print 1× Part 1A, 1× Part 1B, 1× Part 2A, 1× Part 2B, 1× Part 3A-Single, 1× Part 3B, page clamps, 2× Part 5A, 2× Part 5B.

- **Heavy-Duty Dual-Riser Setup:** Print 2× Part 1A, 2× Part 1B, 2× Part 2A, 2× Part 2B, 1× Part 3A-Dual, 1× Part 3B, page clamps, 2× Part 5A, 2× Part 5B.

    - Note: I haven't attempted dual-riser setup since single worked for me.

- **Low-Profile:** Omit Part 2A.

- **Tall-Profile:** Print more Part 2A.

- **Multiple desks:** I have a v1 and a v2 side-by-side in my setup. ~24cm between similar riser faces.

    - To help reduce side-to-side and front-to-back variances across the two desks, print one or two riser-to-riser cross braces for desks immediately adjacent to each other.

    - Alignment of multiple desks to have same plane can be tricky. Use braces and also adjust the lower clamp screws to align the riser faces.

#### Fasteners & Mounting

- **Clamps & Dorsal Tension Spine:** Secured with 5× M3 × 30 mm screws and 5× M3 hex nuts (10× screws and 10× nuts total for Dual-Riser).

- **Modular Risers:**

    - *Standard Full Height:* Secured with 2× M4 × 30 mm screws and 2× M4 hex nuts

    - *Low-Profile:* Uses 1× M4 × 30 mm screw and 1× M4 hex nut per column

- **Optional Multi-Desk Riser-to-Riser Braces:**

    - Each braces fastens with 2x M4 x 10mm screws

- **Dual-Riser Stand Spacing:** Mount the two Part 1A/1B clamp assemblies spaced **150 mm (approx. 5.9 in) apart center-to-center**.

- **Upper Desk Quick-Release Cam Lock:**

    - **Part 5A (C-Yoke):** Slip over the back of Part 3A's guide block and carefully anchor with **2× M4 (or M3) × 10 mm screws**

        - Ensure the screw tips do not protrude into the upper desk dovetail's space

    - **Part 5B (Cam Lever):** Insert into C-Yoke center slot, drop an **M3 hex nut** into the right ear pocket (pliers may help snap it into the pocket), and secure with **1× M3 × 30 mm screw**

        - Do not over-tighten this screw, as the C-yoke may warp or the lever may bind.

- **Batwing (Part 4B1/4B2):** Assembled with **1× M3 screw** (30 mm works great) and **1× M3 hex nut**

    - Do not over-tighten this screw: the batwing should rotate freely.

- **Break-In:** Slide all clamp dovetails back and forth 5–10 times on the accessory rail.
