---
title: Changelog
permalink: /changelog/index/
redirect_from: /changelog/index.html
---
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.8] - 2026-12-24

### Changed
- Rendering: Water refraction uses **IOR**. 1 leaves the view unbent. 1.333 is water.
- Rendering: Water reflection uses **Reflection IOR**. 1.333 is water.
- Rendering: The sun highlight on water uses a sun disk.
- Rendering: **Ray March Steps** goes up to 16. The default is 16. **Mirror Side Misses** is removed.

### Fixed
- Rendering: Screen space reflections missed the scene and streaked. They hit again.
- Samples: The World sample aims the sun at the skybox sun.
- Simulation: Terraform layers 5-8 failed to add, slump, erode, liquify, and solidify.
- Simulation: Terrain slid off the map edge.
- Simulation: Hydraulic erosion runs on fluid 1. It turns off when another fluid is present. Height rounding no longer loses mass.
- Simulation: **Mix Scale** used more fluid than the cell held.
- Simulation: Contact and liquify deleted thin terrain layers. Liquify could add fluid after the layer was gone.
- Simulation: Terraform Layer crashed on a plain Simple Terrain.
- Simulation: Terraform Modifier sampled stacked terrain from the wrong texture.
- Simulation: Open borders sampled terrain half a texel off.
- Simulation: Flux tiled simulations skipped foam, heat, and wetness at the shared edge.

## [2.1.7] - 2026-12-22

### Changed
- Rendering: Local ripples and the fluid color field use a dynamic branch. This will make Unity compile fewer shader variants.

### Fixed
- Rendering: Wet terrain, Terraform Terrain, and the sample sphere shaders compile on Unity 6.7.

## [2.1.6] - 2026-12-20

### Added
- Simulation: **Shore Wave**. Place it in the water and aim it up the beach. A short force walks forward, then snaps back. **Fade Distance** eases the push in and out. **Delay** keeps a line of waves from starting together. Add it from **GameObject > Fluid Frenzy > Modifiers > Shore Wave**.
- Simulation: **Fluid Channels** on fluid modifiers. A modifier only affects overlapping simulations that share a channel.
- Simulation: Flow and Force on a Fluid Modifier Volume have a **Layer**.
- Rendering: **Above Water Height** on Wet Lens. Drops fade in while the camera is just above the water.
- Editor: **Copy** and **Paste** on Ocean FFT Coupling. The clipboard lasts until Unity closes.
- Samples: **Terraform World**. A terraform scene with an ocean around it. It uses FFT, so it does not run in WebGL.

### Changed
- Samples: River uses Mesh Renderer again. Terraform samples turn current particles off.

### Fixed
- Rendering: Screen space reflections broke, streaked, and missed the underwater view. They draw again, above and below the water.
- Rendering: Planar reflections were missing from player builds. Water, Stylized Water, and Toon Water keep that pass in the build.
- Rendering: Ocean reflections used the wrong tangent, so the bright and dark sides did not match.
- Rendering: In Play Mode the Scene view faded GPULOD from the editor camera, so the splits did not match the game view. The fade now follows the game camera.
- Simulation: Flow foam spiked at the edge when velocity was sampled past the border.
- Editor: Player builds stalled for many minutes while the Shader Stripper walked Water variants. That pass finishes quickly again.

## [2.1.5] - 2026-12-12

### Added
- Rendering: **Fluid Floater Volume**. Many copies of one mesh sit on the water and drift with the current. URP only.
- Samples: The River sample includes leaves on the water.

### Changed
- Samples: River foam is lighter and fades sooner. Diffusion, shallow foam, and turbulence are lower, and the water scatters a little foam.

### Fixed
- Simulation: Breaking-wave foam and splashes appeared on bumps in the bed. They now follow the water surface, so a bump in the ground is not a wave. A cliff face still does not count as a wave.
- Samples: On Unity 6, sample scenes missed the render pipeline when it was set on the quality level, so materials were not upgraded. They upgrade again.

## [2.1.4] - 2026-12-01

### Added
- Editor: **Paint initial fluid** in the Scene View. Raise, Smooth, Set, Min, and Max write **Initial Fluid Data**. Press **Migrate into Initial Fluid Data** to copy a legacy Initial Fluid Height texture.
- Editor: **Simulation Grid**. The grid icon draws the surface this simulation will render, as a wireframe colored by triangle normal. It includes obstacles and follows them as you move them.
- Simulation: **Auto Unity Terrain**. One simulation can cover several Unity Terrains. It copies every overlapping tile into one heightmap, including a corner where four terrains meet. Those tiles should share Terrain Height and base height.
- Simulation: **Mask** on Fluid Modifier Waves. A texture in simulation UV multiplies the wave force. The red channel is used. White keeps the wave. Black removes it.

### Changed
- Rendering: Stacked fluid shores are softer. Coverage along a stacked edge is a 3x3 average. Side-by-side fluids and dry cells stay on the center sample.
- Rendering: Built-in screenspace refraction shrinks with distance. A far wave no longer smears across the screen.
- Editor: The Fluid Simulation **Paint** tab and Level Design **Sculpt Mode** switch together. Sharpen and Slippage stay off while a Fluid Simulation is selected.

### Fixed
- Rendering: Stacked shores left holes where the soft mask crossed from water into lava. The fluid that owns the cell keeps a solid edge.
- Rendering: HDRP Scene view punched holes in the water. The prepass depth stayed on the camera, so the water was tested against itself.
- Rendering: HDRP turned the transparent depth prepass back on for refractive water after the material turned it off. The pass stays off.
- Rendering: HDRP GPULOD stalled the GPU when the Scene view was open during Play Mode or Edit Mode Preview. The Scene view no longer refines the game camera's quadtree.
- Rendering: HDRP lava and underwater particles did not draw. They render again.
- Rendering: HDRP Terraform Terrain compiles on Unity 6000.85.

## [2.1.3] - 2026-11-21

### Added
- Simulation: **Heat Layer**. An optional heat map for lava glow. Add it from **Add Layer** on the Fluid Simulation. The hot fluid writes heat and carries it with the flow. Heat follows how fast that fluid is moving, cools while the lava is still present, and can break up with drifting noise. Other fluids can cool it faster where they are deep enough.
- Rendering: URP and Built-in lava shaders sample the heat map. HDRP lava keeps the flow-speed glow. Without a Heat Layer, lava glow still follows flow speed.
- Rendering: Lava material presets. Classic is the dark ground-textured lava with a noise ground texture for emission. Hot, medium, and cool are textured ramps. Each of those also has a posterized version with hard color steps.
- Editor: **Export Heat LUT** on Lava Surface. Saves the Heat Gradient as a 128 by 1 PNG.
- Editor: **Export All...** in the Fluid Simulation debugger. Saves every available simulation buffer as an EXR.

### Changed
- Samples: Terraform Flow uses the Heat Layer. The lava material shows more of the heat.

### Fixed
- Simulation: **Conservative Rasterization** spiked thin obstacles above the mesh. A near-vertical bone stamped its top onto every texel it touched. The bake now keeps the highest point of the triangle that overlaps the texel.
- Editor: Editing a script during Play Mode crashed the editor when Unity recompiled. Simulations and renderers now shut down before the reload and start again after it.
- Samples: Mouse3D crashed when the domain reloaded during Play Mode. The sample cursor comes back after the reload.

## [2.1.2] - 2026-11-16

### Changed
- Rendering: Lava and sludge **Fade Height** now goes up to 1, the same as water. 

### Fixed
- Rendering: Multi-layer shores went hard against terrain after four fluid layers. The fluid that owns the cell keeps the soft shore again.

## [2.1.1] - 2026-11-12

### Changed
- Simulation: Flow simulations store velocity at half precision and skip absorb work when that edge has absorb off. Neighbour borders use fewer draws. Height and normals are packed once per frame, after the fixed steps.
- Rendering: Ocean FFT is about 15% cheaper.
- Rendering: **Shader Stripper** includes the current displacement grass and mesh graphs.

### Fixed
- Simulation: Adding a neighbour tile copied only part of the parent. The new tile now takes the parent's grid, heights, terrain source, layers, and surface, including detail waves, underwater, caustics, reflections, wet lens, and current particles.
- Simulation: Neighbour seams were one cell off. Fluid now lines up across the shared edge.
- Simulation: **Upsample** no longer turns a smooth heightmap into square steps.
- Simulation: Simple Terrain heightmaps that never went through the offset upgrade shifted the water mesh. The water sits on the ground again.
- Simulation: Wave foam treated steep ground as a breaking wave. Foam now follows the water surface, same as breaking-wave splashes.
- Simulation: Turbulence foam read the upstream cell. It now uses the flow leaving the cell.
- Editor: Scene View placement during Play Mode missed the ground in URP. The cursor hits the surface again.
- General: Terrain shaders, fluid decals, and the sample sphere shaders compile on Unity 7.

## [2.1.0] - 2026-11-01

### Added
- Simulation: **Four fluid layers**. One simulation can run up to four fluids. Set **Layer Count** from 1 to 4. Each fluid can have its own name, and modifiers can target any of them.
- Simulation: **Fluid stacking**. Fluids sit side by side until you stack them. Drag one onto another on the Stack board so water can sit on lava or sludge. A fluid can sit on more than one fluid below it.
- Simulation: **Mix pairs**. Every pair of fluids can mix on its own. Water and lava still turn into rock. Liquify and contact reactions work on every fluid.
- Rendering: **Sludge** shader for slime and other thick fluids, with a green preset. Assign it to a fluid layer and draw it under water so the water can refract it.
- Rendering: Current particles can be wisps, bubbles, or a mix of both. The mix is no longer tied to foam, and their speed follows the flow.

