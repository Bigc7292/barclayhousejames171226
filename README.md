# Barclay House — Proposed Lower Ground Floor 3D Interactive Model

An interactive, millimeter-accurate 3D architectural visualization and spatial inspection application for **Barclay House**, 35 Whitworth Street West, Manchester M1 5NG.

Built directly from **Howard & Seddon A.R.I.B.A. Drawing `12,982 / 4001 Rev A`** (Scale 1:50) using React 19, TypeScript, Three.js, and Vite.

---

## Overview of Units

The Lower Ground Floor comprises three split-level residential apartments:

1. **Unit G.13 (West — 2B3P, 61.2 m²)**
   - Upper level (`0.000m`): Entrance lobby, fitted bathroom, and storage core (ST).
   - Sunken level (`-0.700m`): Open-plan lounge and dining, galley kitchen with undercounter appliances, Master Bedroom 1, and Bedroom 2.

2. **Unit G.12 (Center — 2B3P, 61.5 m²)**
   - Upper level (`0.000m`): Entrance lobby, fitted bathroom, and twin stair core storage.
   - Sunken level (`-0.700m`): Open-plan L-kitchen and lounge, Bedroom 1, Bedroom 2, and dual 2.0m acoustic screen partitions.

3. **Unit G.11 (East — 1B2P, 50.8 m²)**
   - Upper level (`0.000m`): Entrance lobby and dedicated storage room.
   - Sunken level (`-0.700m`): Open-plan lounge and dining, 90° return L-kitchen with integrated cooker hood and appliances, Bedroom with 2.0m acoustic screen, and fully fitted private bathroom.

---

## Architectural Wall Types

The 3D model strictly adheres to the drawing key wall types:

| Wall Type | Code | Thickness | Color | Description |
|:---|:---|:---|:---|:---|
| **TYPE 1** | Internal Partition | 132 mm | Green (`#7c908b`) | Gyproc wallboard on 50 C studs @ 600mm c/s |
| **TYPE 2** | Acoustic Party Wall | 263 mm | Orange (`#c98a5b`) | Acoustic twin wall with Isover acoustic roll |
| **TYPE 3** | Acoustic Screen | 137 mm | Yellow (`#d9c264`) | 2.0m high acoustic screen with timber studs |
| **TYPE 4** | Tanked External Liner | 122 mm + tanking | Purple (`#8f6fa6`) | Waterproof tanking with Rockwool insulation |

---

## Interactive Features

- **Dollhouse & Unit Views**: Seamless camera navigation between full-floor dollhouse and dedicated apartment overviews.
- **First-Person Walk Mode**: Keyboard (WASD) and pointer lock / joystick navigation with realistic split-level collision detection and stair climbing.
- **Interactive 2D Floor Plan HUD**: Synchronized mini-map with live player position marker and click-to-teleport room pins.
- **Section Cut & Sun Simulation**: Real-time architectural clipping planes and daylight angle controls.
- **3D Measurement Tool**: Interactive point-to-point spatial measurement tool in meters.
- **Sanitary & Furnishing Fixtures**: High-fidelity Part A and Part B architectural models (Poly Haven, Vinish 3D) aligned with zero clipping.

---

## Audit & Bug Fix Log

For detailed technical explanations, coordinate calculations, and before/after comparisons for all issues resolved during the architectural audit, see [AUDIT_AND_CHANGELOG.md](./AUDIT_AND_CHANGELOG.md).

---

## Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Type check & lint
npm run lint

# Production build
npm run build
```

---

## Remote Repository

- **GitHub**: `https://github.com/Bigc7292/barclay_house3d_googleaistudio.git`
