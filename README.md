# Realistic Water – Interactive 3D Ocean & Atmospheric Simulation

An interactive real-time ocean simulation built with **Three.js-independent WebGL2 rendering**, custom GLSL shaders, FFT-based wave generation, physically inspired water optics, and procedural atmospheric effects.

The project creates a dynamic ocean environment with realistic water movement, reflections, sky illumination, clouds, storms, underwater caustics, and interactive surface disturbances.

## Project Overview

Realistic Water is a browser-based 3D ocean and environment simulation designed to explore the visual and computational aspects of water rendering.

Instead of relying on a pre-built ocean model, the project uses custom GPU shaders and mathematical models to generate ocean waves, simulate surface interactions, calculate lighting effects, and render the surrounding atmosphere.

## Live Project

**GitHub Repository:**  
https://github.com/ishanmall/Realistic-Water

## Key Features

### 1. FFT-Based Ocean Wave Simulation
- Generates ocean waves using Fast Fourier Transform (FFT).
- Uses multiple wave cascades to represent large, medium, and small wave patterns.
- Implements a JONSWAP-based ocean wave spectrum.
- Supports wind-driven waves and adjustable swell.
- Calculates wave displacement, surface derivatives, and foam generation.
- Produces continuously evolving ocean movement through GPU computation.

### 2. Realistic Water Rendering
- Dynamic water surface displacement.
- Screen-space and procedural reflection effects.
- Fresnel-based reflection and refraction.
- Physically inspired water surface lighting.
- Specular highlights and sunlight glints.
- Procedural foam and wave details.
- Depth-dependent underwater colour and light absorption.

### 3. Atmospheric and Sky Rendering
- Procedural sky generation using atmospheric scattering approximations.
- Dynamic sunlight and moonlight.
- Volumetric cloud rendering.
- Procedural cloud formations and lighting.
- Atmospheric haze and horizon effects.
- Night sky and star generation.
- Sun and moon visual representations.

### 4. Underwater Effects
- Dynamic underwater caustics.
- Light absorption and scattering.
- Depth-dependent underwater illumination.
- Sand seabed appearance.
- Simulated light shafts beneath the water surface.

### 5. Interactive Ocean Environment
- Click and drag on the ocean to generate water ripples.
- Drag across the surface to create additional disturbances.
- Rotate the camera by dragging.
- Zoom using the mouse wheel.
- Touch interaction support.
- Automatic interface hiding.

### 6. Environmental Controls

The simulation includes adjustable environmental parameters:

| Control | Function |
|---|---|
| Day | Changes the lighting to daytime |
| Sunset | Changes the lighting to sunset |
| Midnight | Switches to night conditions |
| Time | Adjusts the simulated time of day |
| Wind | Controls wind speed |
| Swell | Adjusts additional wave swell |
| Depth | Changes water depth |
| Salinity | Adjusts water salinity |
| Chl-a | Controls chlorophyll concentration |
| Storm | Enables storm conditions |
| Rotate | Automatically rotates the camera |
| Polarizer | Changes water reflection polarization |
| Biolum | Enables bioluminescent effects |
| Audio | Enables procedural environmental audio |
| Reset | Restores the default simulation settings |

## Technical Implementation

### Wave Generation

The ocean surface is generated using frequency-domain wave calculations.

The implementation uses:
- JONSWAP wave spectrum.
- Directional wave spreading.
- Frequency-domain wave evolution.
- Complex-number operations.
- Inverse FFT transformations.
- Multiple frequency cascades.

### Water Physics and Optics

The renderer incorporates mathematical models and approximations for:
- Fresnel reflection and transmission.
- Snell's law of refraction.
- Water refractive index.
- Light absorption.
- Light scattering.
- Wave surface normals.
- Surface reflection.
- Underwater caustics.

### Atmospheric Rendering

The sky system combines procedural techniques and physically inspired calculations for:
- Rayleigh scattering.
- Mie scattering approximations.
- Atmospheric optical depth.
- Volumetric cloud density.
- Sun and moon illumination.

### GPU Rendering Pipeline

The rendering system uses WebGL2 and custom GLSL shaders to perform intensive calculations on the GPU.

Major rendering stages include:
1. Ocean wave spectrum generation.
2. FFT-based wave transformation.
3. Surface displacement and derivative generation.
4. Foam and ripple simulation.
5. Underwater caustics generation.
6. Atmospheric and cloud rendering.
7. Ocean surface shading.
8. Rain and environmental effects.
9. Multi-level bloom processing.
10. Final colour grading and tone mapping.

## Technologies Used

| Technology | Purpose |
|---|---|
| JavaScript | Application logic |
| WebGL2 | GPU-based graphics rendering |
| GLSL ES 3.00 | Custom vertex and fragment shaders |
| HTML5 | Application structure |
| CSS3 | Interface styling |
| FFT | Ocean wave simulation |
| Mathematical Modelling | Wave, atmospheric and optical calculations |
| Web Audio API | Procedural environmental audio |

## Performance and Rendering

The project includes several performance-oriented techniques:

- Mobile-aware rendering quality.
- Adaptive render resolution based on frame rate.
- Multiple GPU render targets.
- Half-float and floating-point textures.
- Procedural geometry generation.
- Multi-level bloom rendering.
- GPU-based simulation updates.
- Configurable shader workload for mobile and desktop devices.

**Requirement:** A browser with WebGL2 support and compatible floating-point render targets.

## Project Structure

```text
Realistic-Water/
│
├── index.html
│   ├── User Interface
│   ├── WebGL2 Initialization
│   ├── GLSL Shader Programs
│   ├── FFT Wave Simulation
│   ├── Water Rendering
│   ├── Atmospheric Rendering
│   ├── Environmental Controls
│   ├── Audio System
│   └── Animation Loop
│
├── package.json
│
└── README.md
```

## Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/ishanmall/Realistic-Water.git
```

### 2. Open the project directory

```bash
cd Realistic-Water
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start a local development server

Since the project is primarily contained in `index.html`, you can use a local static server, for example:

```bash
npx vite --host
```

Open the local URL displayed by the development server in a WebGL2-compatible browser.

## Project Objective

The objective of Realistic Water is to develop an interactive ocean environment that combines GPU-based simulation, procedural graphics, wave mathematics, atmospheric effects, and water optics into a real-time browser experience.

It demonstrates how mathematical modelling and low-level GPU programming can be used to create complex natural environments without depending entirely on pre-built visual effects or simulation engines.

## Developer

**Ishan Mall**

- GitHub: https://github.com/ishanmall
- Portfolio: https://portfolio-b1973.web.app/

---

*Realistic Water is an experimental real-time graphics and environmental simulation project. Its physical models are approximations designed for interactive visualization rather than a complete scientific fluid-dynamics or atmospheric simulation.*
