<div align="left">
  <a href="../README.md">← Back to Master Roadmap</a>
</div>

<br>

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:040711,100:240b36&height=220&section=header&text=PROJECT%20AETHER-X&fontSize=54&fontColor=00f5d4&desc=Quantum%20Propulsion%20Simulation&descSize=18&descColor=a855f7" alt="Project AETHER-X Banner">
</div>

<br><br>

<div align="center">
<img src="https://img.shields.io/badge/RENDERING-WebGL%20%2F%20Three.js-00f5d4?style=for-the-badge&logo=threedotjs&logoColor=040711" alt="WebGL Three.js">
<img src="https://img.shields.io/badge/ENGINE-Pure%20TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=ffffff" alt="TypeScript">
<img src="https://img.shields.io/badge/SHADERS-Custom%20GLSL-a855f7?style=for-the-badge&logo=opengl&logoColor=ffffff" alt="Custom GLSL">
<img src="https://img.shields.io/badge/AUDIO-Web%20Audio%20API-06b6d4?style=for-the-badge&logo=webaudio&logoColor=040711" alt="Web Audio API">
<img src="https://img.shields.io/badge/PERFORMANCE-60%20FPS%20Single--Draw-10b981?style=for-the-badge" alt="60 FPS Single Draw">
</div>


<br>

<p align="center">
  <strong>A browser-native 3D physics and programmable-matter simulation pairing Casimir vacuum propulsion and hypersonic aerophysics with zero-asset Web Audio synthesis and 60 FPS GPU rendering.</strong>
</p>

<br>

---

<br>

## 01. Architectural Vision & Decoupled Runtime

**Project AETHER-X** is engineered as a deterministic, zero-lag real-time 3D aerodynamics and quantum propulsion sandbox running natively in the browser at **60 FPS**. Rather than coupling physics calculations, WebGL uniform mutations, and UI telemetry inside a single React render cycle, the simulation enforces strict separation across **three decoupled execution layers**:

1. **Pure TypeScript Physics Engine (`src/physics/`):** Executes headless numerical integration for Casimir quantum thrust, exponential atmospheric density gradients, velocity vectors, and regime state transitions without touching the DOM or GPU context.
2. **Three.js / WebGL GPU Shader Layer (`src/shaders/` & `src/scene/`):** Drives 15,000+ Bio-Catom particles in a single draw call via `Float32Array` attribute buffers, custom GLSL vertex displacement, raycasted self-healing deformation, selective bloom, and Mach-linked FOV warping.
3. **Bio-Neural React / SVG HUD (`src/hud/`):** Renders a synapse-inspired perimeter telemetry interface updated via direct DOM/SVG attribute mutations from `useAetherStore.getState()` per animation frame—completely bypassing React Virtual DOM reconciliation bottlenecks.

<br>

---

<br>

## 02. 3-Layer Tech Stack & Subsystem Matrix

| Layer | Subsystem | Core Modules / APIs | Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| **Layer I: Physics & Telemetry** | **Casimir Quantum Drive** | `casimirDrive.ts` · Pure TypeScript | Computes negative vacuum energy thrust $T = k \cdot \frac{A}{d^4}$ from nanometer plate separation $d$ and catom array area $A$. |
| **Layer I: Physics & Telemetry** | **Aerophysics & Atmosphere** | `aerophysics.ts` · Pure TypeScript | Models exponential air density $\rho = \rho_0 e^{-h/H}$ and triggers automated Hypersonic-to-Orbital morphing thresholds. |
| **Layer I: Physics & Telemetry** | **Zero-Overhead State Bus** | `useAetherStore.getState()` | Exposes transient frame telemetry (`Mach`, `altitude`, `uHealProgress`, `thrust`) directly to shaders, audio, and DOM nodes. |
| **Layer II: GPU & Post-FX** | **Bio-Catoms Matter Mesh** | `Float32Array` · Custom GLSL (`Points` / `InstancedMesh`) | Renders **15,000+** programmable catoms in **1 draw call** across `aPosSphere`, `aPosHypersonic`, and `aPosOrbital` buffers. |
| **Layer II: GPU & Post-FX** | **Morph & Self-Heal Shaders** | Vertex/Fragment GLSL · `3D Simplex Noise` | Applies `smoothstep` morphing, `Raycaster` impact scatter (`uImpactPoint`), and 3-second recovery (`uHealProgress`). |
| **Layer II: GPU & Post-FX** | **Optics & Post-Processing** | `@react-three/postprocessing` · Camera Rig | Applies Selective Bloom to quantum emitters plus velocity-driven Camera Shake and FOV Warp (**45° → 75°** above Mach 10). |
| **Layer III: HUD & Acoustics** | **Organoid Neural HUD** | Dynamic SVG Fiber Paths · Direct DOM Refs | Pulses perimeter synaptic paths from **bio-cyan** to **orange-red** on hull impact and tracks recovery in real time. |
| **Layer III: HUD & Acoustics** | **Procedural Audio Engine** | `proceduralSynth.ts` · Web Audio API | Synthesizes zero-asset **45Hz / 47Hz** detuned sine Quantum Hum and bandpass-filtered noise morph resonance. |