### Changed
- Simulation: The old Second Layer option is now **Layer Count**. Existing scenes stay on one or two fluids.
- Rendering: Player builds compile fewer unused shader variants.

### Fixed
- Rendering: Fluid on Terraform Terrain clipped through the ground instead of softening at the shore.
- Rendering: Water and lava in the same scene no longer overwrite each other's surface data.
- Rendering: Shader compile errors and warnings on Vulkan, older Shader Graph, lava, sludge, fluid decals, and the simulation shaders.

## [2.0.10] - 2026-10-17

### Added
- Simulation: **Multiplayer hooks (Beta)**. A shared clock and a solver snapshot so a late joiner can load the current flood, river, and carved terrain. You still pick the network library.
- Samples: **State Sync**. Two Flow simulations in one process that share a clock and copy a snapshot. It shows the multiplayer pattern. It is not a networked session.
- Simulation: **Baked Surface Playback**. Capture one settled frame with **Export Surface Bake...** and play it back on **Fluid Simulation Static** without a live solver. Height stays frozen. Static and StaticFast flow mapping still scroll along the baked velocity. Buoyancy and floaters can sit on the frozen field. HDRP Water Surface mode still needs a live simulation.
- Rendering: **Static** mode on Water Surface and Lava Surface. The surface reads a Fluid Simulation Static instead of a live solver.
- Editor: Shader stripping for **Toon Water** and **Stylized Water**.

### Changed
- Rendering: Detail-wave sampling is skipped beyond Displacement Wave Fade Distance.

