# 🗺️ Mapping Engine

Technical guide to AeroVision's 2D and 3D spatial visualization architecture.

---

## Overview

AeroVision provides a dual-mode geospatial visualization engine designed specifically for atmospheric intelligence across the Indian subcontinent:

| Mode | Technology | Component | Description |
|---|---|---|---|
| **2D GIS Map** | Leaflet + react-leaflet | `IndiaMap2D.tsx` | Standard 2D GIS with IDW spatial interpolation and live canvas streamlines |
| **3D WebGL Canvas** | Three.js WebGL | `IndiaMap3D.tsx` | Immersive 3D atmospheric canvas with vector masking, continuous wind particles, and camera LERP |
| **Switcher** | React State | `IndiaMap.tsx` | Seamless toggle button between 2D and 3D analytical views |
| **Wind Streamlines** | HTML5 Canvas | `WindStreamlinesOverlay.tsx` | Fluid animated wind streamline overlay for meteorological velocity fields |

---

## 2D Map — Leaflet GIS (`IndiaMap2D.tsx`)

### Subcontinental Spatial Bounds
The map view is bounded to India and immediate surrounding territory:
- **Max Bounds**: `[[5.0, 65.0], [38.5, 99.0]]`
- **Default Viewport**: Centered at `[22.5937, 78.9629]`, zoom level 5
- **Tile Layer**: CARTO Voyager Light (`https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}.png`)

### Rendering Modes

#### 🎨 Smooth Mode
Continuous IDW (Inverse Distance Weighting) raster surface rendered onto an HTML5 Canvas:
- 50×50 pixel calculation grid mapped to the viewport bounding box
- Interpolates ground AQI concentrations between the 29 CPCB monitoring stations
- Color map: Good (0–50) 🟢 → Satisfactory (51–100) 🟡 → Moderate (101–200) 🟠 → Poor (201–300) 🔴 → Very Poor (301–400) 🟣 → Severe (401–500) 🟤

#### 🔀 Hybrid Mode (Default)
Blends continuous IDW raster interpolation with interactive station markers. Offers both regional spatial gradients and hyper-local station readings.

#### 📍 Grid Mode
Direct station point markers only, without spatial interpolation. Useful when diagnosing sensor-level discrepancies.

### Dynamic Wind Streamlines (`WindStreamlinesOverlay.tsx`)
- High-performance 2D Canvas overlay animating hundreds of velocity particles.
- Particle trajectories are computed from ERA5 meteorological $u$ and $v$ wind components.
- Particle lifetimes and alpha fading simulate realistic air parcel transport across regional corridors.

---

## 3D WebGL Atmospheric Canvas (`IndiaMap3D.tsx`)

The 3D engine is built on Three.js, engineered for high-performance atmospheric analysis:

### Key Architectural Upgrades

#### 1. Strict India Vector Masking & Subcontinental Relief
- Utilizes official GeoJSON multi-polygons to construct a precise 3D vector mask of India's borders.
- Terrain inside India is highlighted with dynamic atmospheric lighting, while the surrounding subcontinental landmass (Pakistan, Nepal, Bhutan, Bangladesh, Myanmar, Sri Lanka) is rendered in a subdued dark-slate relief for contextual geographic orientation.

#### 2. Stationary View by Default with Continuous Wind Streamlines
- **Auto-rotation is disabled by default**: The map remains locked in a stable analytical perspective so researchers can study specific monitoring stations without disorienting camera drift.
- **Continuous Fluid Wind Streamlines**: 320 animated particle streamlines flow continuously across the 3D surface. Each particle follows regional meteorological velocity vectors, visually illustrating inter-state pollutant transport and atmospheric dispersion in real time.

#### 3. Smooth Camera LERP (Linear Interpolation)
- When clicking any CPCB station or resetting the camera view, the camera executes smooth linear interpolation (`lerp`) across 3D position and look-at target vectors.
- Transitions feel fluid, cinematic, and responsive without sudden camera jumping.

#### 4. Interactive 3D Station Pins & AQI Height Extrusions
- Stations are represented by glowing 3D cylindrical markers extruded along the Z-axis.
- Cylinder height and emissive glow color correspond directly to measured AQI severity.
- Animated pulsing beacon rings emanate from stations exceeding moderate pollution thresholds.
- Hovering triggers interactive HTML billboard tooltips displaying station metadata and real-time wind conditions.

#### 5. Edge-to-Edge Full-Screen Portal
- Includes a dedicated full-screen expand button rendered via `ReactDOM.createPortal` into `document.body`.
- Escapes all sidebar and header constraints to present an uninterrupted, edge-to-edge command-center canvas.
- Features integrated HUD controls: reset camera view, toggle streamlines, filter by severity, and close (`Esc` hotkey).

---

## Spatial Mathematics

### Inverse Distance Weighting (IDW)
```
AQI(x) = ( ∑ w_i × AQI_i ) / ( ∑ w_i )
where w_i = 1 / ( distance(x, s_i) )^p
```
- **Power parameter ($p$)**: 2.0 (standard inverse square distance weighting)
- **Distance metric**: Great-circle Haversine formula on spherical coordinates

### Wind Particle Advection
For each streamline particle $k$ at position $(x_k, y_k)$:
```
x_k(t + Δt) = x_k(t) + u(x_k, y_k) × speed_scale × Δt
y_k(t + Δt) = y_k(t) + v(x_k, y_k) × speed_scale × Δt
```
When a particle exceeds boundary limits or exceeds maximum lifetime ($T_{\text{max}} \sim 120$ frames), it re-spawns at a random subcontinental coordinate with fresh velocity.

---

**← [[Dashboard Modules Guide]]** | **Next: [[Health Impact Early Warning System]] →**