<br>

---

<br>

## 03. System Architecture & 60 FPS Frame Pipeline

<details open>
<summary><strong>Click to toggle Mermaid.js Architecture & Physics Pipeline Diagram</strong></summary>

```mermaid
flowchart TB
    subgraph L1["LAYER I · PURE TYPESCRIPT PHYSICS & TRANSIENT STATE"]
        direction LR
        CD["casimirDrive.ts<br/>T = k · (A / d⁴)"]
        AP["aerophysics.ts<br/>ρ = ρ₀ · e^(-h / H)"]
        ST["useAetherStore.getState()<br/>Zero-Re-Render Telemetry Bus"]
        CD --> ST
        AP --> ST
    end

    subgraph L2["LAYER II · THREE.JS / WEBGL GPU SHADER PIPELINE (SINGLE DRAW CALL)"]
        direction TB
        BUF["Float32Array Geometry Buffers (15,000+ Catoms)<br/>aPosSphere | aPosHypersonic | aPosOrbital"]
        RC["Three.js Raycaster<br/>Captures 3D uImpactPoint on Click"]
        VS["Vertex Shader (GLSL)<br/>smoothstep() Morph + 3D Simplex Noise + Impact Scatter"]
        FS["Fragment Shader (GLSL)<br/>Damage-Red → Bio-Cyan via 3s uHealProgress"]
        PP["@react-three/postprocessing<br/>Selective Bloom + Camera Shake + FOV Warp (45° → 75°)"]
        BUF --> VS
        RC --> VS
        VS --> FS --> PP
    end

    subgraph L3["LAYER III · ORGANOID SVG HUD & PROCEDURAL WEB AUDIO"]
        direction LR
        HUD["Organoid Neural HUD (SVG)<br/>Direct DOM Mutation · Bio-Cyan ↔ Orange-Red Pulse"]
        AUD["proceduralSynth.ts (Web Audio API)<br/>45Hz/47Hz Detuned Sine Hum + Bandpass Morph Noise"]
    end

    ST -->|"Per-Frame Uniforms"| VS
    ST -->|"Per-Frame Uniforms"| FS
    ST -->|"Mach > 10 Warp"| PP
    ST -->|"Direct DOM/SVG Refs"| HUD
    ST -->|"AudioParam Automation"| AUD

    classDef darkNode fill:#0a192f,stroke:#00f5d4,stroke-width:1.5px,color:#e2e8f0
    classDef accentNode fill:#1e1035,stroke:#a855f7,stroke-width:1.5px,color:#f3e8ff
    class CD,AP,ST,HUD,AUD darkNode
    class BUF,RC,VS,FS,PP accentNode
```

</details>

<br>

---

<br>

## 04. Core Engineering Subsystems

### A. Bio-Catoms Programmable Matter (`Float32Array` & Vertex Shaders)
The airframe is composed of **15,000+ programmable Bio-Catoms** rendered in a **single WebGL draw call** (`Custom Points` / `Instanced Rendering`) to eliminate CPU-to-GPU draw overhead.