### Fixed
- Simulation: Legacy border settings on Flow simulations now migrate when the scene loads.
- Editor: **Shader Stripper** no longer drops variants that strict shader matching still needs. The water instancing keyword is vertex-only, matching the other shaders. [Issue-62](https://github.com/FrenzyByte/fluidfrenzy/issues/62)

## [2.0.9] - 2026-10-10

### Added
- Simulation: **Fluid Ripple Zone** and **Fluid Ripple Impulse**. A small moving patch of extra ripple height that follows a target. Motion leaves a wake, and entering the fluid adds a splash.
- Simulation: **Fluid Modifier Path**. Place fluid along a path or push it using a path.
- Rendering: Circle, Hexagon, and Diamond shapes on **Fluid Decal Renderer**.
- Simulation: **Open Surface Layers** on Open (Surface Level) edges. Choose which fluid layers the edge holds. Defaults to Layer 1. [Issue-60](https://github.com/FrenzyByte/fluidfrenzy/issues/60)

### Fixed
- Simulation: Terraform Layer CopyFrom copies mix, deposit, and per-layer settings. Flux neighbour tiles copy the second fluid layer's outflow across seams. [Issue-61](https://github.com/FrenzyByte/fluidfrenzy/issues/61)
- Rendering: Incorrect sorting of fluid decals.
- Editor: Built-in RP Game view flashing black when resizing.
- Simulation: Fluid Modifier Waves error when swapping scenes.
- Simulation: `GetHeightBilinear` and Burst height readback.
- Editor: Volume preview is square in box mode.

## [2.0.8] - 2026-09-29

### Added
- Editor: **Terrain sculpting**. Paint Simple Terrain and Terraform Terrain in the Scene View or the inspector Paint tab. Raise, Lower, Smooth, Sharpen, Set, Min, Max, Slippage, splat paint, custom brushes, and undo.
- Editor: **Terrain Data** asset that stores heightmap and splatmap textures in the project.
- Editor: **Add Layer** on the Fluid Simulation inspector. Adds foam, flow mapping, wetness, erosion, terraform, or particle layers.
- Rendering: **Eight-layer terrain**. Up to eight stacked height layers. Layers 5–8 live on a second heightmap. **Eight Layer Mode** on the Terraform Terrain shader. WebGL stays on four layers. [Issue-57](https://github.com/FrenzyByte/fluidfrenzy/issues/57)
- Simulation: **Sediment Modifier**. Paints carried sediment on an Erosion Layer.
- Simulation: **Tint Water** on Erosion Layer and Terraform Layer. Carried sediment stains the water from each layer's **Sediment Color**. Off by default. [Issue-58](https://github.com/FrenzyByte/fluidfrenzy/issues/58)
- Simulation: **Conservative Flux** sediment transport on Flux simulations. Optional **Full Precision Sediment** to reduce rounding errors. [Issue-59](https://github.com/FrenzyByte/fluidfrenzy/issues/59)

### Changed
- Editor: Edit Mode Preview controls moved to a separate **Fluid Frenzy > Simulation Preview** overlay.

### Fixed
- Simulation: Flux dry cells (no water in either layer) use layer 1 velocity instead of layer 2.
- Simulation: FlowFluidSimulation command buffer error.
- Rendering: URP shader compile error. Unity 6.4 errors and warnings.
- Editor: Warnings when entering Play Mode.

## [2.0.7] - 2026-09-18

### Added
- Editor: **Edit Mode Preview**. Run the simulation in the Scene view without entering Play Mode from the toolbar, the Preview Simulation window, or the Fluid Simulation inspector. Preview pauses when the Unity Editor is unfocused, and Stop restores terraform and erosion terrain.
- Editor: **AI Skills** in `FluidFrenzy/AI/Skills/` so coding assistants can set up simulations, rendering, and buoyancy from the public API.
- Simulation: **Create** methods for spawning simulations, surfaces, modifiers, and obstacles from C#. See the documentation for the full API.
- Editor: GameObject menu entries under Fluid Frenzy for fluid modifiers, terrain modifiers, terraform modifiers, and procedural obstacles.
- Rendering: Lilypads fluid-decal prefab under `Runtime/Presets/Prefabs`.

### Changed
- Rendering: Created Water Surfaces and Water World objects use the Water layer. Planar reflection culling excludes the Water layer by default.
- Rendering: Current particles can meander off the XZ plane instead of staying flat.
- Editor: Terraform Terrain menu assigns a default heightmap and solid-red splatmap so the ground is not flat or missing layers without sample textures.

### Fixed
- Simulation: Copying RG/RGB sim height onto the terraform RGBA heightmap no longer treats missing alpha as a full top splat layer.
- Rendering: URP CommandBuffer execute warnings from Scene View cameras.

## [2.0.6] - 2026-09-16

### Fixed
- Rendering: Unity 6.5+ compile errors from obsolete `GetInstanceID()` in wet lens camera caches. Uses `GetEntityId()` on Unity 6.4 and newer.

## [2.0.5] - 2026-09-14

### Changed
- Rendering: Shader property IDs split into `FluidRenderingShaderProperties` so simulation and rendering can share IDs without duplication.
- Simulation: Profiler markers expanded across the simulation, including detail waves.

### Fixed
- Simulation: Texture-driven fluid writes (`SetFluidDepthTexture`, `AddFluid` with a texture, and the other texture mix/add APIs) no longer no-op or empty the layer because `_RemapRange` was unset. [Issue-56](https://github.com/FrenzyByte/fluidfrenzy/issues/56)
- General: Per-frame GC allocations from profiler sampler lookups, `Camera.allCameras`, world atlas, ocean FFT, and buoyancy sampling.

## [2.0.4] - 2026-09-13

### Added
- Simulation: **Fluid Floater** component that pins a GameObject to the fluid surface without buoyancy physics. Optional slope follow and current drift.
- Rendering: **Current Particles** on `WaterSurface` and `WaterWorldRenderer` (URP, HDRP, and Built-in). Current-aligned wisps and foam bubbles in the water volume, visible from above and below. Independent of Underwater Effects.
- Rendering: **Current Displacement** Shader Graph shaders for grass and meshes (`FluidFrenzy/FluidCurrentGrassLit`, `FluidCurrentGrassUnlit`, `FluidCurrentMeshLit`, `FluidCurrentMeshUnlit`) plus the `FluidCurrentDisplace` node.

## [2.0.3] - 2026-08-29

### Added
- Simulation: **Wetness Layer** wetness mask after fluid recedes. Simple Terrain, Terraform Terrain, and Unity Terrain wet shaders (`FluidFrenzy/BiRP/Terrain/Standard (Wet)`, `FluidFrenzy/URP/Terrain/Lit (Wet)`). ShaderGraph `SampleWetness` nodes.
- Rendering: **Wet Lens Effect** on `WaterSurface` and `WaterWorldRenderer` (URP, HDRP, and Built-in). Leftover water film and drops on the camera after leaving the fluid.

### Changed
- Rendering: Dynamic Gerstner detail-wave amplitude packing now uses RMS so Displacement Strength matches FFT mode. Divide your displacement height by 10 to get your old value back.

### Fixed
- Rendering: URP 2022 compile errors.
- Rendering: URP underwater effect over-resolving MSAA camera color.

## [2.0.2] - 2026-08-23

### Added
- Rendering: **Screen Space Reflections (SSR)** on `WaterSurface` and `WaterWorldRenderer` (URP and Built-in).
- Rendering: **Fluid Decal Renderer** component with `FluidFrenzy/FluidDecal` and `FluidFrenzy/FluidDecalLit` shaders (HDRP Shader Graph variants under `FluidFrenzy/HDRP/Decal`).

### Changed
- Rendering: Planar and screen-space reflection keywords are now driven from `WaterSurface` / `WaterWorldRenderer` reflection settings instead of the water material inspector.

### Fixed
- Rendering: HDRP compatibility fixes for water surface and fluid decal rendering.

## [2.0.1] - 2026-08-15

### Added
- Rendering: New **Stylized Water** and **Toon Water** shaders (`FluidFrenzy/StylizedWater`, `FluidFrenzy/ToonWater`) with planar reflections, detail waves, shadows, and Ocean FFT support.
- Rendering: New water material presets (hot spring, moonlit, peaty loch, river, swamp, stylized, and toon). Updated clear, ocean, tropical, murky, soft, and super clear.
- Rendering: Underwater Look Mode (Physical, Stylized, or Toon). Underwater volumetric godrays for URP and Built-in.
- Rendering: Lava shader improvements with layered emission, parallax, and occlusion. New lava texture set.
- Simulation: `FluidSimulationManager.WarmupSimulation` to pre-run the solver at startup.
- Simulation: **Unity Terrain Downsample** mode when the sim grid is lower resolution than the Unity terrain heightmap.
- Particles: **Distance Reference** on `FluidParticleGenerator` for top-down and follow-player distance culling.
- Samples: Shared **ThirdPersonCharacter** with swimming and splashes.
- General: CoreCLR auto static cleanup support on Unity 6+.

### Changed
- Rendering: Planar reflection optimization options on Water Surface and Water World Renderer. URP renderer ID and shadow toggle on reflection settings. Reflection and procedural particle path optimizations.
- Rendering: Underwater prepass samples wave normals from the normal map instead of screen-space derivatives (less sparkle and sawtooth at the water line).
- Rendering: Shadow sampling and shader keyword optimizations on water shaders when features are disabled.
- Rendering: Lava sample materials updated for the new lava look.
- Simulation: Optimized `FluidParticleGenerator` transform and distance-reference caching.
- Editor: Shader Stripper settings moved to their own Project Settings asset so changes reload reliably. Tooltips improved across water, lava, and simulation inspectors.
- Samples: River water look and sample shading tweaks. Sparkler polish.

### Fixed
- Rendering: Planar reflection edge mask. Enviro3 planar reflections and missing clouds.
- Rendering: URP overbright/bloom in aquarium-style water edge modes.
- Rendering: Planar reflection vs refraction mode interaction.
- Rendering: Mesh spikes in `FluidCreateRenderData` at wet/dry boundaries.
- Editor: Fluid Shader Stripper Project Settings not reloading after edits.
- Samples: Grand Canyon HDRP sample.
- General: Unity 6.7 compiler warnings and related cleanup.

## [2.0.0] - 2026-07-28

### Added
- Rendering: New **World Rendering** via `FluidWorldRenderer`. Multiple matching `FluidSimulation` tiles are packed into GPU atlases and drawn as one continuous GPULOD surface, so open water, coasts, and rivers can share a single water mesh.
- Rendering: New `WaterWorldRenderer` with underwater, caustics, and planar reflections for world surfaces (mirrors `WaterSurface` on single-tile renderers). Create via **GameObject > Fluid Frenzy > Water World Simulation**.
- Rendering: Cascaded **Ocean FFT** (JONSWAP) on world surfaces, with presets, multi-cascade displacement/choppiness, Jacobian foam, and distance fades.
- Simulation: **Ocean FFT coupling** on `FlowFluidSimulation` so ocean swell can drive local flow and height near shorelines (flow/height influence, coupling noise, depth and elevation fade bands).
- Simulation: New **per-side border** system. Each edge can be Closed, Open (Velocity), Open (Surface Level), or Neighbour, with optional absorb bands and per-edge velocity/level controls. Legacy `openBorders` migrates automatically.
- Simulation: Optional **simulation culling** to pause sims that are out of view or beyond a max distance (layers can keep updating when culled, e.g. flow mapping).
- Simulation: GPU `FluidBuoyancySampler` for combined SWE + FFT surface sampling (used by `FluidRigidBody` and gameplay such as swimming).
- Simulation: **Fluid Channels** so simulations and world renderers can be filtered independently (e.g. water vs lava worlds). Configure under Project Settings > Fluid Frenzy > Channels.
- Simulation: Foam **diffusion** based on neighbouring cells.
- Rendering: Separate **FFT foam** path (whitecaps from ocean Jacobian) composited with SWE foam, plus foam smoothness and water specular suppress on the water material.
- Rendering: **World UV Space** option on Water and Lava materials (tiling as repeats-per-meter, independent of simulation size).
- Rendering: Higher-quality subsurface scattering with fewer samples; underwater SSS matched to the water shader (including HDRP parity improvements).
- Particles: Ocean FFT awareness for spawn height/velocity on wave crests, with world-tile and elevation fade support.
- Particles: Start/end size over lifetime on fluid particle emitters.
- Flow mapping: `StaticFast` (2-phase) mode alongside the existing 3-phase `Static` mode; dynamic flow max-velocity clamp.
- Editor: Optional **Shader Stripper** project settings to strip unused world-atlas, ocean FFT, UV, flow, and related variants.
- Samples: New **World** sample with open ocean, coastal/river tiles, `WaterWorldRenderer`, FFT coupling, and foam/flow setup.
- Samples: Shared **FirstPersonCharacter** controller with swimming support for users to look at (used in the World sample).
- Rendering: Shadow support on the splash particle shader.
- Rendering: Water surface roughness control.

### Changed
- General: Minimum Unity version raised to **2022.3**.
- Simulation: Fluid mesh edge and normal packing improved to reduce sawtoothing along walls, coasts, and wet/dry boundaries; better handling when combining SWE tiles with ocean FFT rest height.
- Simulation: `FluidRigidBody` improved for open ocean, slam resistance, predictive sampling, advection controls, and FFT-aware SolidToFluid (less hull pop-through, relative vertical velocity with FFT).
- Simulation: SolidToFluid displacement scaled in m/s for more consistent boat wakes across timesteps.
- Foam: Generation and decay reworked for clearer FFT vs SWE control, exponential decay, and less jitter when updating per macro step.
- Rendering: Planar reflections use a more accurate oblique projection (higher quality, slightly more expensive); reflection resolution up to 2048.
- Rendering: Caustics support open-ocean/FFT sampling, half-resolution pass option, and no longer draw above the water surface.
- Rendering: Reduced shader keyword cost by removing foam, aquarium, and Unity-terrain keyword doublings where a cheap runtime check is enough.
- Rendering: HDRP world/GPULOD path aligned with URP (custom traverse pass, prepass offsets, particle/mesh rendering fixes).
- Editor: Fluid Frenzy Window menu consistency; Water World setup defaults tuned for open water.

### Fixed
- Rendering: HDRP terraform terrain ShadowCaster compile error (uses `UNITY_MATRIX_M` instead of `unity_ObjectToWorld`).
- Simulation: Fluid no longer stalls after moving from a Flux simulation into a Flow simulation.
- Simulation: Dynamic flow mapping with world-space UVs and when GPULOD is enabled on `FluidRenderer`.
- Simulation: Particle system bounds/culling and submerge checks when the simulation is offset from the origin.
- Simulation: More accurate `FluidSimulationObstacle` heightmap capture (cleaner obstacle footprints in the simulation).
- Simulation: Channels project settings no longer error on a fresh package import.
- Rendering: Displacement waves matching the prepass; debug shader mismatch with displacement waves.
- Rendering: Scene-view planar reflection and clip-plane errors.
- Rendering: Absorption path hue shift; foam binding when flow is toggled at runtime.
- Samples: River sample lighting/texture cleanup; sandbox lava surface and lava sphere material fixes.

## [1.4.7] - 2026-05-13

### Fixed
- Rendering: Unity 6.4 URP compile fixes.
- Rendering: Default detail waves to dynamic so newly added simulations do not look broken due to missing normalmap.

## [1.4.6] - 2026-04-19

### Added
- Rendering: Under Lava Rendering effect (similar to Underwater rendering, just for lava).

## [1.4.5] - 2026-04-18

### Added
- Rendering: Added a toggle for **Frustum Culling** to allow for better control over rendering performance.

### Changed
- Editor: Added `RenderPipelineAutoUpgrader.prefab` to scenes to automatically manage shared materials, such as sphere effects.
- Simulation: Optimized Fluid Particle Generator transform logic by calculating matrices in local space on the CPU once per frame, reducing overhead.

### Fixed
- Rendering: Fixed URP MSAA overbrighting issues caused by negative depth values.
- Rendering: Fixed MSAA issues on the Built-in Render Pipeline (BRP).
- Simulation: Fixed particle culling logic when the simulation is not positioned at the world origin.
- Simulation: Fixed behavior of moving obstacles on terraform terrain.
- Samples: Fixed a `Mouse3D` error that occurred when running the project in VR mode.
- Samples: Added fallback pool materials for environments where ProBuilder is not installed.
- Samples: Fixed shader compilation errors for spheres in URP when using the Resident Drawer.
- Samples: Fixed various material issues for rocks in URP.
- Editor: Fixed incorrect tooltips for volume blending settings.

## [1.4.4] - 2026-03-28

### Added
- Rendering: New **Detail Wave** system. This adds high-frequency surface ripples to the fluid using three modes: Baked (static), Flipbook (animated texture array), and Dynamic (procedural GPU math).
- Rendering: Support for **Simulation Time Scale**. The simulation can now be paused, slowed down, or fast-forwarded globally or per-simulation.
- Simulation: Added adjustable **Readback Speed** controls. Users can now choose how often the GPU fluid data is sent back to the CPU to balance performance and responsiveness.
- Editor: New **Detail Wave Generator** tool (Window > Fluid Frenzy > Detail Wave Generator). This allows you to design procedural wave patterns and export them as static textures or optimized Flipbook assets.

### Changed
- Rendering: Detail wave intensity can now be influenced by fluid velocity, making ripples calmer in still water and busier in fast-moving areas.

### Fixed
- Rendering: Moved prepass shader to the Resources folder to ensure the effect works correctly when the package is built.
- Rendering: Fixed HDRP and URP compilation errors.
- Rendering: Fixed an issue where the rendering scale didn't properly match the simulation scale in certain setups.
- Editor: Fixed UI indentation for FoldoutHeaders in the inspector.
- General: Cleaned up and shared code between the procedural and baked wave logic to reduce shader overhead.

## [1.4.3] - 2026-03-19

### Added
- Samples: Multi-layer version of RiverFlow scene with water and lava mixing.

### Fixed
- Simulation: Multi-Layered fluid and FluidRigidBody no longer clears second fluid layer.

## [1.4.2] - 2026-03-17

### Added
- Simulation: Support for initial fluid height on second layer.

### Fixed
- Editor: Render initial fluid height preview gizmo.

## [1.4.1] - 2026-03-14

### Added
- Simulation: Added frustum culling to the `FluidParticleGenerator` to improve performance and quality by focussing particle spawning to what is visible.
- Simulation: Added support for culling and fading particles when they are submerged.
- Simulation: New cascade logic to stagger particle emission based on distance.
- Rendering: Added optional 'skirt' rendering to `FluidRender` to hide gaps between the water mesh and geometry, particularly useful for "aquarium" views.
- Rendering: Added more granular controls for planar reflection smoothing.
- Rendering: Added new splash particle shader that behaves more like actual splashes with droplets, highlights, foam, and dissolving.

### Changed
- Rendering: Optimized the underwater rendering prepass. The system now uses a simplified near-plane mask, replacing the previous, more complex skirt rendering and volume-based checks for a significant performance increase.
- Rendering: Completely overhauled the waterline meniscus rendering for a more realistic and visually appealing effect. The new system includes improved refraction, reflection, specular highlights, and offers more granular artistic control.
- Simulation: Significantly improved the particle splash system with better default effects, improved velocity calculations, and more convincing behavior.

### Fixed
- Rendering: Fixed normal rotation in the Built-in Render Pipeline (BiRP).
- Particles: Corrected a padding offset in `FluidParticles` for more accurate particle positioning.
- Particles: Fixed an issue with SDF readback timeslicing to ensure data is valid before use.

## [1.4.0] - 2026-02-15

### Added

- Rendering: New Caustics system. Includes support for wave distortion, highlights, animated texture projection, flowmapping, triplanar mapping, and foam masking.
- Editor: Option to indent headers in the inspector for better UI inspector layout.
- Samples: Added HDRP version of the GrandCanyon scene and enabled caustics on the Pool sample.
- Samples: New FluidEventExample script to demonstrate FluidEventTrigger in the Pool sample.

### Changed

- Rendering: Major refactor of the rendering architecture into a unified FluidRenderPipeline (supporting URP/HDRP/BiRP). This optimizes the prepass, improves performance by skipping unused passes, and streamlines reflection handling. More work to be done on this in future versions.

### Fixed

- Simulation: Fixed issue where using erosion layer and obstacles simultaneously would cause a simulation reset.
- Simulation: Improved overshooting stability in the simulation loop.
- Rendering: Fixed MSAA issues and general stability in URP 2022.
- Rendering: Fixed flickering issues in the prepass mask.
- Rendering: Fixed fog rendering issues on HDRP water surfaces.
- Rendering: Fixed various compiler warnings related to GetTemporary and domain reloading.
- Samples: Fixed Mouse3D input support in HDRP.
- Editor: Improved header indentation logic and automatic formatting in the inspector.

## [1.3.8] - 2026-02-09

### Fixed
- Simulation: FluidEventTrigger now correctly reports the intended layer.
- Simulation: Fixed `conservativeRasterization` toggle functionality in FluidSimulationObstacle.
- Simulation: Obstacles now correctly support simulations that have been translated, rotated, or scaled.
- Simulation: Position, scale, and rotation support for MeshRenderer obstacles.
- Simulation: Fluid input now supports rotated simulations.
- Rendering: Resolved underwater rendering errors occurring in Unity 2022.
- Rendering: Fixed various URP-specific errors in Unity 2022.
- Rendering: Fixed `CopyMatchingPropertiesFromMaterial` compatibility for Unity 2021.3 versions prior to 2021.3.29.
- Rendering: [Issues-54] Applied clip offset correctly when using orthographic camera mode.
- Samples: Fixed compilation errors when the Input System plugin is not installed in the project.

## [1.3.7] - 2026-02-04

### Fixed
- Simulation: NullReference Exception when running FluxFluidSimulation in WebGL due to no compute shader support.

## [1.3.6] - 2026-01-11

### Added
- Rendering: Underwater effect to WaterSurface the handle submerged camera effects.
- Rendering: Underwater backface effect to `FluidFrenzy/Water` shader with physically correct Snell's Window when underwater looking up.
- Samples: Enabled Underwater rendering on Pool, River and RiverFlow samples.
- Editor: New obstacle shapes to the toolbar.

### Changed
- Rendering: Surface normals to Up vector when no fluid is in the cell.

### Fixed
- Simulation: Size of procedural shapes after new modes were added that broke some shape's default sizes.
- Rendering: Scattering now correctly takes into account the amount the water is absorbing.

## [1.3.5] - 2025-12-25

### Added
- Simulation: New procedural shapes for obstacles (including HexPrism and Wedge).
- Simulation: Improvements to `FluidSimulationObstacle` to behave more like standard Unity colliders.
- Simulation: Support for `conservativeRasterization` and `smoothRasterization` toggles on obstacles.
- Simulation: Option to continuously update the base ground every frame.
- Samples: Added sensitivity setting for the fly camera.
- Samples: Option to use raycasting for the surface cursor.
- Samples: Added new Pool sample that uses the FluidSimulation Layers option and a few objects.
- Samples: Added new Terraform sample that should the `TerraformModifier` feature by shooting lasers that melt terrain and solidify fluid.
- Samples: Added a compiler define to easily disable `Mouse3D` input.

### Changed
- Simulation: Refactored obstacle logic to improve extensibility for future shapes.
- Simulation: Increased the maximum allowable strength for the `TerraformModifier`.

### Fixed
- Simulation: Fixed procedural obstacles being placed in the wrong position.
- Simulation: Fixed constant camera spawning when `updateGroundEveryFrame` is enabled with layers.
- Simulation: Fixed erosion layer not correctly copying borders.
- Simulation: Fixed velocity difference calculation between solids and fluids.
- Simulation: Fixed `FluidSimulationInit` to correctly include all heights.
- Simulation: Corrected collision surface layer assignment.
- Rendering: Fixed alpha blending issues for `ProceduralParticleUnlit.shader` in URP when using ENVIRO3.
- Rendering: Fixed WebGL textures being flipped when using max blend.
- Rendering: Added missing depth bits assignment during RenderTarget (RT) creation.
- Input: Fixed `InputAlias` touch controls when using the new Input System.
- General: Resolved various compiler warnings for improved stability.

## [1.3.4] - 2025-12-13

### Added
- Simulation: New Terraform Modifier component added, supporting Solidify and Liquify operations.
- Editor: New Toolbar for quick level editting and adding modifiers and obstacles.
- Editor: 3D Icons for Modifiers

### Changed
- Editor: FluidVolumeGrid drawing method updated to render triangles for improved visualization.
- Editor: Simulation/Editor logic now only uses the height of the selected terrain for modification.
- Editor: Menu functions refactored to share UI logic with the new toolbar implementation.
- Documentation: Updated and match component documentation, tooltips and comments.

### Fixed
- Simulation: Error when doing runtime setup.
- Simulation: Fixed fluid height check by correctly including terrain height.
- Simulation: Fixed incorrect bounds and size for the obstacle box.
- Simulation: FluidSimulationObstacle being in the wrong place when using TerraformLayer.
- Simulation: Copy back splatmap with the correct offsets.
- Rendering: Fixed issue with incorrect splatmap copying after terrain modification.
- Rendering: Default water shader render queue in URP.
- Rendering: Fixed commandbuffer usage and missing shader properties.
- Editor: Added safety checks to FluidVolumeGrid.shader and FluidModifierVolumeEditor for improved stability.
- Editor: FluidVolumeGrid rendering issue by assigning a black texture instead of null.
- Editor: Fixed sphere radius calculation and visual size (was previously drawn too small).

## [1.3.3] - 2025-11-22

### Added
- Simulation: Remap range control to TerrainModifier.
- Simulation: Added MacCormack advection option to ErosionLayer to allow increased erosion stability.
- Rendering: Upsample option to Simple/Terraform Terrain to create smoother terrains if low bit depth heightmaps are used.
- Editor: Undo support for Simple/Terraform Terrain.
- Editor: HDRP Shader Stripping.
- Editor: Draw the LOD resolution in the GUI.
- Samples: New FossilFinder sample scene using the Erosion Layer.

### Changed
- Rendering: Use Texture2D instead of Sampler2D to make sure sampling is done in the correct floating point precision.

### Fixed
- Simulation: SedimentAdvection speed linked up so it works.
- Simulation: ErosionLayer Slippage stability on low timestep project settings.
- Simulation: [WebGPU] ErosionLayer terrain infinitly raising in.
- Simulation: [WebGL] Compute shader error with SolidToFluid feature.
- Simulation: Typo renamed GetNeartestFluidLocation3D to GetNearestFluidLocation3D

## [1.3.2] - 2025-11-11

### Added
- Samples: Support for the new Unity Input System if included.
- Samples: Complete sample setup overhaul and addition of the new Radial Menu system, including button background logic and button creation.
- Samples: Added the `SurfaceCursor` component for visual interaction.
- Samples: Implemented auto-building functionality for the Toolbar with background support.
- Samples: New sphere effects added to new materials.

### Changed
- Samples: Fluid simulation speed improved by reducing the number of iterations.
- Samples: Updated `SandboxTerrain.mat` to utilize the new texture array version.
- Samples: Optimized texture memory usage by resizing all textures.
- Samples: Visual adjustments to the terraform scene, including greener grass and improved splatmap aesthetics.
- Samples: Sliders now correctly set maximum size/volume limits.
- Samples: Simplification of the side user interface and improvements to the Toolbar.
- Samples: Simplified cursor selection setup; now configured via the configuration asset instead of requiring scene assignment.
- Samples: Fixed mouse sampling to only update when the mouse is moved if `onlyUpdateDepthOnMove` is enabled.

### Fixed
- Simulation: Fixed static input in flux simulation caused by a missing property.
- Simulation: Fixed an issue where colliders were ignoring certain masks on TerraformTerrain.
- Rendering: Fixed a TerraformTerrain Multi-layer turning black issue when there was no height data by ensuring the base layer always draws.
- Rendering: Fixed an issue with updating the neighbour copy.

## [1.3.1] - 2025-10-31

### Added
- Rendering: Support for COZY: Stylized Weather 3.
- Rendering: Third Party Fog support for particles.
- Rendering: ShaderGraph support for Third Party Fog.

### Changed
- Rendering: Refactored Third Party fog.

### Fixed
- Rendering: Use unmodified scene color for soft water edges instead of absorbed scene color.

## [1.3.0] - 2025-10-26

### Reimport the Samples if you encounter compile errors in the sample code.

### Added
- Simulation: Multi-layer terraforming. Control up to 4 Terraform/Erosion layers with each layer having a wide range of properties on how they interact with the fluid. See TerraformFlow for some examples.
- Simulation: Fluid Mixing controls to allow the user to decide which layer the mixed fluid turns into and which rate.
- Simulation: Added Liquify mode to Terraforming. Turn terrain into a fluid over time. For example melting snow.
- Simulation: Saving and loading of simulation data.
- Simulation: Terraform Modifier modes for add/set/max/min blend modes.
- Rendering: New Terraform Terrain shader which makes use of Texture2DArray to allow multiple layers.
- Editor: Texture Atlas Creator tool in Window > Fluid Frenzy menu which can be used to create a Texture2DArray for the new Terraform Terrain shader.
- Editor: TerrainModifierEditor to a cleaner inspector and gizmos previewing the effect of the modifier.
- Editor: Auto update code for ErosionLayer and TerraformLayer to initialize them with the new settings.

### Changed
- Simulation: Apply Fluid/Terrain input using ColorMask to reduce number of shader passes.
- Simulation: Disable Overshooting reduction by default.
- Simulation: Match advection of sediment to other advection effects like foam and flow.
- Rendering: Renamed old Terraform Terrain shader to Terraform Terrain(Single Layer).
- Editor: Moved Terraform/Erosion editors to the correct folder.
- Editor: Converted Falloff property to slider on Fluid and Terrain Modifiers.
- Samples: TerraformFlow has been updated with new Multi-layer terraform settings. Mud and snow has been added, as well as volcanic rock on lava contact.

### Fixed
- Simulation: Obstacle movement when using TerraformLayer/ErosionLayer causing fluids to shake violently for a few frames.
- Simulation: Padding when sampling velocity in hydraulic erosion and sediment advection.
- Simulation: Padding on Fluid Modifier input.
- Simulation: Texture source mode for Terrain Modifier.
- Rendering: SimpleTerrain sets Obstacle property to Texture2D.black to not add height of 1.

## [1.2.12] - 2025-09-28

### Reimport the Samples if you encounter compile errors in PlayerBoat.cs

### Added
- Simulation: New FluidRigidBody system that applies more physically correct splashes/wakes in the simulation and buoyancy/drag/lift to the RigidBody component.
- Simulation: FluidSimulationLoop which is a custom PlayerLoop that manages and updates the FluidSimulation.
- Simulation: Conservative rasterization pass to FluidObstacles to create a tighter fit around obstacles. Only used on platforms that support geometry shaders.
- Simulation: FluidDebugViewer script and prefab which can be dropped into the scene to have onscreen debugging.
- Samples: New PlayerBoat script that uses FluidRigidBody.

### Changed
- Simulation: Renamed the old FluidRigidBody to FluidRigidBodyLite as it is a simpler and lighter version more appropiate for Web and Mobile.
- Simulation: Removed option runInFixedUpdate from FluidSimulationSettings. Instead place it behind the FLUIDFRENZY_RUN_UPDATE scripting symbol.
- Simulation: Small optimizations to readback data calculation.
- Samples: Renamed PlayerBoat to PlayerBoatLite.

### Fixed
- Simulation: Obstacle->Fluid mismatch due to introduction of padding and tiling.
- Simulation: Fluid leaking when using FluxFluidSimulation with FluidWavesModifier.
- Simulation: Tiled simulation mismatch/seam when adding fluid on a border.
- Rendering: URP modes without color and depth buffers during planar reflections and screenspace particles.

### Fixed
- Simulation: Disable Terraform Mixing particles in WebGPU as there are bugs with Unity's experimental implementation of WebGPU.
- Simulation: Apply same fluid input in WebGL as in WebGL mobile, as Unity have not implemented fp32 blend modes correctly yet. [Issue-50](https://github.com/FrenzyByte/fluidfrenzy/issues/50)
- Rendering: Correct Terrain sampling during creation of Renderdata, fixing the broken normals. [Issue-50](https://github.com/FrenzyByte/fluidfrenzy/issues/50)

## [1.2.11] - 2025-08-10

### Added
- Simulation: Added support for fluid mixing when using Unity Terrain system. Terraforming is still not supported.

### Fixed
- Simulation: Disable Terraform Mixing particles in WebGPU as there are bugs with Unity's experimental implementation of WebGPU.
- Simulation: Apply same fluid input in WebGL as in WebGL mobile, as Unity have not implemented fp32 blend modes correctly yet. [Issue-50](https://github.com/FrenzyByte/fluidfrenzy/issues/50)
- Rendering: Correct Terrain sampling during creation of Renderdata, fixing the broken normals. [Issue-50](https://github.com/FrenzyByte/fluidfrenzy/issues/50)

## [1.2.10] - 2025-08-01

### Changed
- Simulation: Apply horizontal limiter to particles based on height change in waves.
- Simulation: Exposed UpdateTerrain function so the simulation can be refreshed with a updated Unity Terrain.
- Editor: Error when not settings are assigned to the FluidSimulation component.
- Samples: Convert Volcano sample to FlowFluidSimulation.

### Fixed
- Simulation: Flip Y sampling in Boundary Copy in OpenGL.
- Simulation: Closed border Boundary copy only copies single row of pixels, not all.
- Simulation: Allow FluidSimulation MeshCollider mode to capture meshes higher than 1000 meters.
- Simulation: Allow FluxFluidSimulation tiled simulation to work without Velocity Padding. It is still recommended to use the Velocity Padding for quality reasons.
- Simulation: Android precision issue preventing height from going higher than 32 meters when using low additive increments.
- Rendering: Non-Tiled texture sampling seam artefact on the edges of neighbouring terrains.
- Rendering: Water shader in URP VR mode.
- Editor: Disable drawing base GUI of FluidLavaShaderGUI.

## [1.2.9] - 2025-07-18

### Changed
- Simulation: Improve the velocity of the splash particles to match the scale of the simulation better.

### Fixed
- Rendering: URP + Unity 6000.1 Water.shader error for missing FORWARD_PLUS_SUBTRACTIVE_LIGHT_CHECK define.

## [1.2.8] - 2025-07-12

### Added
- Rendering: ShaderGraph support to allow users to create custom shaders. See the documentation for more information about the nodes.
- Rendering: [Beta] HDRP Support to Water Shader.
- Rendering: [Beta] HDRP Water System mode to the WaterSuface script to allow users to use the fluid simulation with the built-in HDRP Water System.
- Rendering: [Beta] HDRP Shaders for Lava, TerraformTerrain and ProceduralParticle using ShaderGraph.
- Rendering: Refraction Screenspace Absorption mode to water shader that behaves more like correct water absorption.

### Changed
- Rendering: Renamed Screenspace refraction mode to Screenspace Tint.
- Simulation: Improved edge detection when creating fluid simulation renderdata, reduces clipping on shallow edges.
- Simulation/Rendering: Rename FLUID_UNITY_TERRAIN keyword to _FLUID_UNITY_TERRAIN.
- Rendering: Renamed Flowmapping shader keywords.
- Rendering: Added common headers for TerraformTerrain so they can be re-used by users and shadergraph.
- Rendering: Added common headers for ProceduralParticle so they can be re-used by users and shadergraph.
- Rendering: Apply GPULOD Transform directly instead of overriding the unity_ObjectToWorld matrix.

### Fixed
- Simulation: Simulation delta time step check so that smaller steps can be done when possible.


## [1.2.7] - 2025-06-01

### Added
- Simulation: Tiling support for FlowFluidSimulation.
- Editor: Toggle for neighbour handles in sceneview.
- Editor: Buttons to Add and Disconnect FluidSimulation neighbours through the inspector.

### Changed
- Simulation: Improved tilling support in FluxFluidSimulation.
- Simulation: Remove requirement of scripting define to use tiled simulation logic.
- Simulation: Improved terrain unity initialization/copy by copying bordering pixels in seperate pass instead of scaling and repeating, improves the edges of the simulation.
- Simulation: FluidFlowSimulation open/closed borders is handled with custom blits, simplifies the main pass and allows more control for each border separately in the future.
- Simulation: Remove compute dependency so all logic is the same and works on each platform.

### Fixed
- Simulation: FlowFluidSimulation stability enhancements average using correct samples, was using bottom twice.
- Simulation: Hydraulic erosion with FlowFluidSimulation.
- Simulation: Fluid input on WebGL + IOS.
- Rendering: Foam layer sampling by using the correct 0 to 1 UVs.
- Rendering: ProceduralParticle shader compilation in BRP.
- Rendering: TerraformTerrain shader compilation in BRP.
- Editor: Gamma control in FluidSimulation debugger.
- Samples: Mouse3D in WebGL + URP.

## [1.2.6] - 2025-05-10

### Added
- Rendering: Curved World support on water, lava, particles, and terraform terrain shader.
- Simulation: Maximum bend mode to FluidModifierVolume Source mode.
- Simulation: Damping blend mode to FluidModifierVolume Flow and Force mode to dampen waves and velocity field.

### Changed
- Editor: Draw all modes of the FluidModifierVolume separately.

### Fixed
- Simulation: FluidFoamModifier adds foam to the correct channel.
- Simulation: FluidEventTrigger reporting of height and depth.
- Simulation: Add up to 2x2 downsample support to WebGL so it will match other platforms better.

## [1.2.5] - 2025-05-03

### Added
- Simulation: Mode to capture layers as a heightmap. The option allows you to select and setup a LayerMask to choose which objects should be rendered to the heightmap used for the fluidsimulation.
- Simulation: FluidModifierVolume blend modes for source and velocity. Choose between Additive, Set, and Minimum blendmode to have better control over the behaviour of the fluid simulation.
- Simulation: FluidModifierVolume source option to select which space to modify the fluid height in, World or Local space.
- Simulation: FluidModifierVolume Flow Texture support. Assign a Flowmap to Add or Set velocity to the fluid simulation.
- Simulation: Distance Field for finding and sampling the nearest Fluid Simulation location.
- Simulation: Fluid depth to FluidEventTrigger.
- Rendering: Water material presets.
- Rendering: URP Soft shadow support on water shader.
- Rendering: URP PlanarReflection Renderer ID support to set cheaper passes for planar reflection rendering.
- Rendering: Enviro3 Support in Planar Reflections.
- Editor: ShaderStripper to reduce the number of shader permutations. Reduces URP build time and size by 80%.
- Editor: FluidModifierVolume Flow visualizer by drawing arrows of the selected direction.

### Changed
- Simulation: Match Foam and Particle turbulence control so particles and foam can spawn similarly when the conditions and setup are met.
- Simulation: Remove a speed limiter from Particle Generator.
- Simulation: Optimized FluidRigidBody by caching transforms, position, rotation and reduces overal interfacing with the Unity Engine.
- Simulation: Optimized FluidSimulation Readback by caching transforms, rendertextures and other static data.
- Simulation: Removed Additive mode from FluidModifierVolume and replaced it with a Blend Mode option.
- Simulation: Use ClipHeight in FlowFluidSimulation like FluxFluidSimulation does.
- Simulation: Do not allocate the RAM for the CPU>GPU Readback when it is not enabled.
- Simulation: Match FluidRigidBody and FluidParticleGenerator advection.
- Rendering: Optimized the number of shader permutations on the water and lava shader to improve build time and size.
- Rendering: Planar reflection lodding.
- Rendering: Use nearest Fluid location Height for Planar Reflections when available.
- Editor: FluidModifierVolume draws the direction as angle/degrees instead of a vector2 to make it easier to change direction.
- Editor: Set the debugger to point filtering to see the raw data.

### Fixed
- Simulation: initialFluidHeight texture when used with Unity terrain.
- Simulation: FluidEventTrigger reporting of height and depth.
- Simulation: MeshRenderer Obstacle rendering with the FluidSimulation is not at 0 height.
- Simulation: Cover the full 0 to 1 range with a better random number generator for Fluid Particles.
- Simulation: Process FluidModifiers after setting all global properties to prevent uninitialized behaviour on the first simulation frame.
- Rendering: URP FluidParticle shader particle rotation.
- Rendering: FluidParticleGenerator layer check in URP.
- Rendering: Changed Fluid Simulation rendering inputs to Texture2D instead of Sampler2D to lower the number of samplers used and prevent errors in URP with Enviro3 enabled.
- Rendering: SamplerTextureStaticLOD flowmapping function to use the correct UV channel.
- Editor: URP build error in RenderPipelineAutoUpgrader.
- Editor: Grid Gizmo placement when the FluidSimulation is not at 0 height.
- Editor: Default FluidSimulation and FluidRenderer/Material values when adding FluidSimulation through the context menu.

## [1.2.4] - 2025-04-11

### Fixed
- Simulation: FlowFluidSimulation in WebGL compute shader error.
- Rendering: Reduce number of layers in TerraformTerrain shader when running WebGL.

## [1.2.3] - 2025-04-06

### Added
- Simulation: FluidParticleGenerator. A GPU Accelerated particle system to create splash and surface particles based of the Fluid Simulation Data.
- Rendering: New ProceduralParticle and ProceduralParticleUnlit shader with more control over colors, blending and billboard orientation.
- Rendering: Added size and angular velocity min max control to particles.
- Rendering: Support for Orthographic Rendering.
- Rendering: Water opaque render mode for users who do not need the water to be transparent or have refraction.
- Rendering: Foam Modes to have more options on how to render the foam, users can now choose between albedo(previous default), clip, and mask to have variance in their foam look.
- Rendering: Reflectivity offset control to make the water look more reflective on sharp angles.
- Rendering: Culling layer control to GPU Particles.
- Samples: Added FluidParticleGenerator to River and RiverFlow scene to demonstrate the effect.

### Changed:
- Simulation: Made improvements to obstacle merging with Unity Terrain to reduce clipping.
- Simulation: Improved random number generation for particles, both cheaper and better uniform coverage.
- Simulation: Optimized GPU Particle System by packing data and only rendering active particles.
- Simulation: FlowFluidSimulation removed custom delta limit by implementing proper stability enhancements as described in the paper.
- Simulation: Reset GPU Particles using Compute instead of setting data with big c# buffer allocations.
- Rendering: Renamed old ProceduralParticle shader to ProceduralParticle(Legacy) so old projects still work but it is advised to use the new ProceduralParticle shaders
- Editor: Added and improved tooltips for shaders.

### Fixed
- Simulation: Fluid Trigger Event now properly calls events when fluid enters/exits the trigger.
- Simulation: FluidModifierSource non-additive mode when using Unity Terrain and Vulkan.
- Rendering: Reflection probe sampling when using URP Forward+.
- Editor: Errors in RenderPipelineAutoUpgrader when building in URP.

## [1.2.2] - 2025-03-31

### Fixed
- Simulation: WebGL browser crash when using Unity Terrain.
- Simulation: Fixed Fluid Flow simulation when using Unity Terrain on Vulkan/GL platforms.
- Simulation: Unity terrain height on Vulkan. 
- Rendering: WebGL Refraction/Reflection sampling upside down.
- Rendering: Alpha blend mode in URP.

## [1.2.1] - 2025-03-16

### Added
- Simulation: Fluid Regions, users can now place simulations that do not match the bounds of the terrain, allowing smaller and more concentrated fluid simulations, like a river or lake on the terrain instead of the whole terrain. This is useful to have higher quality fluid simulations in select areas.
- Simulation: Non-square fluid simulations. Fluid Simulations can now be non-square which is useful for following regions like long rivers, saving performance and increasing quality along the river.
- Simulation: Support for procedural shape FluidSimulationObstacle to allow users to block fluid without using a Unity's Renderers.
- Simulation: FluidEventTrigger that triggers and reports when fluid enters/exits the trigger and reports the amount of fluid in that location.
- Simulation: Evaporation control to linearly and exponentially reduce the amount of fluid to simulate evaporation.
- Rendering: More 2 layers to Terraform Terrain shader to fully utilize the splatmap.
- IO: [Beta] Saving and Loading of Terraform Terrain as .exr and .png.
- Editor: Fluid simulation debugger to show information and visualize the buffers of a Fluid Simulation.
- Editor: HelpURL attribute added to reference scripts in documentation.
- Editor: More tooltips for FluidModifierWaves, FluidParticleSystem, and FluidSimulationSettingsEditor and many other scripts that missed them.
- Editor: Improvements for obstacles, allowing addition through context menu.
- Editor: Show a estimation of the start fluid height.
- Script: Added version to all components so they can be automatically upgraded when something drastic needs changing.

### Changed
- Simulation: More improvements to the advection of velocity, foam, and flowmapping to match closer with the FluxFluidSimulation waves so no tweaks need to be made to have the effects coupled. A advection speed/scale of 1 now matches the base simulation.
- Simulation: Exposed field to select the number of particles on the Terraform Layer.
- Simulation: Grab the maximum height of the terrain when the Fluid Simulation has a smaller resolution than the Unity Terrain to improve the quality of the simulation.
- Editor: Improved the visual of the component's editors.
- Editor: Allow expanding of settings scriptable objects directly in the Fluid Simulation component for easier editing.

### Fixed
- Simulation: Open Border logic on FlowFluidSimulation when the simulation starts without fluid.
- Simulation: FlowFluidSimulation Top and Right border properly reflect on boundaries when Open Border is disabled.
- Simulation: Loading of the correct pass when initializing the Fluid Simulation with Unity Terrain.
- Rendering: Enviro3 asset location will automatically be detected if it is not found at the default location.

## [1.2.0] - 2025-02-15

### Added
- Simulation: New fluid simulation mode called FlowFluidSimulation. This is a higher simpler to use and performant simulation. This new simulation supports all features where applicable that the other simulation used as well and most components are usable in both simulations.
- Simulation: FlowFluidSimulationSettings scriptable object that is extension of the base FluidSimulationSettings class to add FlowFluidSimulation specific settings.
- Simulation: Added new foam inputs: Turbulence which looks at local difference in the velocity field and Shallow Velocity which looks at water depth and velocity.
- Samples: RiverFlow and TerraformFlow sample scenes that demonstrate the new FlowFluidSimulation.

### Changed
- Simulation:Improve advection of velocity, foam, and flowmapping to match closer with the FluxFluidSimulation waves so no tweaks need to be made to have the effects coupled. A advection speed/scale of 1 now matches the base simulation.
- Simulation: Renamed FluidSimulation to FluxFluidSimulation and made FluidSimulation a base class that other simulations can derive from.
- Simulation: Renamed FluidSimulationSettings to FluxFluidSimulationSettings and moved Flux specific settings to the new class.
- Simulation: Match size of all FluidSimulation buffers so there are better one to one translations.
- Simulation: Split up FluidSimulation specific code into their own directories.
- Simulation: Made FoamLayer use single channel rendertarget due to new foam inputs.
- Simulation: Merged FoamLayer decay to single values instead of per channel as there is now only one channel.
- Simulation: Pack shader variables together into single variables to reduce the number of variables needing to update in C#.
- Simulation: Refactored FluidModifierWaves to use Gerstner wave math as a input to generate a wave field which has better and clearer controls. Note these are not real gerstner waves, but the functions returned nice outputs that can be used in both FluxFluidSimulation (Y) and FlowFluidSimulation (XZ). The previous implementation of this component has been renamed to FluidWavesModifierLegacy for backwards compatibility.
- Shaders: Make all shaders include headers based on the package directory instead of relative to the shader's file location.
- Rendering: Default PlanarReflection clear mode to Skybox.
- Samples: Upgraded samples to use the new FluidModifierWaves component due to refractor.

### Fixed
- Simulation: FluidModifierWaves caused vibrations due to low floating point precision buffers, increase the precision to 16bit.
- Rendering: TerraformTerrain Vulkan Compile errors.
- Rendering: Lava Shader missing in right eye by adding support for single Instanced/Pass Stereo rendering.
- Rendering: Water shader stereo instanced depth reading so absorption and refraction is correct in both eyes.
- Rendering: Android refractions being flipped when in portrait mode.
- Samples: Build error in RockSphereEffect.shader when building for VR.

## [1.1.3] - 2025-01-19

### Added
- Rendering: Stereo Instanced GPULOD (Terrain + Fluid) Support.
- Rendering: Stereo Instanced Planar Reflection.
- Rendering: Stereo Instanced Water Refraction.
- Samples: GPULODTerrain sample that shows rendering of a simple terrain.

### Changed
- Rendering: URP Terrain sample normals in Pixel shader same as Built-in renderpipeline.
- Editor: Give SimpleTerrain the same GUI as TerraformTerrain.

### Fixed
- Rendering: Fixed fog not working in Built-in renderpipeline.
- Rendering: GLES3 Build duplicate instancing attribute error.
- Rendering: TerraformTerrain shader compile error when targeting Vulkan.
- Rendering: Built/Standalone GPU Particles "Unable to create ProceduralQuad Index Buffer" error.
- Rendering: URP VR compile errors when building.
- Rendering: Unity 2021.1, 2021.2, 2022.1 "CopyMatchingPropertiesFromMaterial" compile error.
- Samples: Build error in RenderPipelineAutoUpgrader.

## [1.1.2] - 2025-01-04

### Added
- Unofficial support for Unity 2020. The asset is functional now in Unity 2020 but due to differences in API not all features may work the same as later versions.
- Simulation: Added version to FluidSimulationSettings so it can be upgraded easier.

### Fixed
- Simulation: Obstacles are now functioning as expected on the first load of the asset. Previously obstacles would cause a corrupted simulation due to uninitialized values.
- Simulation: FluidModifierVolume setting fluid amount is now set correctly on FluidSimulation's that use the Unity Terrain.
- Rendering: FluidSimulationDebug shader.
- Rendering: Fix detail waves flow mapping in Built-in renderpipeline water shader if foam is not assigned.

## [1.1.1] - 2024-12-24

### Added
- Simulation: Support for `MeshCollider` as simulation base ground.
- Simulation: Support for setting fluid to a specific height in an area based on the `FluidModifierVolume` height.
- Simulation: Support for square input mode.
- Rendering: Added clipspace offset to URP water and lava shaders.
- Editor: Tooltips added to `FluidSimulationEditor`.

### Changed
- Simulation: Smooth out the rendering mask for better shapes between fluid layers.
- Rendering: Improved lava and water edge smoothness by sampling the mask in the fragment shader.

### Fixed
- Simulation: Second layer not leveling fluid around edges.
- Rendering: Lava flowmapping resetting incorrectly due to tiling reduction.
- Rendering: Automatically set texture keywords enabled when creating new material.
- URP: Prevented enqueueing traverse pass unless it's the scene view or main camera.

## [1.1.0] - 2024-12-12

### Added
- Rendering: Support for Universal Render Pipeline.
- Rendering: Ambient lighting support for Lava shader.
- Editor: Automatic Pipeline upgrader for each sample so samples can be used in both Built-in and Universal Render Pipeline.
- Editor: Warnings and tooltips for URLS on the Fluid Frenzy About Window.

### Changed
- Rendering: Restructured shader to split rendering shaders (Water, Lava, TerraformTerrain) into headers between shared, built-in and urp.
- Rendering: Renamed old terrain shaders to FluidFrenzy/Legacy as they were previously superseded by TerraformTerrainShader.
- Rendering: Remove unused shader variants from Lava, Water and TerraformTerrain shader as they weren't used but did increase compilation size.
- Rendering: Reduce water shader specular intensity. Intensity was 25 times over-bright than what it should be causing bloom to be very intense. Specular now matches regular PBR. Users who still want a brighter specular can modify the intensity on the material as before.
- Samples: Simplified some sample shaders.
- Samples: Removed bloom clamping after modifying specular intensity.

### Fixed
- Rendering: Tiling artefact when using Tiled Simulations with the lava shader.
- Rendering: Compilation errors when enabling fog on the TerraformTerrain shader.
- Rendering: Normalize the TerraformTerrain splatmap sampling to prevent weights higher than one when layers are on top of each other.
- Rendering: Soft shadows on Lava shader.
- Editor: Remove warning in Unity 2023 for FluidModifierVolumeEditor.
- Samples: Compilation error when enabling fog on RockSphereEffect.
- Samples: Artefact on RocKSphereEffect shader in certain locations in the world.

## [1.0.9] - 2024-11-21

### Added
- Simulation: Physics Collider and raycasting support by optionally generating a TerrainCollider for the TerraformTerrain/SimpleTerrain and FluidSimulation.
- Rendering: Water shader fade slider to allow height based fading similar to the lava shader to soften edges.

### Fixed
- Rendering: Incorrect dimensions being assigned the FluidRenderer components.
- Rendering: Debug shader rendering when using vulkan.
- Simulation: OpenGL triangle spikes due to render data creation not sampling neighbors correctly.

## [1.0.8] - 2024-11-10

### Added

- Rendering: Support for [Enviro3 Sky and Weather](https://assetstore.unity.com/packages/tools/particles-effects/enviro-3-sky-and-weather-236601) in lava and water shader.
- Simulation: Splash particles to FluidRigidBody for spawning particles when the object hits the fluid surface.
- Samples: Added falling objects to WaterModifiers scene to demonstrate Splash particles.

### Fixed

- Rendering: GPULOD Shadow culling. Objects no longer get culled too early when facing away from light direction.
- Rendering: Error when creating a Terraform terrain.
- Rendering: Error when no Shadow Light is assigned to SimpleTerrain.
- Rendering: Match Simple/Terraform terrain texture to the spplied heightmap when using GPULOD mode.
- Simulation: Tiled rendering seams removed. Neighbouring simulation's texture sampling is now seamless.

## [1.0.7] - 2024-10-26

### Added

- Rendering: A new GPULOD terrain/fluid renderer rendering system based on the Quadtrees on the GPU paper. This is a fully GPU accelerated LOD system which will help improve the rendering performance of the fluid and terrain rendering.
- Rendering: Added support for rendering SimpleTerrain and TerraformTerrain in the scene view without going into play mode.
- Rendering: Deferred shading support in the TerraformTerrain shader.
- Rendering: Shadow support on the Lava shader.
- Rendering: Hard shadows on the Water and Lava shader.
- Rendering: Instancing support for the Lava and Water Shader.
- Rendering: Chunk/Block splitting support to the SimpleTerrain and TerraformTerrain component to improve terrain culling.
- Rendering: Shader API headers to easily write custom or add new shaders that interact with the FluidSimulation. Users that wish to write their own fluid surfaces for example stylized water can now do so by including the following headers: FluidRenderingCommon.hlsl
- Simulation: Exposed many scripting API functions to make it easier to create and interact with the FluidSimulation and it's many components.
	- Add/Get/Set/Gather Neighbour functions to setup and interact with neighbours.
	- FluidSimulationManager.Step to manually progress all FluidSimulation components available
- Samples: Added a RuntimeSetup example to demonstrate how to setup a FluidSimulation at runtime through C# scripting.
- Samples: Added a Tiled Simulation example to demonstrate how to use the neighbouring tile functionality.
- Samples: Added a Simple Terraform example to demonstrate terra-forming with more reusable scripts in users own games/scenes.
- Editor: Added Tooltips to many of the rendering, simulation and shader GUIs.
- Documentation: Added comments to all FluidFrenzy public classes, functions and properties to help users interact with FluidFrenzy's many compnents.

### Changed

- Rendering: Rendering method for FluidRenderer, SimpleTerrain, and TerraformTerrain. It is now possible to select different rendering modes (MeshRenderer, DrawMesh, GPULOD). Scenes will be automatically upgraded to the new method.
- Rendering: Optimized Lava shader by reducing texture reads when using texture tiling reduction.
- Simulation: Step function to allow more steps to be ran in a single Step call for users who wish to progress the simulation manually.
- Simulation: Refactored and moved code into partial classes for better organization and readability.
- Simulation: Hidden fluid simulation shaders from the shader selection menu in the material inspector.
- Simulation: Reduce maximum allowed padding to 50%.
- Samples: Make River & Terraform scene use new GPULOD system as an example.
- Documentation: Updates across various components to enhance clarity.

### Fixed

- Rendering: Garbage collection when using CPU Readback.
- Rendering: Normal calculation in TerraformTerrain shader.
- Rendering: Seams between FluidSimulation tiles due to incorrect UV sampling.
- Simulation: Improved parameter naming consistency across multiple components.
- Simulation: Incorrect UV sampling of dynamic flow mapping on edges with simulation neighbours.
- Simulation: Warning in Unity 6.
- Samples: Garbage collection issues in various scripts and components (UIController and Mouse3D).

## [1.0.6] - 2024-09-16

### Added

- Rendering: Clipping offset controls to Lava and Water shader. This allows the user to reduce clipping with the Unity Terrain on lower LODs.
- Rendering: Albedo texture support to lava shader for when the lava is cold.
- Rendering: Slider to control the light intensity of Lava lighting.
- Rendering: Fade Height slider to control to the lava shader transparency. This allows the user to soften the lava's edges. 
- Simulation: [Beta]Added support for neighbouring simulation interaction. See [documentation](https://frenzybyte.github.io/fluidfrenzy/docs/tiled_simulations_beta/) for more information. [Issue-10](https://github.com/FrenzyByte/fluidfrenzy/issues/10)
- Simulation: Fluid Base Height option. This allows offsetting the height of the fluid in the Y direction in order to fix clipping issues with tessellated Unity Terrains.[Issue-12](https://github.com/FrenzyByte/fluidfrenzy/issues/12) 
- Simulation: Support for adding simulation's at runtime. [Issue-6](https://github.com/FrenzyByte/fluidfrenzy/issues/6)
- Simulation: Functions to set and update the Fluid Simulation's terrain.
- Simulation: Support for dxc compiler. Automatically enabled when using XBOX. Can be overwritten by uncommenting the #define FORCE_DXC line in the common.hlsl headers. [Issue-11](https://github.com/FrenzyByte/fluidfrenzy/issues/11)
- Simulation: Improve visual feedback on Fluid Sources. Draw a grid matching the underlying terrain. [Issue-7](https://github.com/FrenzyByte/fluidfrenzy/issues/7)
- Editor: About window that popsup on first load or can be opened using Window > Fluid Frenzy > About.

### Changed

- Rendering: Lava Fade height is now performed from the Fluid Simulations Settings Clip Height as a start position instead of 0.
- Rendering: Moved Lava and Water textures to Runtime folder to improve workflow. When creating a Water/Lava simulation the materials will automatically have default textures assigned. This should prevent confusing when the simulation look worse/different than the samples. [Issue](https://github.com/FrenzyByte/fluidfrenzy/issues/4)
- Simulation: Linear filter the velocity field when creating rendering data, makes the velocity smoother.
- Simulation: Removed rotation from normal map, all heights are now sampled anyway. Reduces cost and makes normals more accurate.

### Fixed

- Rendering: Close Fit Shadows mode on FluidFrenzy/Water shader. [Issue-3](https://github.com/FrenzyByte/fluidfrenzy/issues/3)
- Rendering: normal map generation. Normals were angled too far down on slopes.
- Simulation: WebGL warnings.
- Simulation: GetHeight function to include the transform height. [Issue-8](https://github.com/FrenzyByte/fluidfrenzy/issues/8)
- Simulation: Bounds height calculation. Bounds are now twice the size of the supplied terrain in order to make GetHeight return more accurately. [Issue-9](https://github.com/FrenzyByte/fluidfrenzy/issues/9)
- Simulation: Update bounds when assigning a different terrain to the Fluid Simulation. [Issue-5](https://github.com/FrenzyByte/fluidfrenzy/issues/5)
- Simulation: Fixed Garbage allocation when using CPU Readback.
- Simulation: Vulkan errors when using FluidObstacles and FluidModifierWaves.
- Editor: Fixed the location of the Fluid Simulation when created through the Fluid Frenzy > Create Water Simulation option.
- Samples: Touch input improvements in samples, fixes poor performance on some low-end devices.

## [1.0.5] - 2024-08-28

### Added

- Editor: Create Lava Simulation context menu.
- Terraform Terrain: Allow not setting splatmap/heightmap.
- Simulation: Added optimization for shadermodel 4.0 targets (DirectX) or when using custom terrains by using Gather when creating renderdata.

### Changed

- Simulation: Changed Normal Map to 16bit floating point to improve quality of normals (reduce banding).
- Simulation: Removed rotation from normal map, all heights are now sampled anyway. Reduces cost and makes normals more accurate.
- Simulation: Clipping mask is now stored in normal.w.
- Samples: Set lava renderqueue to 2510.

### Fixed

- Simulation: Fixed clipping issue when using high terrains. High terrains would clip due to floating point imprecision, at higher values steps would get bigger and sometimes end up under the terrain. Resolved by storing water delta in renderdata and sampling both terrain and waterheight in water/lava shaders.  
- Simulation: Unity terrain is now stored in R16_Unorm (R8G8_Unorm in WebGL) so that the water and source unity terrain match.
- Simulation: Wave Foam is now generated from correct wave delta instead of low range/clamped value of normal.w.
- Simulation: Fixed Second Layer only "Addtive velocity". Previously when Additive velocity was only enabled on the second layer it would not be properly integrated.
- Samples: Move orbit camera framerate independent.

## [1.0.4] - 2024-08-15

### Added

- Terraform Terrain: Allow not setting splatmap/heightmap.
- WebGL: Added fallback mode to replace blend mode sources on iOS 16+ as fp32 blendmodes are bugged/not supported.
- Samples: Add Sandbox sample scene.
- Samples: Placing sources in samples.
- Samples: Mobile controls.

### Changed

- Simulation: Replace all shader half vectors with float
- Samples: Toolbar improvements and cleanup.
- Samples: General quality improvements.

### Fixed

- Simulation: Make simulation framerate indepedent again.
- Simulation: Reset static input when resetting the simulation.
- Foam: Make wave height foam generation consistent and indepedent of timestep size.
- Foam: If foam runs in RGHalf instead of UNorm on mobile platforms make sure it is clamped the same as desktop.
- WebGL: Fix fluid stretching up against walls on android devices.
- WebGL: Fix terrain source Max Blend (e.g. Terraform Volcano) on iOS 17.
- Samples: Fix black artefacts on volcano terrain in OpenGL.

## [1.0.3] - 2024-07-31

### Added

- [Beta] Added WebGL support. Should be fully functional except GPU particles on TerraformLayer.
- Option to add Vortex through GameObject > Fluid Frenzy context menu.
- Option to add Fluid Source for second layer through GameObject > Fluid Frenzy context menu.
- Draw Fluid Simulation and Simple/Terraform Terrain bounds in scene view.
- Added Toolbar to the samples to have a cleaner UI.
- Added bounds to the samples so the boat can't fall out of the scene. 

### Changed

- Simple/Terraform Terrain now gets initialized without needing a Fluid Simulation in the scene.
- Improve code for creation of simulation buffers.
- Tweaked buoyancy of boat now that the volume is corrected. 
- Automatically generate HeatLUT when creating a Lava Simulation through Fluid Frenzy context menu.
- Hide debug code behind `#if UNITY_EDITOR` completely.
- Initialize Lava and Terrain shaders to have higher default scale/tile settings when created through Fluid Frenzy context menu.

### Fixed

- Fixed FluidRigidBody having incorrect volume if the rigidbody was rotated on load.
- Correct default setting when creating Fluid Simulation through context menu. Previously default settings were not always set.
- All Fluid Simulation resources are now freed as opposed to only some.
- Broken links in documentation.

## [1.0.2] - 2024-07-09

### Added

- Custom TerraformTerrain Inspector with tooltips.
- Custom TerraformTerrain ShaderGUI for TerraformTerrain shaders.

### Changed

- Improved default values for second fluid layer settings. Matches lava better.
- Menu item values so that Fluid Frenzy appears with the rest of the GameObjects in the list.

### Fixed

- ComputeShader enableRandomWrite not set error when using second layer and modifying a parameter in settings at runtime.
- Runtime Generated HeatLUT now gets applied again after breaking in version 1.0.1.

## [1.0.1] - 2024-07-08

### Added

- GameObject/FluidFrenzy/Terraform Terrain context menu item to easily add a Terraform Terrain.

### Changed

- Improved default values for Fluid Foam Settings.
- Improved default values of the Water Shader. Defaults to no planar reflections and no vertex displacement.
- Copy material parameters assigned to the Fluid Surface to cloned material for rendering. This allows for easier tweaking and updating the material.
- Documentation improvements on how to install the package and sample scenes.

### Fixed

- Don't allow negative values in Fluid Simulation Settings fields: CellSize, Gravity, Acceleration.
- Only reset border pixels when disabling "Open Borders" in Fluid Simulation Settings. This prevents the simulation stalling when changing parameters.
- Unity 6 preview warnings. RigidBody.velocity is deprecated and should now be RigidBody.linearVelocity in Unity 6.

## [1.0.0] - 2024-05-05

### Added

- Release Fluid Frenzy.
