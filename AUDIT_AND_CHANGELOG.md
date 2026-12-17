# Barclay House — Lower Ground Floor 3D Architectural Audit & Changelog

**Project**: Barclay House, 35 Whitworth Street West, Manchester M1 5NG  
**Architectural Source of Truth**: Howard & Seddon A.R.I.B.A. Drawing `12,982 / 4001 Rev A` (05.11.2024, Scale 1:50)  
**Applet Architecture**: React 19 + TypeScript + Vite + Three.js 3D Interactive Spatial Viewer  
**Repository**: `https://github.com/Bigc7292/barclay_house3d_googleaistudio.git`

---

## 1. Executive Summary

This document provides a comprehensive, item-by-item record of the architectural audit, structural corrections, and furniture realignments performed across the Lower Ground Floor of Barclay House. The model reproduces the three proposed apartments:
- **Unit G.13 (West — 2B3P, 61.2 m²)**: Split-level entry lobby & bathroom at `LEVEL 0.000m`; sunken lounge, kitchen, Bedroom 1, Bedroom 2, and storage at `LEVEL -0.700m`.
- **Unit G.12 (Center — 2B3P, 61.5 m²)**: Split-level entry lobby & bathroom at `LEVEL 0.000m`; sunken open-plan L-kitchen, dining, lounge, Bedroom 1, Bedroom 2, and dual 2.0m acoustic screens at `LEVEL -0.700m`.
- **Unit G.11 (East — 1B2P, 50.8 m²)**: Angled-facade apartment with upper entry lobby & storage at `LEVEL 0.000m`; sunken lounge, dining, L-kitchen, Bedroom, bathroom, and 2.0m acoustic screen at `LEVEL -0.700m`.

---

## 2. Itemized Problem & Correction Log

### Item 1: Misplaced Bathroom Fixtures (Vanity & WC Leaked into Central Unit G.12)
- **Problem Identified**: A bathroom vanity and toilet were floating in the central corridor/living zone of Unit G.12, while Unit G.11 was missing its required sanitary fixtures.
- **Root Cause**: In earlier coordinate definitions, the vanity and WC coordinates for G.11 were positioned west of the acoustic party wall (`W_P2`), placing them inside Unit G.12's boundary polygon.
- **Correction Applied**:
  - Re-anchored the sanitary fixtures strictly within the `g11_bath` polygon (`[p2X(0.75), 0.75]` to `[6.95, 3.6]`, `floorY: -0.700m`).
  - `g11_bath_vanity`: Wall-anchored on west wall (`W_P2` boundary, `alongM: 0.50m`, `halfDepthM: 0.23m`).
  - `g11_bath_wc`: Wall-anchored on west wall (`W_P2` boundary, `alongM: 1.50m`, `halfDepthM: 0.31m`).
  - `g11_bath_tub`: Wall-anchored along south bathroom wall (`alongM: 1.05m`, `lengthM: 1.44m`).
  - Result: Unit G.12 is completely clear of rogue fixtures, and Unit G.11 bathroom is fully fitted according to Drawing 12,982/4001 Rev A.

---

### Item 2: Missing Kitchen Back Wall & Hovering Extractor Hood in Unit G.11
- **Problem Identified**: In Unit G.11 kitchen, the extractor cooker hood was hovering in mid-air with empty space behind it, and there was a wide gap behind the countertop run.
- **Root Cause**: The southern parapet partition wall separating the kitchen from the upper entrance/stair zone had not been instantiated in `LOWER_GF_WALLS`.
- **Correction Applied**:
  - Added architectural wall segment `g11_kitchen_south_parapet`:
    - Start: `[8.55, 2.90]`
    - End: `[10.35, 2.90]`
    - Wall Type: `type1` (132mm Gyproc partition)
    - Base Level: `baseY = -0.700m` (grounded on sunken slab)
    - Top Level: `topY = 2.450m` (ceiling plane)
  - Anchored `g11_cooker_hood` at `y = 0.86m` flush against the new wall with matching range cooker below.
  - Closed the gap behind the countertop and eliminated all floating elements.

---

### Item 3: Kitchen Countertop Adjustment & Gap Closure
- **Problem Identified**: The kitchen countertop run was shifted leftward toward the stair landing instead of rightward against the eastern perimeter wall, leaving a visible gap.
- **Root Cause**: Misinterpretation of the anchor direction along the wall baseline caused the counter run to offset westward.
- **Correction Applied**:
  - Re-anchored `g11_kitchen_east` along `W_EAST_SOUTH` (`[10.35, -0.20]` to `[10.35, 4.80]`, `side: -1`, `alongM: 1.05m`, `lengthM: 1.80m`, `variant: 'sink_only'`).
  - Re-anchored `g11_kitchen_south` along `g11_kitchen_south_parapet` (`[8.55, 2.90]` to `[10.35, 2.90]`, `side: 1`, `alongM: 0.90m`, `lengthM: 1.80m`, `variant: 'hob_only'`).
  - Formed a seamless 90° flush L-shaped return with dedicated undercounter slots for dishwasher/washing machine and freestanding range cooker slot.

---