* **Multi-Target Attribute Buffers:** Each particle stores three pre-computed target positions inside tightly packed `Float32Array` buffer attributes:
  * `aPosSphere`: Balanced spherical equilibrium for hover and low-velocity standby regimes.
  * `aPosHypersonic`: High-fineness, sharp delta-wing waverider geometry optimized for **Mach 5+** shockwave riding.
  * `aPosOrbital`: Expanded, zero-gravity quantum collector lattice deployed in exoatmospheric flight.
* **Organic Shader Morphing:** Inside the Vertex Shader, transitions between buffer targets are driven by cubic `smoothstep` interpolation layered with **3D Simplex Noise**, giving the programmable matter fluid, swarm-like biological cohesion during structural reconfiguration.
* **Interactive 3-Second Self-Healing:**
  * Clicking any region of the hull fires a Three.js `Raycaster` that projects the 3D collision coordinate into the shader uniform `uImpactPoint`.
  * Catoms within the blast radius violently scatter outward along perturbed normals while `uHealProgress` resets to `0.0`.
  * Over a deterministic **3.0-second recovery window**, `uHealProgress` interpolates back to `1.0`—re-converging scattered catoms into formation while shifting particle emission from **damage-red** back to **bio-cyan**.

<br>

### B. Casimir Quantum Vacuum Drive & Aerophysics
Propulsion and flight-regime transitions are governed by two coupled TypeScript simulation modules:

* **Casimir Quantum Drive (`casimirDrive.ts`):** Models negative vacuum energy thrust generated across nanoscale quantum cavity arrays:

$$T = k \cdot \frac{A}{d^4}$$

  where $d$ represents quantum plate separation in **nanometers**, $A$ denotes the effective active Bio-Catom array area, and $k$ encapsulates the Casimir force coupling constant.

* **Exponential Atmospheric Density (`aerophysics.ts`):** Models barometric thinning across altitude $h$ relative to scale height $H$ and sea-level reference density $\rho_0$:

$$\rho = \rho_0 e^{-h/H}$$

  When computed atmospheric density $\rho$ crosses below the upper-atmosphere threshold, the physics engine automatically dispatches a structural morph command from **Hypersonic Waverider** (`aPosHypersonic`) to **Orbital Spacecraft** (`aPosOrbital`).

<br>

### C. Organoid Neural Core (Bio-Neural SVG HUD)
* **Synaptic Perimeter Architecture:** Delicate, branching SVG neural fibers frame the viewport edges, acting as a living diagnostic nervous system for the vessel.
* **Reactive Damage Telemetry:** Upon hull impact (`uImpactPoint` trigger), the synaptic paths immediately surge from calm **bio-cyan** (`#00f5d4`) to high-alert **orange-red**, pulsing in sync with the 3-second structural regeneration cycle until integrity is restored.
* **Zero-Overhead DOM Pipeline:** Rather than triggering React state updates 60 times per second, a dedicated `requestAnimationFrame` subscriber reads `useAetherStore.getState()` and mutates SVG `stroke-dashoffset`, opacity, and numeric readouts directly on cached DOM references.

<br>

### D. Procedural Web Audio Engine (`proceduralSynth.ts`)
Project AETHER-X ships with **zero external `.mp3` or `.wav` audio files**. All acoustic feedback is synthesized mathematically in real time via the native **Web Audio API**:

* **Thrust-Modulated Quantum Hum:** Two slightly detuned low-frequency sine oscillators (**45 Hz** and **47 Hz**) produce a rich **2 Hz binaural beating** sub-harmonic hum whose gain and pitch bend dynamically with Casimir thrust output $T$.
* **Morphing & Impact Resonance:** Filtered white/pink noise routed through a resonant `BiquadFilterNode` (`bandpass`) sweeps frequency cutoffs during programmable-matter morphs and hull self-healing cycles to create an organic-metallic acoustic signature.

<br>

