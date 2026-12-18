# Introduction to Computational Modelling

An interactive web presentation and suite of browser-based physics and simulation labs demonstrating core concepts in computational modelling.

## Included Pages

| File | Title | Description |
| :--- | :--- | :--- |
| `index.html` | **Introduction to Computational Modelling** | 16-slide interactive deck covering mathematical vs. computational models, model anatomy (abstraction, state variables, parameters, assumptions), deterministic vs. stochastic systems, SIR epidemiology curves, and a 5-minute group paper-model timer. |
| `drone_simulator.html` | **HEX-6 // Telemetry & Physics Simulator** | 3D Three.js hexacopter simulator featuring 3S LiPo battery sag and cutoff dynamics, rotor RPM telemetry (`M1`–`M6`), wind/gust force vectors, Auto Patrol / Manual Pilot controls, and precision circular pad landing evaluation. |
| `airflow_simulator.html` | **CFD-2D // Pick-and-Place Wind Tunnel Simulator** | Real-time 2D Eulerian incompressible fluid solver with draggable and rotatable obstacles (square, tall wall, aero wedge, wing airfoil, cylinder), smoke streamlines, tracer particles, pressure heatmap, and drag/lift telemetry. |
| `solar_system.html` | **SOL-SYS // Deterministic Keplerian Orbital Simulator** | 3D Three.js Solar System ephemeris with forward/reverse time controls, epoch scrubbing (`±10 yrs`), determinism verification (`+1 yr & back`), moons, asteroid belt, comets (`1P/Halley`, `2P/Encke`), and velocity vectors. |
| `stochastic_simulator.html` | **MC-SIM // Stochastic & Monte Carlo Simulator** | Real-time Monte Carlo ensemble simulator across three scenarios (Market Volatility, Vashi Toll Queue, LiDAR Sensor Noise) with configurable trial count (`N`), noise volatility (`σ`), drift (`μ`), 5%–95% confidence band, and terminal distribution histogram. |

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) and `npm`

### Run Locally
```bash
git clone https://github.com/minoubs/compute_model.git
cd compute_model
npm install
npm run dev
```

Both `npm run dev` and `npm start` serve the project root using [`serve`](https://www.npmjs.com/package/serve). Open the local URL printed in your terminal to view `index.html` and launch the linked simulators.

## Keyboard Shortcuts

- **Slide Deck (`index.html`)**: `←` / `→` or `Space` to navigate slides.
- **Drone Simulator (`drone_simulator.html`)**: `T` to take off, `L` to land; `W`/`A`/`S`/`D` or Arrow keys for pitch/roll, `Q`/`E` for yaw, and `Space`/`Shift` for climb/descend in Manual Pilot mode.
- **Solar System (`solar_system.html`)**: `Space` to play/pause, mouse drag to orbit, scroll wheel to zoom.

## Tech Stack

- HTML5, CSS3, and vanilla JavaScript (Canvas 2D & Web Audio API)
- [Three.js](https://threejs.org/) (`r128` via CDN) for 3D rendering in `drone_simulator.html` and `solar_system.html`
- [`serve`](https://www.npmjs.com/package/serve) (`^14.2.8`) for local static serving