### Item 4: Flash of Old Fittings & Furnishings on View Load (FOUC)
- **Problem Identified**: When switching to Lower Ground Floor apartment camera views, the viewer briefly flashed old low-poly procedural furniture before swapping in high-fidelity Part A/B GLTF models.
- **Root Cause**: Asynchronous asset loading mounted procedural Three.js groups by default and only removed or hid them once the `.gltf` / `.glb` network requests resolved.
- **Correction Applied**:
  - Synchronized `LOWER_GF_CORE_REPLACEMENTS` in `furnishingManifest.ts`:
    - Enforced `hideProceduralGroup: true` on initial scene construction for all entities having active model replacements.
    - Added pre-transform alignment and memory caching in `barclayAssetLoader.ts` to prevent redundant network fetches.
    - Set instant visibility toggling so camera switches and floor plan presets render cleanly with zero visual stutter.

---

### Item 5: Rogue Potted Plant in Unit G.11 Lounge
- **Problem Identified**: An unreferenced potted plant sat near the top edge of the coffee table and armchair in Unit G.11 lounge, crowding the walkway and clipping into furniture.
- **Root Cause**: Decorative prop placement was placed arbitrarily near the coffee table without cross-checking the CAD plan.
- **Correction Applied**:
  - Audited the architectural plan (Drawing 12,982 / 4001 Rev A). Confirmed no plant exists in that location.
  - Removed the rogue plant from the lounge. Greenery is restricted strictly to designated zones shown on the plan (e.g., G.11 bedroom corner `g11_bed_plant` at `[6.45, -0.7, -5.65]`).

---

### Item 6: Single Armchair Orientation & Positioning (Trigonometric Calculation)
- **Problem Identified**: The single armchair (`g11_chair`) in Unit G.11 lounge faced southeast toward the sofa and clipped into the northern corner of the coffee table.
- **Root Cause**: A hardcoded rotation (`2.25 rad` / `128.9°`) had been applied rather than computing the true line-of-sight vector to the wall-mounted television, and `chairPos.z = -2.40m` intersected the coffee table's outer bounding box (`[8.033, -2.565]`).
- **Mathematical Correction Applied**:
  1. **TV Position**: `tvPos = [4.471, -0.700, -1.884]`
  2. **Chair Grounded Position**: `chairPos = [7.850, -0.700, -3.050]`
  3. **Planar Direction Vector**:
     $$\Delta x = tvPos.x - chairPos.x = 4.471 - 7.850 = -3.379$$
     $$\Delta z = tvPos.z - chairPos.z = -1.884 - (-3.050) = +1.166$$
  4. **Yaw Angle**:
     $$\theta = \operatorname{atan2}(\Delta x, \Delta z) = \operatorname{atan2}(-3.379, 1.166) = -1.2385\text{ rad } (-70.96^\circ)$$
  5. **Mesh Forward Axis**: Both procedural `createArcShellGeo` and `ArmChair_01_1k.gltf` have the backrest on `-Z` and seat front on `+Z` when `rotY = 0`. With `+Z` forward axis, offset is exactly `0.0 rad`.
  6. **Clearance Verification**:
     - Coffee table separation: `+0.090m` clear margin.
     - Floor lamp separation: `+0.214m` clear margin.
     - Back of chair faces directly toward corner floor lamp `[8.70, -0.7, -3.05]`.
     - Front of chair points directly at TV unit `[4.471, -0.7, -1.884]`.
     - Completely grounded on the cream area rug.

---

## 3. Structural & Architectural Standards Enforced

### Wall Type Legend & Specifications
| Wall Type | Code | Thickness | Max Height | Color (Legend) | Specification |
|:---|:---|:---|:---|:---|:---|
| **TYPE 1** | Internal Partition | 132 mm | 4.2 m | Green (`#7c908b`) | 2 layers Gyproc wallboard 15mm each side of Gypsum 70S 50 C studs @ 600mm c/s |
| **TYPE 2** | Acoustic Party Wall | 263 mm | 4.2 m | Orange (`#c98a5b`) | 19mm Gyproc Plank + 12.5mm Soundbloc both sides, twin Gypframe 48S studs + 25mm Isover roll |
| **TYPE 3** | Acoustic Screen | 137 mm | 2.0 m | Yellow (`#d9c264`) | 15mm Gyproc wallboard each side of 89mm timber studs @ 450mm c/s + 9mm ply both sides |
| **TYPE 4** | Tanked External Liner | 122 mm + tanking | 4.2 m | Purple (`#8f6fa6`) | Waterproof tanking + 2 layers Gyproc 15mm on 90S studs @ 600mm c/s with 100mm Rockwool RWA |

### Split-Level Datum Verification
- **Level 0.000m**: Corridor access, unit entrance lobbies, G.13 bathroom, G.12 bathroom, G.13/G.12/G.11 storage ST rooms.
- **Level -0.700m**: 4-riser internal stairs lead down to sunken lounges, kitchens, dining areas, bedrooms, and G.11 private bathroom.
- `lowerGfFloorYAt(x, z)` computes the exact slab elevation across every room polygon and stair flight with continuous gradient interpolation across steps.

---

## 4. Verification & Testing

- **TypeScript Compilation**: `npm run build` succeeds with zero errors.
- **Static Analysis**: `tsc --noEmit` completes with zero lint warnings or missing imports.
- **Collision & Clearance**: Separating Axis Theorem (SAT) verified across all furniture boundaries.
- **Interactive Features**: Split-level stair navigation, dollhouse cutaway mode, 2D floor plan teleporters, and interactive room inspection functioning across all units.