### E. Post-Processing & High-Velocity Camera Optics
* **Selective Bloom (`@react-three/postprocessing`):** Luminance thresholding isolates high-energy quantum drive emitters, plasma leading edges, and damaged catom clusters so only active energy sources bloom without washing out HUD legibility.
* **Mach-Driven Camera Shake & FOV Warp:** Micro-oscillations scale with aerodynamic dynamic pressure, while the perspective camera dynamically widens its Field of View (**FOV**) from **45°** at subsonic speeds up to **75°** once velocity exceeds **Mach 10**, amplifying relativistic speed perception.

<br>

---

<br>

## 05. Repository Structure

```text
project-aether-x/
├── src/
│   ├── physics/
│   │   ├── casimirDrive.ts        # Negative vacuum energy thrust: T = k * (A / d^4)
│   │   └── aerophysics.ts         # Exponential density drop: rho = rho_0 * e^(-h / H)
│   ├── shaders/
│   │   ├── catomVertex.glsl       # smoothstep morphing, 3D Simplex Noise & impact scatter
│   │   └── catomFragment.glsl     # Bio-cyan <-> damage-red uHealProgress emissive shading
│   ├── scene/
│   │   ├── BioCatomsSystem.tsx    # 15,000+ particle Float32Array single-draw-call mesh
│   │   ├── ImpactRaycaster.tsx    # 3D click intersection -> uImpactPoint & 3s heal timer
│   │   └── PostFXRig.tsx          # Selective Bloom, camera shake & 45°->75° Mach 10 FOV warp
│   ├── audio/
│   │   └── proceduralSynth.ts     # Zero-asset 45Hz/47Hz sine hum & bandpass morph synth
│   ├── hud/
│   │   └── OrganoidNeuralHUD.tsx  # Synapse SVG telemetry driven by useAetherStore.getState()
│   └── store/
│       └── useAetherStore.ts      # Decoupled simulation state & transient telemetry store
└── package.json
```

<br>

---

<br>

## 06. 4-Week Implementation Sprint

- [ ] **Week 1 — Core Setup & Morphing Shaders**
  - [ ] Initialize TypeScript + Three.js / React Three Fiber canvas and `useAetherStore` transient state store.
  - [ ] Generate `Float32Array` attribute buffers (`aPosSphere`, `aPosHypersonic`, `aPosOrbital`) for **15,000+** Bio-Catoms in a single draw call.
  - [ ] Implement custom GLSL Vertex & Fragment shaders with cubic `smoothstep` transitions and `3D Simplex Noise` displacement.

- [ ] **Week 2 — Casimir Physics & Altitude Sky Shader**
  - [ ] Implement `casimirDrive.ts` ($T = k \cdot \frac{A}{d^4}$) with nanometer plate separation $d$ and array area $A$ controls.
  - [ ] Implement `aerophysics.ts` ($\rho = \rho_0 e^{-h/H}$) with automated Hypersonic-to-Orbital structural morphing at the upper-atmosphere density threshold.
  - [ ] Build the altitude-reactive atmospheric scattering sky shader transitioning from tropospheric blue to orbital void.

- [ ] **Week 3 — Raycaster Self-Healing & Web Audio Synth**
  - [ ] Wire Three.js `Raycaster` click detection to inject `uImpactPoint` and trigger radial catom scatter + 3-second `uHealProgress` recovery (`damage-red` → `bio-cyan`).
  - [ ] Build `proceduralSynth.ts` with detuned **45 Hz / 47 Hz** sine oscillators for thrust-modulated Quantum Hum and bandpass-filtered noise for morph resonance.

- [ ] **Week 4 — Organoid SVG HUD, Bloom & Vercel Deployment**
  - [ ] Build the synapse-inspired **Organoid Neural HUD** with direct DOM/SVG updates via `useAetherStore.getState()` (zero React Virtual DOM overhead) and bio-cyan/orange-red impact pulsing.
  - [ ] Integrate `@react-three/postprocessing` Selective Bloom, dynamic Camera Shake, and **45° → 75°** FOV warping beyond **Mach 10**.
  - [ ] Profile 60 FPS frame budgets across desktop/mobile GPUs and deploy production build to Vercel.

<br>

---

<br>

<div align="center">
  <sub><strong>PROJECT AETHER-X</strong> · Real-Time 3D Programmable Matter, Aerophysics & Quantum Propulsion Simulation</sub>
</div>