# Zen Vortex

A lightweight, high-performance HTML5 Canvas interactive particle simulation. **Zen Vortex** generates a responsive mathematical gravity well that tracks user input (mouse or touch), drawing ambient glowing orbs into an orbital decay spiral before consuming them in a localized kinetic spark burst.


## Architecture

The simulation operates on a decoupled Update/Draw game loop architecture driving three primary structural components:

### 1. Vector Dynamics & Orbital Physics

The movement of the orbs relative to the vortex center ($x, y$) is governed by two acting forces combined with velocity degradation:

* **Gravitational Pull:** A directional vector force pulling the particle toward the core center.
* **Tangential Force:** A perpendicular vector added to the velocity component, producing the characteristic spiral/vortex trajectory.
* **Friction Coefficient:** A damping factor ($0.98$) applied per frame to bound maximum terminal velocity and stabilize the orbit.

### 2. Rendering Pipeline

* **Composite Blending:** Uses `ctx.globalCompositeOperation = 'lighter'` to create an additive neon glow effect when particles overlap.
* **Motion Trails:** Achieved by drawing a semi-transparent background (`rgba(5, 5, 8, 0.2)`) on each tick instead of clearing the frame completely via `clearRect()`.

### 3. Structural Breakdown

| Component | Logic | Rendering Strategy |
| --- | --- | --- |
| **Vortex Core** | Linear interpolation (LERP) toward target input vector. | Layered arc drawing with varying shadow blur dimensions. |
| **Orbs** | Edge spawning, physics update loop, rotation. | Instanced coordinate translation, matrix rotation, and square fill. |
| **Sparks** | Exploded particle array tracking a decay variable (`life`). | Shrunk exponentially using radius scale factors over time. |


## Features

* **Zero Dependencies:** Built entirely with raw, native HTML5, CSS3, and modern Vanilla JavaScript.
* **Responsive Engine:** Fully adaptive to viewport resizing with automated event reassignment.
* **Mobile Optimized:** Seamless Touch Event API bindings mapping to the gravity center coordinate matrix.
* **Sub-millisecond Compute:** Efficient Array splicing and single-pass canvas execution optimized for 60fps frame budgeting.
