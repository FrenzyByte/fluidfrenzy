---
title: Future Updates & Roadmap
permalink: /docs/future_updates_roadmap/
---


### Fluid Frenzy: 2026 Development Roadmap

The vision for 2026 is to push Fluid Frenzy beyond a standalone simulation and into a fully integrated environment fluid rendering system. Following the 1.4.0 release. I am shifting focus toward high-end rendering features and creating the fluid renderpipeline system where I create shared effects across all pipelines. 

These dates are based on when I believe implement these features but some may be sooner or later depending on what comes up. They may also be re-prioritized based on requests of users.

#### Roadmap Overview

| Status | Feature | Target | Description |
| :--- | :--- | :--- | :--- |
| 🟢&nbsp;**Implemented** | **Dynamic Light Caustics** | February 2026 | Project real-time light patterns onto the ground based on the surface waves of the fluid simulation. |
| 🟢&nbsp;**Implemented** | **Aquarium Mode** | February 2026 | Support for side viewing of the water surface. ***Added in v1.4.1*** |
| 🟢&nbsp;**Implemented** | **Hybrid Ocean System** | April 2026 | Integration of Gerstner or FFT wave math into the simulation for large open water visuals. ***Added in v2.0.0*** |
| 🟢&nbsp;**Implemented** | **GPU Clipmaps** | May 2026 | Optimization system using nested grids to simulate massive areas with high-detail localized around the camera. ***Improved and made more standard with the World Renderer in v2.0.0*** |
| 🟢&nbsp;**Implemented** | **Volumetric Fluid Lighting** | August 2026 | Underwater god rays that react to surface turbulence and provide depth-based light scattering. |
| 🟢&nbsp;**Implemented** | **Custom SSR** | August 2026 | A dedicated Screen Space Reflection implementation for the water shader to provide high-quality reflections in URP and Built-in. |
| 🟢&nbsp;**Implemented** | **Stylized & Toon Shaders** | October 2026 | Dedicated shaders for stylized looks, cel-shading, ink-outlines, and procedural toon foam patterns. |
| 🟢&nbsp;**Implemented** | **Surface Decals** | August 2026 | Stamp textures like lilypads onto fluid surfaces with optional flow mapping. |
| 🟢&nbsp;**Implemented** | **Dynamic Wetness Maps** | August 2026 | Residual shoreline wetness on terrain and custom materials after the fluid recedes. |
| 🟢&nbsp;**Implemented** | **Dynamic Lens Wetness** | August 2026 | A post-process effect simulating leftover film and drops on the camera lens after emerging from the fluid. |
| 🟢&nbsp;**Implemented** | **Velocity Helper** | October 2026 | Grass and mesh shaders that lean with simulation currents. ***Added in v2.0.4*** |
| 🟢&nbsp;**Implemented** | **Subsurface Bubbles** | December 2026 | GPU current particles: wisps and foam bubbles in the water volume. ***Added in v2.0.4*** |
| 🟢&nbsp;**Implemented** | **Editor-Time Simulation** | January 2027 | Run the simulation in the Scene View to preview behavior and erosion while designing levels. See [Edit Mode Preview](../simulation_debugger#edit-mode-preview). |
| 🟢&nbsp;**Implemented** | **Terraform Sculpting Tools** | February 2027 | Manual sculpting brushes to carve and shape the Terraform Terrain system directly in the editor. See [Terrain sculpting and painting](../terrain#terrain-sculpting). |
| 🟢&nbsp;**Implemented** | **Localized Moving Ripples** | March 2027 | High-detail ripples that follow a target for fine interaction around a player or camera. Visual overlay. Currently in beta. See [Fluid Ripple Zone](../fluid_simulation_components#fluid-ripple-zone). |
| 🟢&nbsp;**Implemented** | **Baked Surface Playback** | October 2026 | Capture one settled frame and play it back without a live solver. Height stays frozen. Flow mapping still scrolls. See [Baked Surface Playback](../setup#setup-baked-surface). |
| 🟢&nbsp;**Implemented** | **Multiplayer hooks** | October 2026 | Host-authoritative solver snapshots and a shared clock for late join. Beta. Fluid Frenzy does not ship a netcode library. See [Multiplayer Support (Beta)](../third_party_support#multiplayer-support). |
| 🟢&nbsp;**Implemented** | **Fluid Floater Volume** | 2027 | Leaves, ice, or trash that sit on the water and ride the current. See [Fluid Floater Volume](../fluid_rendering_components#fluid-floater-volume). |
| 🟢&nbsp;**Implemented** | **Paint Initial Fluid** | 2027 | Paint the Initial Fluid Height texture in the Scene View with the same brushes and data asset as terrain sculpting. See [Paint initial fluid](../fluid_simulation_components#paint-initial-fluid). |
| 🟡&nbsp;**Planned** | **Placeable Shore Waves** | 2027 | A Shore Wave modifier. A short force walks from where you place it toward shore, then snaps back. |
| 🟢&nbsp;**Implemented** | **Auto Unity Terrain** | November 2026 | Place one simulation across Unity Terrains and it copies every tile that overlaps its bounds into one heightmap. |
| 🔎&nbsp;**Research** | **Surface <> Particle Blending** | March 2027 | Secret tech. |
| 🔎&nbsp;**Research** | **Unity Terrain Terraforming** | 2027+ | Support for the native Unity Terrain system to be permanently eroded and terraformed by the fluid simulation. |

#### Upcoming Feature Breakdown

**Dynamic Light Caustics**
I am finishing up a system that allows you to project light patterns onto the terrain and objects beneath the fluid. It samples the fluid simulation data and projects textures and waves based on the depth, velocity and surface normals, creating sharp dancing patterns that move in sync with the waves.

**Aquarium Mode**
This mode is specifically for side-on viewing. I am adding support for the fluid profile, ensuring that when you look at the fluid from the side you still see water.

**Hybrid Ocean System**
I am integrating Gerstner or FFT wave functions into the existing simulation. This allows for deep-sea visuals on a massive scale. The waves aren't just visual, I plan to make them work with the shallow water equations so that waves that go over terrain will leave water to flow away naturally.

**Volumetric Fluid Lighting**
I want to enhance the underwater experience by adding volumetric light shafts. These rays shimmer and break apart as they pass through the surface waves, creating a realistic god ray effect that reacts to the fluid's motion.

**GPU Clipmaps**
To support larger environments, I am implementing a new surface rendering system that will allow multiple simulations to be in one rendering surface. This ensures the simulation is always highest resolution near the camera. As you move, the detail follows you, while distant fluid is simulated at a lower frequency to save performance. Currently there is already the GPU-LOD system but this system is not as good for streaming in simulation data like clipmaps are. Some research needs to be done to see what is possible and if this is viable.

**Custom Screen Space Reflections (SSR)**
URP and Built-in now include a dedicated SSR pass in the Fluid Frenzy render pipeline. It ray marches the scene color buffer using fluid depth and a surface-normal prepass, and can be combined with planar reflections. Enable it on [Water Surface](../fluid_rendering_components#water-surface) or [Water World Renderer](../fluid_rendering_components#water-world-renderer), then set **Surface Reflections** on the water material.

**Stylized & Toon Shaders**
I am adding a dedicated set of shaders for projects with an stylized or cartoon look. This includes cel-shading, ink outlines, and procedural toon-foam patterns that react to the simulation's movement.

**Surface Decals**
[Fluid Decal Renderer](../fluid_rendering_components#fluid-decal-renderer) stamps textures onto water or lava inside a world-space projector. Enable flow mapping to advect the decal with simulation velocity, for example lilypads drifting downstream.

**Velocity Helper**
[Current Displacement Shaders](../using_shadergraph#current-displacement-shaders) lean grass and meshes with the simulation current. Use the grass graphs for terrain details and the mesh graphs for seaweed. The **FluidCurrentDisplace** Shader Graph node is the same bend used by those materials.

**Dynamic Wetness Maps**
This feature provides a shader hook for your environment materials. When the fluid level rises and then recedes, the terrain and objects will appear darker and more reflective (wet) before gradually drying out over time, creating a more realistic shoreline.

**Dynamic Lens Wetness & Wipers**
I am developing a post-process effect that simulates a wet lens when the camera emerges from being submerged. I am also thinking about adding droplets that will form and run down the screen similar to  racing games where movement speed causes water to streak or wipers push them way on the windscreen of the car.

**Subsurface Bubbles**
[Current Particles](../fluid_rendering_components#current-particles-effect) draw GPU wisps and foam bubbles in the water volume. Enable them on [Water Surface](../fluid_rendering_components#water-surface) or [Water World Renderer](../fluid_rendering_components#water-world-renderer), independently of [Underwater Effect](../fluid_rendering_components#underwater-effect).

**Editor-Time Simulation Preview**
You can run the fluid simulation directly in the Unity Scene View without hitting the Play button. This makes it much easier to place obstacles, modifiers, and sources by seeing how the fluid reacts to your changes in real-time. See [Edit Mode Preview](../simulation_debugger#edit-mode-preview).

**Terraform Sculpting & Erosion Tools**
You can sculpt [Simple Terrain](../terrain#simple-terrain) and [Terraform Terrain](../terrain#terraform-terrain) in the Scene View. Raise, Lower, Smooth, Sharpen, Set, Min, Max, and Slippage paint height layers and splat. See [Terrain sculpting and painting](../terrain#terrain-sculpting). 

**Localized Moving Ripples**
[Fluid Ripple Zone](../fluid_simulation_components#fluid-ripple-zone) and [Fluid Ripple Impulse](../fluid_simulation_components#fluid-ripple-impulse) add a moving patch of extra ripple height around a target. This is a visual overlay. It does not change the simulated water column. The feature is currently in beta.

**Multiplayer hooks**
[Multiplayer Support (Beta)](../third_party_support#multiplayer-support) lets a host send solver state to a late joiner and keep a shared clock afterward. Foam, particles, and wakes stay local. You still send the snapshot bytes and gameplay events with your own netcode. The feature is currently in beta.

**Fluid Floater Volume**
[Fluid Floater Volume](../fluid_rendering_components#fluid-floater-volume) places many copies of one mesh on wet water inside a box or a circle. They follow the water height and can drift with the current. It is URP only.

**Paint Initial Fluid**
Paint the starting water in the Scene View with the same brushes as [Terrain sculpting and painting](../terrain#terrain-sculpting). Raise, Lower, Smooth, Set, Min, and Max write the [Initial Fluid Data](../fluid_simulation_components#paint-initial-fluid) heightmap. A stroke is one undo step and the asset saves with the scene. Stop [Edit Mode Preview](../simulation_debugger#edit-mode-preview) before painting. See [Paint initial fluid](../fluid_simulation_components#paint-initial-fluid).

**Placeable Shore Waves**
[Shore Wave](../fluid_modifiers#fluid-modifier-shore-wave) is the first version. Place it in the water and aim it up the beach. A short force walks forward from that spot, then snaps back. [Fluid Modifier Waves](../fluid_modifiers#fluid-modifier-waves) push octaves across the whole simulation. [Ocean FFT Coupling](../fluid_simulation_components#flow-fluid-simulation) does that for a whole tile and needs a world renderer.

**Auto Unity Terrain**
Set Terrain Type to Auto Unity Terrain on the [Fluid Simulation](../fluid_simulation_components#fluid-simulation). Place it across several Unity Terrains, including a 3×3, and it copies every tile that overlaps its bounds into one heightmap. Leave the Unity Terrain field empty. Set Dimension to the full area. The simulation position is the center. Those tiles should share Terrain Height and base height. The bottom-left tile supplies that height scale. Rendering still samples that one heightmap. Detail is the simulation cell count spread over the whole area, not each terrain heightmap. Update Ground Every Frame copies every overlapping tile again each frame. Use Terrain Type Unity Terrain when the simulation should stay on one assigned tile.

**Surface <> Particle Blending**
Secret tech.

**Baked Surface Playback**
[Baked Surface Playback](../setup#setup-baked-surface) freezes one frame of height and velocity. Flow mapping still animates the surface. Use this for low-end, VR, or any scene that wants the Fluid Frenzy look without the solver. This is implemented.

**Native Unity Terrain Terraforming**
My long term goal is to bring the terraforming, erosion, and liquification features to the native Unity Terrain system. This will allow Fluid Frenzy to permanently modify and carve the standard Unity terrain at runtime. This might require the new Unity Terrain system if/when it comes out.

---

#### Old Roadmap

- **Custom shader support:** Enable developers to create and implement custom shaders for the fluid simulation and rendering, providing more options for visual effects. ***Feature added in v1.2.18***
- **Tiled Simulations:** Allow neighboring simulations to interact with each other. The purpose of tiled simulations is to create bigger simulation areas where simulations that are too far away can be disabled. ***Feature added in v1.0.6***
- **Simulation Regions/Domains:** 
Allow only parts of the terrain to interact with the simulation, creating smaller simulations within a terrain instead of the full terrain being used by automatically grabbing the correct area of the source terrains. ***Feature added in v1.2.1***
- **HDRP Support:** Beta support for HDRP haas been  Shaders for HDRP have been added and a special mode for using it with the [HDRP Water System](../fluid_rendering_components#hdrp-water-system). ***Feature added in v1.2.8.***
- **Underwater Rendering:** Enable rendering features like underwater rendering when the player/camera goes below the water. ***Feature added in v1.3.6***
- **Aquarium Mode:** Support for side viewing of the water surface. ***Feature added in v1.4.1***
- **Hybrid Ocean System:** Integration of Gerstner or FFT wave math into the simulation for large open water visuals. ***Feature added in v2.0.0***
- **GPU Clipmaps:** Optimization system using nested grids to simulate massive areas with high-detail localized around the camera. ***Improved and made more standard with the World Renderer in v2.0.0***
