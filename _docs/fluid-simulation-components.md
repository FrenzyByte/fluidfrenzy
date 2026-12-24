---
title: Fluid Simulation Components
permalink: /docs/fluid_simulation_components/
---


This section covers all the simulations and the modification components Fluid Frenzy has to offer.

There are two types of simulations: **Flux Fluid Simulation** and **Flow Fluid Simulation**. Both simulations handle the full simulation and the components attached to it using a different method. The user can choose which to simulation to use in their scene depending on which is more suitable for their needs. 

<a name="fluid-simulation"></a>
### Fluid Simulation

[Fluid Simulation](#fluid-simulation) is the core component of Fluid Frenzy. It handles the full simulation and the components attached to it.

This is the base class for all fluid simulation types ([Flux Fluid Simulation](#flux-fluid-simulation) and [Flow Fluid Simulation](#flow-fluid-simulation)). The system uses the `Shallow Water Equations` to create a physically-based `fluid heightfield simulation`. This core technology calculates a velocity field that dictates how the fluid moves and flows over a static, underlying ground heightfield, providing a realistic and performant simulation of large water bodies. It defines common properties and systems used by both solvers.

While [Edit Mode Preview](../simulation_debugger#edit-mode-preview) or Play Mode is running, click **Export Surface Bake...** on this inspector to capture the current frame. See [Baked Surface Playback](../setup#setup-baked-surface).

![Fluid Simulation](../../assets/images/fluidsimulation.png)

#### Terrain and Obstacle Input

 The simulation's bottom depth and its interaction with static terrain are managed through a single primary input source. You must select one of the following modes to define the simulation floor, as they are mutually exclusive:   
- `UnityTerrain` (Uses the standard Unity Terrain component)
- `AutoUnityTerrain` (Copies every overlapping Unity Terrain into one heightmap. Tiles should share Terrain Height and base height.) 
- `Simple/TerraformTerrain` (A custom, simplified terrain for faster results) 
- `Orthographic layer capture` (Captures scene geometry from a camera view). See [Layer Capture Simulation](../setup#setup-layer-capture) for a full setup. 
- `Custom heightmap` (Uses a texture as the terrain height input) 
- `MeshCollider` (Can be used as a simple, static bottom surface if no other base mode is selected)  

Additionally, `FluidObstacle` components can be added to the scene to represent dynamic or static objects that interact with the fluid surface, compatible with any of the primary base modes. A Unity Collider on its own will not make fluid flow around an object. See [Physics Colliders](../tiled_simulations#physics-colliders) if you are unsure which collider system you need. 

#### Boundary Conditions

The simulation handles the outer edges of the simulation grid realistically for various scene types. Each edge (Left, Right, Bottom, Top) has its own [Side Border Settings](#fluid-side-border) block in the Inspector:

- **Closed**: Fluid reflects back into the domain; good for pools and enclosed areas.
- **Open (Velocity)**: Fluid can flow out through the edge (Flow simulations); used for rivers, drains, and outlets.
- **Open (Surface Level)**: Holds the selected fluid layers at a fixed world height along that edge.
- **Neighbour**: Shares the edge with another [Fluid Simulation](#fluid-simulation) tile for seamless tiled worlds.

<a name="fluid-side-border"></a>
#### Side Border Settings

![Fluid Simulation Boundary Modes](../../assets/images/flow_fluidsimulation_slice_boundary.png)

Serialized settings for one domain edge. The same fields appear under each boundary side foldout on [Fluid Simulation](#fluid-simulation).

| Property | Description |
| :--- | :--- |
| Mode | How fluid behaves at this edge of the simulation.<br/><br/>- **Closed** <br/>Fluid reflects back like a wall. Good for pools and enclosed areas.<br/><br/>- **Open (Velocity)** <br/>Fluid can flow out through this edge. Used for rivers, drains, and outlets on Flow simulations.<br/><br/>- **Open (Surface Level)** <br/>Keeps the fluid surface at a fixed height along this edge.<br/><br/>- **Neighbour** <br/>Shares this edge with another simulation tile so fluid continues seamlessly. |
| Outflow speed | How fast fluid is allowed to flow out when this edge uses Open (Velocity) mode.<br/><br/>Only applies to Flow simulations. Higher values let more fluid leave through this edge. |
| Surface level | The target fluid surface height at this edge, in world space.<br/><br/>Used for Open (Surface Level) edges, and when the absorb band pulls fluid toward a resting level. Set this to the surface height you want near the edge. |
| Surface layers | Which fluid layers this edge holds at `Open Surface Level`.<br/><br/>Used for Open (Surface Level) edges, and when the absorb band pulls fluid toward that level.<br/>Only matters when the simulation has more than one fluid. Layer 1 is a water ocean on a world that also has lava.<br/>Layer 2 is a lava or sludge ocean. A layer that is not held reads zero depth past the edge. It flows out of the domain there.<br/>Defaults to Layer 1. |
| Absorb mode | Optional calming band just inside this edge that reduces splashing and drift.<br/><br/>Only applies to Flow simulations. Ignored when this edge is linked to a neighbour tile.<br/>- **Off** <br/>Only the boundary mode above applies.<br/><br/>- **Height And Velocity** <br/>Slows flow and eases fluid depth toward the surface level inside the band.<br/><br/>- **Velocity Only** <br/>Slows flow inside the band without changing fluid depth. |
| Absorb Band Percent | How far the absorb band reaches into the simulation, as a percentage of the tile size.<br/><br/>Based on the longer side of the simulation so every edge gets the same band width in meters. Larger values affect more of the fluid; smaller values keep the effect near the edge only. |
| Absorb Strength | How strongly the absorb band calms fluid at the outer edge.<br/><br/>The effect fades smoothly toward the inside of the band. Increase for quicker calming; pair with band width so you do not see a hard line where the band ends. |
| [Neighbour](#fluid-simulation) | The simulation tile that shares this edge.<br/><br/>Assign the neighbouring tile so fluid flows seamlessly across large worlds. Only used when the boundary mode is Neighbour. |

#### Domain

![Fluid Simulation Domain](../../assets/images/flow_fluidsimulation_slice_domain.png)

| Property | Description |
| :--- | :--- |
| [Settings](#fluid-simulation-settings) | The [Fluid Simulation Settings](#fluid-simulation-settings) asset that controls the core physical parameters and resolution of the simulation.<br/><br/>Most settings within the asset can be modified at runtime and automatically update the simulation. <br/>However, assigning an entirely new settings instance will require the simulation's compute resources to be completely recreated. |
| Group ID | Specifies the grouping ID for this [Fluid Simulation](#fluid-simulation). <br/>This is used to automatically identify and connect with neighbouring simulations that share the same ID. |
| Grid Pos | Specifies the grid position of this simulation within a tiled setup (neighbour discovery / streaming).<br/>World-atlas placement ([Fluid World Atlas](#fluid-world-atlas)) follows each simulation's world `Bounds`, not this grid index. |
| Dimension Mode | Selects the method used to determine the world-space `Dimension` and `Cell World Size` of the simulation.<br/><br/>- **`Bounds`** <br/> The user sets the total world-space `Dimension`. The `Cell World Size` is then automatically calculated based on the number of cells in the settings.<br/> <br/>- **`CellSize`** <br/> The user sets the size of a single cell (`Cell World Size`). The total world-space `Dimension` is then automatically calculated based on the number of cells in the settings. |
| Dimension | The total world-space size (X and Z) of the fluid simulation domain.<br/><br/>This dimension is critical for several components:<br/>- **Fluid Renderer** <br/> Determines the size of the rendered surface mesh.<br/> <br/>- **Fluid Simulation** <br/> Scales the behaviour of the fluid (e.g., speed and wave height) to ensure physical consistency regardless of the simulation's size. |
| Cell World Size | The world-space size of a single cell (or pixel) in the fluid simulation grid.<br/><br/>This value is either user-defined (`Cell Size`) or automatically calculated (`Bounds`). A smaller value increases resolution but reduces performance. |
| Dimension Mode | Choose how the dimenions of the fluid simulation and renderer should be calculated. |
| Simulation Type | Returns which simulation type this object is. |
| Boundary Sides | Defines the sides of the simulation domain used for boundary conditions and tiling neighbors. |
| [Fluid Channels](../setup#fluid-channels) | Bitmask of fluid channels this simulation belongs to.<br/><br/>Channel bit labels are defined in [Fluid Frenzy Settings](../setup#fluid-frenzy-settings) (Edit > Project Settings > Fluid Frenzy > Channels).<br/>A [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) packs this tile when `(renderer mask & fluidChannels) != 0`.<br/>Use `~0` to match all channels. |

#### Solver

![Fluid Simulation Solver](../../assets/images/flow_fluidsimulation_slice_solver.png)

| Property | Description |
| :--- | :--- |
| Simulation Time Scale | Local time scale for this specific fluid simulation. <br/>0 = Pause, 1 = Realtime, >1 = Fast Forward.<br/><br/>- <br/>WARNING: The simulation might become unstable when Fast Forwarding beyond the stability threshold. <br/>Increase the number of [Flow Fluid Simulation](#flow-fluid-simulation) to increase stability.<br/><br/>- <br/>WARNING: If this simulation is connected to neighbors, they MUST share the same time scale! |

#### Initial Conditions

![Fluid Simulation Initial Conditions](../../assets/images/flow_fluidsimulation_slice_initalconditions.png)

| Property | Description |
| :--- | :--- |
| Initial Fluid Height | Specifies the fluid height at the start of the simulation.<br/><br/>This value defines the initial water *depth* relative to the terrain height at that point. Specifically, it's the target initial Y-coordinate for the fluid surface. Any terrain geometry below this Y-coordinate will be submerged. |
| Initial Fluid Height (Layer 2) | Specifies the fluid height at the start of the simulation for the second layer.<br/><br/>Shown when **Layer Count** is 2 or more. This value defines the initial water *depth* relative to the terrain height at that point. Specifically, it's the target initial Y-coordinate for the fluid surface. Any terrain geometry below this Y-coordinate will be submerged. |
| Initial Fluid Height (Layer 3) | Specifies the fluid height at the start of the simulation for the third layer.<br/><br/>Shown when **Layer Count** is 3 or more. |
| Initial Fluid Height (Layer 4) | Specifies the fluid height at the start of the simulation for the fourth layer.<br/><br/>Shown when **Layer Count** is 4. |
| Initial Fluid Data | Authored starting water for this simulation.<br/><br/>The heightmap stores fluid layers 1–4 in RGBA. Each texel is a surface height in the terrain height scale. The solver uses the maximum of that sample and the uniform **Initial Fluid Height** for the same layer. Paint it in the Scene View. See [Paint initial fluid](#paint-initial-fluid). The first paint stroke creates this asset when the field is empty. Press **Create** to make it without painting. Press **Reset** to clear the heightmap. Press **Migrate into Initial Fluid Data** to copy a legacy Initial Fluid Height Texture into this asset. |
| Fluid Base Height | A normalized offset (from 0 to 1) applied to the fluid's base height.<br/><br/>This subtle adjustment can be used to prevent visual clipping artifacts that may occur between the fluid surface and underlying tessellated or displaced terrain geometry. |

<a name="paint-initial-fluid"></a>
#### Paint initial fluid

Paint the starting water in the Scene View with the same brushes as [Terrain sculpting and painting](../terrain#terrain-sculpting). Raise, Lower, Smooth, Set, Min, and Max write the Initial Fluid Data heightmap. A stroke is one undo step. The asset is saved with the scene.

Stop [Edit Mode Preview](../simulation_debugger#edit-mode-preview) and leave Play Mode before painting.

1. Select the Fluid Simulation. Open the inspector **Paint** tab, or select it and enable **Fluid Frenzy / Level Design** in Sculpt Mode.
2. Choose Raise, Smooth, Set, Min, or Max, a fluid layer, and a brush stamp. Hold **Ctrl/Cmd** to lower while Raise is selected. Local and World stay available for Raise on the toolbar and the Paint tab. Local Raise adds Strength on top of the full terrain height, including every active Simple Terrain layer and the second heightmap. World Raise adds Strength on top of the uniform Initial Fluid Height. Local Set, Min, and Max use that same terrain height, so the stroke follows the ground. World uses Strength as a flat elevation. Local matches World when the simulation has no terrain heightmap.
3. Click and drag inside the simulation bounds. The height surface shows while the **Paint** tab is open. The light icon beside Initial Fluid Height draws that same surface. Painting from the Level Design overlay leaves the surface hidden unless that icon is on. With the cursor over the simulation, that surface shows the dab before the click, in the same color. The hover dab is not written until the click.

The solver uses the higher of the painted texel and the uniform **Initial Fluid Height** on that layer. The preview uses that same maximum. Local Raise sits on the terrain first, so the dab follows the ground. Lower the uniform height when the painted map should define the whole surface.

Sharpen, Slippage, and splat stay on terrain sculpting. The toolbar greys Sharpen and Slippage out while a Fluid Simulation is selected. Selecting a terrain keeps terrain sculpting. Selecting a Fluid Simulation paints initial fluid.

#### Terrain & Ground

![Fluid Simulation Terrain and Ground](../../assets/images/flow_fluidsimulation_slice_terrain.png)

| Property | Description |
| :--- | :--- |
| Terrain Type | Defines the different base ground sources the fluid simulation can use to determine the terrain height. |
| Terrain Type | Specifies which type of scene geometry or data source to use as the base ground for fluid flow calculations.<br/><br/>- **`Unity Terrain`** <br/>  Use a standard Unity `Terrain` assigned to the `Unity Terrain` field. <br/> <br/>- **`Auto Unity Terrain`** <br/>  Copy every active Unity Terrain that overlaps this simulation into one heightmap. Leave `Unity Terrain` empty. Any layout works, including a 3×3. Set `Dimension` to the full area. The simulation position is the center. Those tiles should share Terrain Height and base height. The bottom-left tile supplies that height scale. Rendering still samples that one heightmap. The inspector lists the overlapping terrains. That list is read-only. Detail is the simulation `Number Of Cells` spread over the whole area, not each terrain heightmap. `Update Ground Every Frame` copies every overlapping tile again each frame. <br/> <br/>- **[Simple Terrain](../terrain#simple-terrain)** <br/>  Use a custom terrain component (e.g., `SimpleTerrain` or `TerraformTerrain`) assigned to the [Simple Terrain](../terrain#simple-terrain) field. <br/> <br/>- **`Heightmap`** <br/>  Use a `Texture2D` as a heightmap assigned to the `Texture Heightmap` field. This is useful for custom terrain systems.<br/> <br/>- **`Mesh Collider`** <br/>  Use a static `Mesh Collider` assigned to the `Mesh Collider` field as the base ground.<br/> <br/>- **`Layers`** <br/>  Generate the base heightmap by capturing layers via a top-down orthographic render. |
| Unity Terrain | Assign a Unity `Terrain` to be used as the simulation's base ground when `Terrain Type` is `Unity Terrain`. |
| [Simple Terrain](../terrain#simple-terrain) | Assign a custom terrain component, such as `SimpleTerrain` or `TerraformTerrain`, to be used as the base ground when `Terrain Type` is [Simple Terrain](../terrain#simple-terrain). |
| Texture Heightmap | Assign a heightmap `Texture2D` to be used as the simulation's base ground when `Terrain Type` is `Heightmap`. |
| Heightmap Scale | A global multiplier applied to the sampled height values from the `Texture Heightmap`. |
| Mesh Collider | Assign a `Mesh Collider` component to be used as the simulation's base ground when `Terrain Type` is `Mesh Collider`. |
| Capture Layers | A layer mask used to filter which scene objects are captured when `Terrain Type` is `Layers`. |
| Capture Height | The vertical extent, measured in world units, for the top-down orthographic capture when `Terrain Type` is `Layers`.<br/><br/>The orthographic render captures geometry from the simulation object's Y position up to `transform.position.y + captureHeight`. |
| Update Ground Every Frame | If true, the simulation re-samples the underlying geometry (Unity Terrain, Meshes, Layers, or Colliders) every frame. <br/>Enable this if your ground surface is deforming or moving during the simulation. On **Auto Unity Terrain** this copies every overlapping tile again each frame. |

<sub> Note: **Auto Unity Terrain** works for any overlapping layout, including a 3×3 of Unity Terrains under one simulation. Set **Dimension** to the full area. The simulation position is the center. Every overlapping tile is copied into that one heightmap. Water and the other surface shaders still sample that single texture. Detail is the simulation **Number Of Cells** spread over the whole area, not the heightmap resolution of each tile. The tiles need the same Terrain Height and the same base height. The bottom-left tile supplies that height scale. **Update Ground Every Frame** runs one copy for every overlapping tile each frame, so a large layout is expensive to refresh continuously.</sub>

#### Simulation Culling

![Fluid Simulation Culling](../../assets/images/flow_fluidsimulation_slice_culling.png)

| Property | Description |
| :--- | :--- |
| Simulation Cull Reason | Explains why the simulation solver is inactive this frame. |
| Pause When Out Of View | When enabled, the shallow-water solver pauses while the simulation bounds are not visible to any game camera.<br/><br/>Neighbour boundary sync and optional visual layers (e.g. flow mapping) may still update. Does not affect manual pause via `Simulation Time Scale`. |
| Pause When Far | When enabled, the shallow-water solver pauses when the closest game camera is farther than `Max Simulation Distance` from the simulation bounds.<br/><br/>Distance is measured to the closest point on the world-space AABB. Resume uses a slightly smaller threshold to reduce flicker at the boundary. |
| Max Simulation Distance | Maximum distance in world units from a camera to the simulation bounds before `Pause When Far` culls the solver. |
| Reference Camera | Optional camera used for culling tests on this simulation. When unset, all enabled game cameras are considered. |

#### Extension Layers

![Fluid Simulation Extension Layers](../../assets/images/flow_fluidsimulation_slice_layers.png)

| Property | Description |
| :--- | :--- |
| ***Extension Layers*** | A list of optional [Fluid Layer](#fluid-layer) extensions (e.g., `FoamLayer`, `HeatLayer`, `WetnessLayer`, `FluidFlowMapping`) that should be executed and managed by this fluid simulation. |

#### Create Collider

![Fluid Simulation Create Collider](../../assets/images/flow_fluidsimulation_slice_collider.png)

| Property | Description |
| :--- | :--- |
| [Collider Properties](../physics_colliders#collider-properties) | Properties used to control the generation and configuration of the `Mesh Collider` representing the fluid surface.<br/><br/>These settings determine the physical shape and properties of the fluid's surface when interacting with objects via Unity's physics system. See [Physics Colliders](../tiled_simulations#physics-colliders). |

<a name="fluid-simulation-settings"></a>
### Fluid Simulation Settings

This is the abstract base class for all simulation settings, serving as a [Scriptable Object](#scriptable-object) asset assigned to a [Fluid Simulation](#fluid-simulation). It defines the essential, global properties shared across all fluid simulation types.

By utilizing a [Scriptable Object](#scriptable-object) asset, `FluidSimulationSettings` simplifies the configuration workflow. This approach allows a single settings profile to be reused and instantly modified across multiple [Fluid Simulation](#fluid-simulation) components within a project, ensuring consistent simulation behavior.  

#### Creation

 To create a new simulation settings asset, navigate to: `Assets > Create > Fluid Frenzy > Simulation Settings`.  

#### Properties

 This base class contains all parameters and properties that are universal to the core fluid heightfield simulation system, independent of the specific solver (e.g., Flux, Flow). Any specialized settings for a particular solver will be defined in classes that derive from `FluidSimulationSettings`.

##### Wave Simulation

![Fluid Simulation Settings Wave](../../assets/images/flow_fluidsimulationsettings_wave.png)

| Property | Description |
| :--- | :--- |
| Name | Display name for fluid 1.<br/><br/>Empty shows Fluid 1 in the inspector. Mix pair labels and contact headers use this name.<br/>Shaders still use the 0-based layer index. |
| Number of Cells | Controls the resolution (width and height) of the simulation's 2D grid.<br/><br/>It is highly recommended to use power-of-two dimensions (e.g., 512x512 or 1024x1024) for optimal GPU performance. <br/>A higher resolution increases the spatial accuracy of the fluid simulation but linearly increases both GPU memory usage and processing cost (frame time). |
| Cell Size Scale | Adjusts the internal scale factor of the fluid volume within each cell to control the effective flow speed.<br/><br/>A smaller `cellSize` implies less fluid volume per cell, which results in faster-flowing fluid and more energetic wave behavior for a given acceleration. |
| Wave Damping | Adjusts the rate at which wave energy is dissipated (dampened) over time.<br/><br/>A higher value causes waves and ripples to fade away quickly, leading to a calmer surface, while a lower value allows waves to persist longer. |
| Acceleration | The force of gravity or acceleration applied to the fluid, which directly controls the speed of wave propagation.<br/><br/>This value simulates the effect of gravity (9.8 m/s^2 is typical) on the fluid and is the primary factor determining how quickly waves travel across the simulation domain. |
| Open Borders | Legacy single flag for open boundaries. **Deprecated:** configure per-side modes on each [Fluid Simulation](#fluid-simulation) instead.<br/><br/>When a [Fluid Simulation](#fluid-simulation) is loaded with [Fluid Simulation](#fluid-simulation) less than 2, this value is migrated once onto that instance's per-side border fields (all `Open Velocity` with speeds from [Flow Fluid Simulation Settings](#flow-fluid-simulation-settings) / Flux `velocityMax`, or all closed). |

<sub>* Due to the 2.5D nature of the simulation each cell/pixel represents a world space size: `dimension / Number Of Cells`. This means scaling the number of cells up can cause the fluid to move slower in world space. The simulation tries to automatically scale as best as possible, but can only move so fast before becoming unstable. Therefore at some point making the **Cell Size** lower or **Acceleration** higher will have no effect, if you want your simulation to move faster you will have to reduce the **Number Of Cells**.</sub>

<sub> Note: The grid icon beside **Simulation Grid** on the Fluid Simulation draws what this simulation will render on the terrain, as a wireframe. Each triangle is colored from its normal. The grid includes obstacles and follows them as you move them.</sub>

##### Rendering

![Fluid Simulation Settings Rendering](../../assets/images/flow_fluidsimulationsettings_rendering.png)

| Property | Description |
| :--- | :--- |
| Clip Height | A minimum fluid height threshold below which a cell is considered to have no fluid.<br/><br/>This value is primarily used to prevent minor visual artifacts or "clipping" issues that can arise from floating-point imprecision when a cell's fluid height is extremely close to zero. Any cell below this height is treated as empty. |

##### GPU > CPU Readback Synchronization

![Fluid Simulation Settings Readback](../../assets/images/flow_fluidsimulationsettings_readback.png)

![Fluid Simulation Settings Distance Field](../../assets/images/flow_fluidsimulationsettings_distancefield.png)
The simulation fully runs on the GPU but in some cases, interaction with objects that live in the CPU is desired like floating objects. When enabling this the simulation data for height and velocity will be read back to the CPU asynchronously. The reason the simulation data is readback asynchronously is to prevent stalls and improve performance, this does mean that the CPU data is a few frames behind the GPU simulation.

| Property | Description |
| :--- | :--- |
| Readback Height & Velocity | Enables asynchronous readback of the simulation's height and velocity data from the GPU to the CPU.<br/><br/>This is necessary for CPU-side interactions, such as buoyancy, floating objects, or gameplay logic that requires current fluid data. Since the readback is asynchronous to prevent performance stalls, the CPU data will lag behind the GPU simulation by a few frames. |
| Timeslicing | The number of frames over which the CPU readback of the simulation data is sliced to spread the performance cost.<br/><br/>Time slicing divides the data transfer into smaller chunks over multiple frames. A higher value reduces the cost per frame but increases the total latency before the full simulation data is available on the CPU. The readback processes the simulation data vertically (from top to bottom). |
| Frame Interval | How many frames to wait before requesting another CPU readback of the simulation data.<br/><br/>Set to 1 for maximum speed (requests every frame if possible), or higher to save CPU time by updating the CPU side less frequently. |
| Max In-Flight | The maximum number of readback requests that can be sent to the GPU at once.<br/><br/>Set to 1 for strict sequential processing. Values of 2 or higher allow requests to be pipelined, which can significantly reduce the total delay of a full update cycle when using time-slicing. |
| Readback Distance Field | Enables the asynchronous generation and readback of a distance field representing the nearest fluid location.<br/><br/>The distance field is generated on the GPU using the Jump Flood algorithm and then transferred to the CPU. This data provides the distance to the nearest fluid cell, which is useful for advanced gameplay logic or visual effects. Due to the asynchronous nature of the readback, the CPU data will lag behind the GPU simulation. |
| Downsample | The downsampling factor applied to the distance field's resolution.<br/><br/>Increasing this value improves performance by reducing the GPU generation and CPU transfer time, but it decreases the spatial accuracy of the distance field. A value of 0 means no downsampling. |
| Iterations | The number of internal steps the Jump Flood algorithm performs to generate the distance field.<br/><br/>Lowering this number increases performance but reduces the accuracy, particularly for larger distances within the field. Higher resolution distance fields generally require more iterations for full accuracy. |
| Distance Field Time Slice Frames | The number of frames over which the distance field's CPU readback is sliced to spread the performance cost.<br/><br/>Similar to `Read Back Time Slice Frames`, this value balances transfer cost per frame against the overall latency of the data becoming available on the CPU. |
| SDF Frame Interval | How many frames to wait before requesting another distance field CPU readback.<br/><br/>Set to 1 for maximum speed, or higher to save CPU time by updating the CPU side less frequently. |
| SDF Max In-Flight | The maximum number of distance field readback requests that can be sent to the GPU at once.<br/><br/>Set to 1 for strict sequential processing. Values of 2 or higher allow requests to be pipelined. |


##### Evaporation

![Fluid Simulation Settings Evaporation](../../assets/images/flow_fluidsimulationsettings_evaporation.png)

| Property | Description |
| :--- | :--- |
| Linear Evaporation | The rate of constant (linear) fluid volume removal from every cell in the simulation.<br/><br/>This simulates a constant, external water loss like pumping. The fluid volume is reduced uniformly at this rate: `fluid -= linearEvaporation * dt`. |
| Proportional Evaporation | The rate of fluid volume removal proportional to the amount of fluid currently in the cell.<br/><br/>This simulates natural evaporation, where the rate is dependent on surface area/volume. More fluid results in a higher removal rate: `fluid -= fluid * proportionalEvaporation * dt`. |

#### Extra Fluid Layers

![Fluid Simulation Settings Extra Fluid Layers](../../assets/images/flow_fluidsimulationsettings_layers.png)

A simulation can run 1 to 4 fluids in one domain. They share one solver. Extra fluids run concurrently with the first one. This is generally more efficient than running a separate `FluidSimulation` component. One fluid keeps the packed height-and-velocity layout used for a single water surface. Two to four fluids add a coverage texture and per-fluid velocity so each surface clips and flows on its own data.

Fluids sit side by side until you stack them on the **Stack** board. Drag a fluid onto another to sit on it. Drop it onto a second fluid to sit on both. Drop on the same fluid again to stop sitting on it. Drop in empty space or on terrain to unstack. Fluids that sit on the same fluid draw side by side. Fluid 1 stores this on `settings.stackLayers`. Fluids 2 to 4 store it on `extraLayers[].stackLayers`. See [Stacked Fluids](../setup#setup-stacked-fluids) for the full setup, including Render Queue.

When water sits on lava or sludge, those fluids should use a Render Queue around **2400** and water **2510**. 2000 is the terrain queue. The lowest fluid (closest to terrain) should have the lowest queue. URP needs Opaque Texture so screenspace refraction can see the lava or sludge underneath.

Terraform water and lava use two fluids. Fluids 3 and 4 mix, liquify, and contact when those pairs and reactions are enabled.

Fluid 1 uses the top-level physics fields. Fluids 2 to 4 use `extraLayers`. Index 0 is fluid 2. The list always stores three entries. `layerCount` chooses how many are simulated. In C# prefer `GetLayerSettings` and `SetLayerSettings` with a 0-based fluid index. Older assets copy the legacy `secondLayer*` fields into index 0 once.

Each fluid has a display name. Fluid 1 stores it on `layerName` under Wave Simulation Settings. Fluids 2 to 4 store it on `extraLayers[].name`. Empty names show Fluid 1 through Fluid 4. Shaders and `FluidLayerIndex` still use the layer index. The terraform preset names fluid 2 Lava.

| Property | Description |
| :--- | :--- |
| Layer Count | The number of fluids simulated side by side, from 1 to 4.<br/><br/>Each extra fluid runs concurrently with the first one in the same simulation. This is cheaper than running a separate `FluidSimulation` component. <br/>One fluid keeps the fastest packed render data. Two to four fluids add a coverage texture and per-fluid velocity so each surface clips and flows on its own data.<br/>Fluid 1 uses the top-level physics fields. Fluids 2 to 4 use `Extra Layers`.<br/>Fluids sit side by side by default. Drag a fluid onto another on the Stack board to sit it on top. |
| Stack | Board that edits which fluids sit on which.<br/><br/>Shown when Layer Count is 2 or more. Terrain is the bottom. The top of the stack is lighter. Drag a fluid onto another to sit on it. Drop it onto a second fluid to sit on both. Drop on the same fluid again to stop sitting on it. Drop in empty space or on terrain to unstack. Fluids that sit on the same fluid draw side by side. Side by side clears stacking. Water on lava is `SetStackLayers(0, FluidSurfaceLayers.Layer2)`. Default None keeps fluids side by side. |
| Name | Display name for an extra fluid.<br/><br/>Shown as the Extra Fluid Layers header for fluids 2 to 4. Empty shows Fluid 2, Fluid 3, or Fluid 4. Mix pair labels and contact headers use these names. Does not change simulation or shader layer indices. Fluid 1 is named under Wave Simulation Settings. |
| Cell size | Adjusts the internal scale factor of the fluid volume within each cell to control the effective flow speed.<br/><br/>A smaller `cellSize` implies less fluid volume per cell, which results in faster-flowing fluid and more energetic wave behavior for a given acceleration. |
| Wave Damping | Secondary Layer: Adjusts the rate at which wave energy is dissipated over time.<br/><br/>A higher value causes waves and ripples to fade away quickly, leading to a calmer surface, while a lower value allows waves to persist longer. |
| Acceleration | Secondary Layer: The force of acceleration applied to the fluid, which directly controls the speed of wave propagation.<br/><br/>This value simulates the effect of gravity (9.8 m/s^2 is typical) on the fluid and is the primary factor determining how quickly waves travel across the simulation domain. |
| Linear Evaporation | Secondary Layer: The rate of constant (linear) fluid volume removal.<br/><br/>Fluid volume is reduced uniformly at this rate: `fluid -= secondLayerLinearEvaporation * dt`. |
| Proportional Evaporation | Secondary Layer: The rate of fluid volume removal proportional to the amount of fluid currently in the cell.<br/><br/>More fluid results in a higher removal rate: `fluid -= fluid * secondLayerProportionalEvaporation * dt`. |

<a name="flux-fluid-simulation"></a>
### Flux Fluid Simulation

[Flux Fluid Simulation](#flux-fluid-simulation) is the core component of Fluid Frenzy. It handles the full simulation and the components attached to it.

The `FluxFluidSimulation` uses a Flux-based algorithm, often referred to as the **Pipe Model**, to simulate large water bodies. This approach directly calculates the volume exchange (flux) between grid cells, resulting in a highly stable simulation capable of generating very smooth, realistic waves.  

#### The Pipe (Flux) Model
 
 In this model, the fluid domain is discretized into a grid of `vertical columns`. These columns interact with their four neighbors via `virtual pipes`. The simulation determines the flow (flux) through these pipes by calculating the difference in pressure (based on fluid level) between adjacent columns. This method of modeling volume exchange guarantees mass conservation and smooth waves.  

#### Simulation Characteristics

  The system provides the following trade-offs compared to other simulation types:  

| Pros | Cons |
| :--- | :--- |
| Stable at any height. | Higher performance cost. |
| Smoother waves. | Higher VRAM usage. |
| Allows for more complex velocity solving (e.g., vortices). | Decoupled Wave/Velocity: The velocity field is derived from the outflow, causing it to lag behind abruptly changing waves. |
| Control waves and flow mapping separately. |  |

<a name="flux-fluid-simulation-settings"></a>
### Flux Fluid Simulation Settings

Represents the specialized settings for the [Flux Fluid Simulation](#flux-fluid-simulation) solver. This class extends [Fluid Simulation Settings](#fluid-simulation-settings) to include specific properties and parameters unique to the Flux simulation algorithm.

As a [Scriptable Object](#scriptable-object) asset, `FluxFluidSimulationSettings` allows for the reuse and quick modification of a specific Flux simulation profile across multiple [Flux Fluid Simulation](#flux-fluid-simulation) components. This ensures consistency and simplifies rapid iteration on simulation characteristics.  

#### Creation

  To create a new Flux-specific simulation settings asset, navigate to: `Assets > Create > Fluid Frenzy > Flux > Simulation Settings`.  

#### Specialized Flux Properties

 This asset contains all settings that are specific to the "Flux" implementation of the fluid solver, inheriting all universal properties from the base [Fluid Simulation Settings](#fluid-simulation-settings). These properties are used to control the unique behaviors, stability, and optimizations of the Flux algorithm.

| Property | Description |
| :--- | :--- |
| Additive Velocity | Controls whether the newly calculated velocity for the current frame is added to or overwrites the previous frame's velocity.<br/><br/>- **Enabled (Additive)** <br/> The current frame's velocity is accumulated onto the existing velocity map. This is essential for simulating persistent effects like continuous flow, pressure buildup, and rotational momentum (swirls/eddies).<br/> <br/>- **Disabled (Overwrite)** <br/> The velocity map is reset each frame to only contain the velocity calculated from the fluid's movement during that single frame. This typically results in a less continuous, more reactive flow. |
| Velocity Texture Size | Controls the resolution (width and height) of the internal Velocity Field texture.<br/><br/>This texture stores the flow direction and magnitude used for advection. The resolution is often lower than the main fluid grid to save memory and processing time. |
| Padding Percentage | A percentage of padding added to the borders of the velocity flow map.<br/><br/>This padding is specifically designed for use in tiled fluid simulations (currently in **beta**) to ensure smooth flow continuity between adjacent tiles. It should typically be set to 0 if tiling is not used. |
| Advection Scale | Scales the distance the velocity field advects (carries) itself and other data maps like the [Foam Layer](#foam-layer).<br/><br/>A larger value causes the flow patterns, foam, and dynamic flow mapping data to be carried further by the fluid movement each frame, effectively increasing the visual influence of the velocity field. |
| Advection Iterations | Determines the number of Jacobi iterations used to solve for the fluid's pressure field (the incompressible part of the velocity).<br/><br/>This step is crucial for fluid incompressibility. Increasing the iterations improves the accuracy of the pressure solution and reduces volume loss but increases the computational cost. The default value of 5 is generally recommended for visual quality. |
| Velocity Damping | Scales down the accumulated velocity of the fluid each frame to slow down movement when no new acceleration is applied.<br/><br/>This damping acts as a friction or viscosity factor. Higher values dampen the velocity faster, causing the fluid to come to rest more quickly. |
| Velocity Scale | The factor by which the newly generated fluid velocity (outflow) is applied to the final velocity map texture.<br/><br/>This value controls the responsiveness and maximum speed of the flow. A higher scale means the fluid accelerates faster, resulting in more pronounced and quickly-appearing flow patterns. |
| Velocity Max | Clamps the magnitude of the velocity field vector to a maximum value.<br/><br/>This prevents the fluid from accelerating past a defined maximum speed, which helps maintain numerical stability and controls the intensity of the flow. |
| Pressure | Scales the perceived incompressibility of the fluid's velocity field when solving for pressure.<br/><br/>A higher value forces the fluid to "push out" more aggressively to neighboring cells. Tweaking this value significantly influences the size and intensity of swirls/eddies and the pressure buildup around obstacles. |
| Additive Velocity | Secondary Layer: Controls whether the newly calculated velocity is added to or overwrites the previous frame's velocity.<br/><br/>- **Enabled (Additive)** <br/> The current frame's velocity is accumulated onto the existing velocity map. This is essential for simulating persistent effects like continuous flow, pressure buildup, and rotational momentum (swirls/eddies).<br/> <br/>- **Disabled (Overwrite)** <br/> The velocity map is reset each frame to only contain the velocity calculated from the fluid's movement during that single frame. This typically results in a less continuous, more reactive flow. |
| Velocity Scale | Secondary Layer: The factor by which the newly generated fluid velocity is applied to the final velocity map texture.<br/><br/>This value controls the responsiveness and maximum speed of the flow. A higher scale means the fluid accelerates faster, resulting in more pronounced and quickly-appearing flow patterns. |
| Use Custom Viscosity | Enables a custom viscosity control model for the second fluid layer.<br/><br/>When enabled, this feature allows the second fluid to flow more slowly on shallow slopes and stack up to a certain height before flowing, which is useful for simulating highly viscous fluids like lava. |
| Viscosity | Scales the flow speed of the second layer when `Second Layer Custom Viscosity` is enabled.<br/><br/>This factor determines the fluid's viscosity. The fluid volume leaves the cell at a slower rate than its calculated velocity, simulating thicker fluid. A higher value results in more viscous, slower flow. |
| Flow Height | Indicates the minimum height (thickness) the second layer fluid must achieve before it begins to flow significantly on flat or near-flat surfaces.<br/><br/>This simulates the non-Newtonian behavior of highly viscous fluids like lava, where an initial minimum head height is required to overcome internal friction before flow commences. |

<a name="flow-fluid-simulation"></a>
### Flow Fluid Simulation

[Flow Fluid Simulation](#flow-fluid-simulation) is the core component of Fluid Frenzy. It handles the full fluid simulation based on the 2D Shallow Water Equations (SWE) approach for large bodies of water.

The `FlowFluidSimulation` leverages the **Shallow Water Equations (SWE)** to simulate large water bodies such as rivers, lakes, and oceans by treating the fluid as a 2D height field. This velocity-based model is computationally efficient, allowing for real-time performance and multiple simulation iterations per frame.

#### The 2D Height Field Model

The simulation models large bodies of water (like rivers, lakes, and oceans) using a highly efficient `2D Height Field`. This model is a streamlined version of full 3D fluid dynamics, designed for fast, real-time performance. It tracks two main components across a grid: the `Height Field` (`h`), which manages the overall water level, and the `Horizontal Velocity Field` (`v`), which controls the direction and speed of the flow. This approach is key to capturing realistic horizontal phenomena like strong river currents, swirling whirlpools, and how objects are pushed by the flow-features that simpler wave simulations miss.

#### Performance and Stability

The solver is built for maximum speed and runs on a `Fixed Timestep`. To maintain accuracy and stability regardless of the rendering frame rate, the simulation employs several techniques:

 
- **Adaptive Stepping** 
 The simulation will run multiple times per frame to catch up if the frame rate drops, or skip a frame if the frame rate is higher than the simulation's fixed timestep.
 
 
- **Clamping** 
 Limits the water's maximum flow speed and ensures the water level never dips below the terrain (`h >= 0`). This is vital for stability, especially in dynamic, high-energy water scenes.
 
 
- **Overshooting Reduction** 
 Automatically detects and smooths out unnatural wave artifacts that appear when large waves transition too quickly into shallow areas, making breaking waves look more convincing.

#### Solver

![Flow Fluid Simulation Solver](../../assets/images/flow_fluidsimulation_slice_solver.png)

| Property | Description |
| :--- | :--- |
| Iterations | The number of internal sub-steps (iterations) the simulation performs per frame to increase numerical stability and accuracy.<br/><br/>This value represents a trade-off between stability and performance.<br/>- **Stability** <br/> A smaller `Cell World Size` (higher spatial detail) or faster effective fluid movement requires more iterations to prevent the simulation from becoming unstable.<br/> <br/>- **Performance** <br/> Each iteration executes the core simulation logic, meaning increasing this value directly and linearly increases the GPU computation cost. |

#### Ocean FFT Coupling

![Flow Fluid Simulation Ocean FFT Coupling](../../assets/images/flow_fluidsimulation_slice_oceanfft.png)

When a scene uses [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) with `Ocean Fft Enabled`, large-scale ocean displacement is generated from [Ocean Fft Settings](../fluid_rendering_components#fft-generator-settings). Each [Flow Fluid Simulation](#flow-fluid-simulation) tile can receive that motion on the shallow-water solver so open-ocean swells and local simulation flow stay aligned.

**Copy** and **Paste** on this section copy the coupling settings onto another Flow Fluid Simulation. The clipboard lasts until Unity closes.

The Inspector groups these options under **Physics** and **Rendering**:

- **Physics**: How ocean FFT motion drives this tile. `Flow Influence` pushes velocity. `Height Influence` adds the wave height into the fluid so crests can bend in the shallows. `Coupling Noise` makes both look more patchy. Depth and elevation bands control where this is active. Set both influences to `0` to turn coupling off.
- **Rendering**: Fades ocean FFT displacement and normals near shallow water or above the ocean reference height. These settings are visual only unless `Ocean Fft Elevation Fade Affects Physics` is enabled.

| Property | Description |
| :--- | :--- |
| Flow Influence | How much the large-scale ocean waves from the world renderer push this tile's fluid flow.<br/><br/>Requires a world renderer with ocean FFT enabled. Set to 0 to turn off. Higher values make coastlines and shallow areas follow the ocean swells more closely. |
| Height Influence | How strongly ocean FFT waves change this tile's fluid height.<br/><br/>Needs a world renderer with ocean FFT on. Unlike Flow Influence (which pushes velocity), this adds the wave up-and-down into the simulation so crests can bend and break in shallow water. Start low. High values can make the sim unstable. Uses the same depth band and elevation fade as Flow Influence. |
| Coupling Noise | How patchy the ocean FFT coupling looks (0 = even, 1 = blotchy).<br/><br/>Affects both height and flow coupling. Higher values make shore waves come in broken sets instead of one long sheet. |
| Ocean Fft Height Coupling Depth Band | Controls how ocean wave push fades in and out based on fluid depth on this tile.<br/><br/>Depth is measured in meters above the terrain clip height. The first two values set where coupling starts and reaches full strength. The last two set where it fades out again in deeper fluid. Set the last two to very large values to keep full coupling at all depths. |
| Ocean Fft Render Depth Fade Enabled | Fade out ocean wave displacement and normals where the fluid is shallow on this tile.<br/><br/>Visual effect only. Does not change simulation physics. Use with the render depth band below to soften FFT detail where the fluid column is thin. |
| Ocean Fft Render Depth Fade Min | Fluid depth below which ocean wave visuals start to fade out.<br/><br/>Measured in meters above the terrain clip height. Left handle on the render depth band slider. |
| Ocean Fft Render Depth Fade Full | Fluid depth at which ocean wave visuals reach full strength.<br/><br/>Measured in meters above the terrain clip height. Right handle on the render depth band slider. |
| Ocean Fft Elevation Fade Enabled | Fade ocean wave visuals as the fluid surface rises above the ocean's reference height.<br/><br/>Helps raised or inland fluid stay calm while the open ocean keeps full wave detail. |
| Ocean Fft Elevation Fade Affects Physics | Reduce ocean wave push using the shared elevation fade band.<br/><br/>Independent of `Ocean Fft Elevation Fade Enabled`. Use to keep full visual waves while softening flow coupling on raised fluid. |
| Ocean Fft Elevation Fade Start | Height above the ocean reference where wave influence begins to drop off.<br/><br/>Measured in meters. Left handle on the elevation band slider. |
| Ocean Fft Elevation Fade End | Height above the ocean reference where wave influence reaches zero.<br/><br/>Measured in meters. Right handle on the elevation band slider. |

<a name="flow-fluid-simulation-settings"></a>
### Flow Fluid Simulation Settings

Represents the specialized settings for the [Flow Fluid Simulation](#flow-fluid-simulation) solver. This class extends [Fluid Simulation Settings](#fluid-simulation-settings) to include specific properties and parameters unique to the Flow simulation algorithm.

As a [Scriptable Object](#scriptable-object) asset, `FlowFluidSimulationSettings` allows for the reuse and quick modification of a specific Flow simulation profile across multiple [Flow Fluid Simulation](#flow-fluid-simulation) components. This ensures consistency and simplifies rapid iteration on simulation characteristics.  

#### Creation
 
 To create a new Flow-specific simulation settings asset, navigate to: `Assets > Create > Fluid Frenzy > Flow > Simulation Settings`.  

#### Specialized Flow Properties

 This asset contains all settings that are specific to the "Flow" implementation of the fluid solver, building upon the universal properties inherited from the base [Fluid Simulation Settings](#fluid-simulation-settings). These properties control the unique behaviors and optimizations of the Flow algorithm.

![Flow Fluid Simulation Settings Overshooting](../../assets/images/flow_fluidsimulationsettings_overshooting.png)

| Property | Description |
| :--- | :--- |
| Max Acceleration | Clamps the magnitude of the fluid's acceleration to a maximum value per frame.<br/><br/>Limiting acceleration is a stability measure, as it prevents sudden, large forces from being applied to the fluid. This helps control the rate at which fluid speed changes and improves the overall stability of the simulation. |
| Max Velocity | Clamps the magnitude of the velocity field vector to a maximum value.<br/><br/>This prevents the fluid from accelerating past a defined maximum speed, which helps maintain numerical stability and controls the intensity of the flow. |
| Overshooting Reduction | Enables a technique to mitigate the amplification of wave heights that can occur when waves transition from deep to shallow water.<br/><br/>This feature prevents "spiking" artifacts from appearing at the edges of waves, particularly in areas of rapid depth change, by applying a necessary correction factor. |
| Overshooting Edge | A threshold that determines the sensitivity for detecting a significant change in wave height (a "wave edge") as the fluid transitions into shallow areas.<br/><br/>A lower value makes the reduction system more sensitive, applying the correction to smaller wave changes. |
| Overshooting Scale | A scaling factor that adjusts the magnitude of the correction applied to reduce overshooting at detected wave edges.<br/><br/>This controls how aggressively the "spiking" artifacts are dampened. A higher value results in a stronger smoothing effect. |
| Max Acceleration | Secondary Layer: Clamps the magnitude of the second fluid layer's acceleration to a maximum value per frame.<br/><br/>Limiting acceleration is a stability measure, as it prevents sudden, large forces from being applied to the fluid. This helps control the rate at which fluid speed changes and improves the overall stability of the simulation. |
| Max Velocity | Secondary Layer: Clamps the magnitude of the second fluid layer's velocity vector to a maximum value.<br/><br/>This prevents the fluid from accelerating past a defined maximum speed, which helps maintain numerical stability and controls the intensity of the flow. |

<div style="page-break-after: always;"></div>
___

<a name="fluid-simulation-static"></a>
### Fluid Simulation Static

[Fluid Simulation Static](#fluid-simulation-static) plays back a [Fluid Surface Bake](#fluid-surface-bake) without a live solver. Height stays still. [Flow Mapping](#flowmapping) can still scroll surface textures along the baked velocity.

Export a bake from a running [Fluid Simulation](#fluid-simulation). Assign it here. Set the surface **Mode** to Static and point the [Fluid Renderer](../fluid_rendering_components#fluid-renderer) at this component. Height and velocity are copied to the CPU once so buoyancy and other height queries can sample the frozen field.

See [Baked Surface Playback](../setup#setup-baked-surface) for the full export and playback steps.

| | |
| :--- | :--- |
| **Pros** | **Cons** |
| No solver cost at runtime. | Height does not change. |
| Flow mapping still animates the surface. | No wakes, pouring, or modifiers writing into the bake. |
| Buoyancy can sit on the frozen field. | Dynamic flow mapping is not used. |
| Same water and lava shaders as a live sim. | HDRP Water Surface mode needs a live sim. |

| Property | Description |
| :--- | :--- |
| [Surface Bake](#fluid-surface-bake) | The Surface Bake this simulation uses.<br/><br/>Export this from a live simulation while Preview or Play Mode is running. |

<a name="fluid-surface-bake"></a>
### Fluid Surface Bake

Textures and values captured from a [Fluid Simulation](#fluid-simulation). Assign this on a [Fluid Simulation Static](#fluid-simulation-static). Height stays still. Flow mapping can still scroll surface textures.

Export from the simulation inspector or the Debugger while Preview or Play Mode is running. Then assign the bake on a [Fluid Simulation Static](#fluid-simulation-static) and set the surface Mode to Static.

Packed **Render Data** is height in RG and velocity in BA. That is the same layout as the live height and velocity texture.

Cell count is taken from the render data size minus one. Terrain and foam UV scale skip ghost cells from the size difference versus render data. You do not set those by hand.

To create an empty asset, navigate to: `Assets > Create > Fluid Frenzy > Surface Bake`. Export is the usual path. It writes the textures and fills the fields.

| Property | Description |
| :--- | :--- |
| Render Data | Packed height (RG) and velocity (BA).<br/><br/>Same layout as the live height and velocity texture. Height stays frozen. Velocity still drives Static and StaticFast flow mapping. |
| Normals | Normal map of the fluid surface.<br/><br/>Copied from the live simulation at export. Used for lighting and shoreline fade. |
| Terrain | Terrain height used for shoreline fade.<br/><br/>Required. Shoreline fade is wrong without it. |
| Foam | Optional foam mask. Null skips foam.<br/><br/>This is a still image. Foam does not advect after export. |
| Dimension | World-space XZ size of the simulation. |
| Cell Size | Cell size of the simulation.<br/><br/>Copied from the live solver at export. This is the solver scale. It is not world size divided by cell count. |
| Clip Height | Height clip used by the surface shaders.<br/><br/>Copied from the live simulation at export. |
| Terrain Scale | Terrain height scale.<br/><br/>Unity Terrain uses this as the terrain height. |
| Terrain Type | Terrain source type.<br/><br/>Copied from the live simulation at export. Unity Terrain always unpacks the heightmap. |
| [Flow Mapping Settings](#flowmap-settings) | Flow mapping settings. Shared by reference.<br/><br/>Use Static or StaticFast. Dynamic is not used on a bake. |

<div style="page-break-after: always;"></div>
___

<a name="foam-layer"></a>
### Foam Layer

[Foam Layer](#foam-layer) is an [Fluid Layer](#fluid-layer) that can be attached to the [Fluid Simulation](#fluid-simulation). It generates a foam map based on the current state of the [Fluid Simulation](#fluid-simulation). There are several inputs from the [Fluid Simulation](#fluid-simulation) that are used to generate this map (Pressure, Y Velocity, and Slope). The influence of each of these inputs can be controlled by the [Foam Layer Settings](#foam-layer-settings). Note: This component lives on a GameObject but also needs to be added to the Layers list of the Fluid Simulation.

| Property | Description |
| :--- | :--- |
| [Settings](#foam-layer-settings) | The [Foam Layer Settings](#foam-layer-settings) that this [Foam Layer](#foam-layer) will use to generate it's foam mask. |

<a name="foam-layer-settings"></a>
### Foam Layer Settings

A [Scriptable Object](#scriptable-object) asset containing configuration parameters for a [Foam Layer](#foam-layer).

Using a settings asset allows for easy reuse and centralized modification of foam behaviors across multiple [Foam Layer](#foam-layer) instances. 

 To create a new settings asset, navigate to: `Assets > Create > Fluid Frenzy > Foam Layer Settings`.

![Foam settings](../../assets/images/foamsettings.png)

#### Foam Render Settings

| Property | Description |
| :--- | :--- |
| Texture Size | The resolution of the generated foam mask texture.<br/><br/>Higher resolutions provide sharper foam details but require more memory and GPU processing power. <br/>It is generally recommended to match the aspect ratio of the fluid simulation grid. |

#### Foam Decay Settings

| Property | Description |
| :--- | :--- |
| Exponential Decay Rate | How quickly existing foam fades away over time.<br/><br/>Higher values make foam disappear faster. This applies to all foam on the mask, not just pressure foam. |
| Linear Decay Rate | A fixed amount of foam removed each update, on top of the exponential fade.<br/><br/>Useful for clearing low leftover foam so thin trails do not linger forever. |
| Diffusion Rate | How quickly foam diffuses to neighboring texels.<br/><br/>A normalized blend factor from 0 (no spread) to 1 (fully equalize with neighbors each update). |

#### Foam Pressure Settings

| Property | Description |
| :--- | :--- |
| Apply Pressure Foam | Toggles the generation of foam based on internal fluid pressure.<br/><br/>Note: This feature is strictly for use with [Flux Fluid Simulation](#flux-fluid-simulation). The alternative [Flow Fluid Simulation](#flow-fluid-simulation) does not calculate internal pressure fields, so enabling this will have no effect in that mode. |
| Pressure Range | Defines the pressure threshold range for foam generation.<br/><br/>- **X (Min)** <br/> Pressure values below this threshold generate no foam.<br/> <br/>- **Y (Max)** <br/> Pressure values above this threshold generate the maximum amount of foam.<br/> <br/><br/>Intermediate values are interpolated using Smoothstep. |
| Pressure Increase Amount | The rate at which foam accumulates per frame when fluid pressure exceeds the `Pressure Range` minimum. |

#### Foam Wave Settings

| Property | Description |
| :--- | :--- |
| Apply Wave Foam | Toggles foam on breaking wave crests.<br/><br/>Uses the same rules as breaking wave splashes on the [Fluid Particle Generator](#fluid-particle-generator).<br/>Foam appears where the wave is steep, rising quickly, and at a sharp peak. |
| Breaking Wave Foam Amount | How much foam is added each update when a breaking wave is detected. |
| Steepness Threshold | The minimum wave steepness required before breaking-wave foam appears.<br/><br/>Higher values restrict foam to sharper wave peaks. Match the Particle Generator steepness setting for spray and foam that line up. |
| Rise Rate Threshold | The minimum upward motion of the surface required before breaking-wave foam appears.<br/><br/>Match the Particle Generator rise rate setting for spray and foam that line up. |
| Wave Length Threshold | Helps ignore small ripples when detecting breaking waves.<br/><br/>More negative values allow foam on smaller waves. Match the Particle Generator wave length setting for spray and foam that line up. |

#### Shallow Foam Settings

| Property | Description |
| :--- | :--- |
| Apply Shallow Foam | Toggles the generation of foam in shallow water areas where fluid velocity is high.<br/><br/>This is useful for simulating shorelines or river rapids where water churns against the ground. |
| Shallow Foam Amount | The maximum intensity of foam added when the shallow water criteria are met. |
| Shallow Velocity Range | Defines the velocity range required to generate foam in shallow water.<br/><br/>- **X (Min)** <br/> Fluid speeds below this value generate no foam, even if the water is shallow.<br/> <br/>- **Y (Max)** <br/> Fluid speeds above this value generate maximum foam.<br/> <br/><br/>Intermediate values are interpolated using Smoothstep. |
| Shallow Depth | The depth threshold for shallow water foam.<br/><br/>Foam will only be generated in areas where the fluid depth is less than this value (and velocity requirements are met). |

#### Turbulence Foam Settings

| Property | Description |
| :--- | :--- |
| Apply Turbulence Foam | Toggles the generation of foam based on velocity gradients (turbulence).<br/><br/>Calculates foam based on the curl or difference in velocity vectors between adjacent cells. |
| Turbulence Foam Amount | The intensity multiplier for foam generated by turbulence. |
| Turbulence Foam Threshold | The minimum turbulence value required to begin generating foam. |
| Wave Exponential Decay Rate | The rate at which wave-based foam decays exponentially per frame. |
| Wave Linear Decay Rate | The constant amount of wave-based foam subtracted from the mask per frame (Linear Decay). |

___

<a name="heat-layer"></a>
### Heat Layer

[Heat Layer](#heat-layer) is an optional [Fluid Layer](#fluid-layer) for lava glow. It stores one heat map from 0 to 1. The hot fluid writes heat and carries the map with its velocity. Without this layer, [Lava](../fluid_rendering_components#lava) still glows from flow speed.

Add it from **Add Layer > Heat Layer** on the [Fluid Simulation](#fluid-simulation). That creates the component and a [Heat Layer Settings](#heat-layer-settings) asset. The component must stay in the simulation's Layers list.

URP and Built-in `FluidFrenzy/Lava` sample the map instead of speed. `FluidFrenzy/HDRP/Lava` still uses speed. The map is not packed into a [Water World Renderer](../fluid_rendering_components#water-world-renderer) atlas.

| Property | Description |
| :--- | :--- |
| [Settings](#heat-layer-settings) | The HeatLayerSettings asset used to build and update this heat map. |

<a name="heat-layer-settings"></a>
### Heat Layer Settings

A [Scriptable Object](#scriptable-object) asset containing configuration parameters for a [Heat Layer](#heat-layer).

Using a settings asset allows the same heat behavior to be shared across simulations.

To create a new settings asset, navigate to: `Assets > Create > FluidSimulation > Heat Settings`.

#### Heat Map

| Property | Description |
| :--- | :--- |
| Texture Size | Resolution of the heat map. Match the simulation grid when you can. Changing this needs the simulation to rebuild. |
| Hot Layer | Fluid that writes heat and advects the map. None is treated as Layer 1.<br/>Set the lava material Layer to this same fluid. |
| Velocity Range | Velocity where heat starts, and velocity where heat is full. Slower fluid adds no heat. This does not change how the fluid moves. |
| Response | How quickly heat follows the current velocity. Higher values catch up sooner. Units are per second. This is not the speed that carries the map. The map is always carried with the hot fluid. |

#### Noise

| Property | Description |
| :--- | :--- |
| Noise | Drifting patches that vary the heat while the hot fluid is present. |
| Range | Weakest and strongest heat the patches can apply. 1 is full heat. Higher values are clamped to full heat. |
| Scale | How many patches fit across the map. Higher values make them smaller. |
| Scroll | How fast the patches drift, in map lengths per second. |

#### Ambient Cooling

| Property | Description |
| :--- | :--- |
| Exponential Rate | How quickly heat fades on every cell, including where the hot fluid is still present.<br/><br/>Per second. Cooling Layers replaces this rate. |
| Linear Rate | Heat removed each second after the exponential rate. This runs on every cell, including when a cooling layer is active. |

#### Cooling Layers

| Property | Description |
| :--- | :--- |
| Layers | Fluids that cool the map when they are deeper than `Cool Depth`.<br/>The hot layer is ignored here so lava does not cool itself. |
| Depth | A cooling fluid shallower than this keeps the Exponential Rate from Ambient Cooling. |
| Exponential Rate | Cooling used instead of Ambient Cooling where a cooling fluid is deeper than Depth.<br/><br/>Per second. This does not stack with Ambient Cooling. |

#### Spread

| Property | Description |
| :--- | :--- |
| Diffusion | How much each cell blends with its neighbors. 0 keeps sharp edges. |

___

<a name="wetness-layer"></a>
### Wetness Layer

[Wetness Layer](#wetness-layer) is an [Fluid Layer](#fluid-layer) that can be attached to the [Fluid Simulation](#fluid-simulation). It generates a residual wetness mask from the current fluid height field. Cells with fluid above the [Depth Threshold](#wetness-layer-settings) soak toward fully wet, then the mask decays after the fluid recedes. The mask is not advected with the flow. Note: This component lives on a GameObject but also needs to be added to the Layers list of the Fluid Simulation.

The mask is bound as a global shader texture so shoreline terrain and custom materials can appear darker and more reflective where water has just left. [Simple Terrain](../terrain#simple-terrain) and [Terraform Terrain](../terrain#terraform-terrain) sample it from the assigned [Fluid Simulation](#fluid-simulation). Unity Terrain can use `FluidFrenzy/BiRP/Terrain/Standard (Wet)` or `FluidFrenzy/URP/Terrain/Lit (Wet)`. Custom ShaderGraph materials can sample it with the [SampleWetness](../c_interaction_scripting#using-shadergraph) nodes. On a [Water World Renderer](../fluid_rendering_components#water-world-renderer), matching tiles are packed into a wetness atlas automatically.

| Property | Description |
| :--- | :--- |
| [Settings](#wetness-layer-settings) | The [Wetness Layer Settings](#wetness-layer-settings) that this [Wetness Layer](#wetness-layer) will use to generate it's wetness mask. |

<a name="wetness-layer-settings"></a>
### Wetness Layer Settings

A [Scriptable Object](#scriptable-object) asset containing configuration parameters for a [Wetness Layer](#wetness-layer).

Using a settings asset allows for easy reuse and centralized modification of wetness decay across multiple [Wetness Layer](#wetness-layer) instances.

 To create a new settings asset, navigate to: `Assets > Create > Fluid Frenzy > Wetness Layer Settings`.

![Wetness settings](../../assets/images/wetmap_settings.png)

#### Rendering Settings

| Property | Description |
| :--- | :--- |
| Texture Size | The resolution of the generated wetness mask texture.<br/><br/>Higher resolutions provide a sharper shoreline but require more memory and GPU processing power.<br/>It is generally recommended to match the aspect ratio of the fluid simulation grid. |
| Depth Threshold | Fluid height above this value starts soaking the mask toward fully wet.<br/><br/>Measured in the same units as the simulation fluid height field. Lower values wet shallower puddles; higher values restrict wetness to deeper water. |

#### Decay Settings

| Property | Description |
| :--- | :--- |
| Exponential Decay Rate | How quickly existing wetness fades away over time.<br/><br/>Higher values make the shoreline dry faster. |
| Linear Decay Rate | A fixed amount of wetness removed each update, on top of the exponential fade.<br/><br/>Useful for clearing low leftover wetness so thin trails do not linger forever. |

___

<a name="flowmapping"></a>
### Fluid Flow Mapping

**Fluid Flow Mapping** is an extension layer that enables and controls [*flow mapping*](https://catlikecoding.com/unity/tutorials/flow/directional-flow/) functionality in the simulation and rendering side of Fluid Frenzy. The layer generates the *flow map* procedurally using the flow of the fluid simulation. The rendering data is automatically passed to the material assigned to the [Fluid Renderer](#fluid-rendering-components). There are several settings to control the visuals of the flow mapping in the layer which can be set in the [Fluid Flow Mapping Settings](#flowmap-settings) asset assigned to this layer.

On a live [Fluid Simulation](#fluid-simulation) this component lives on a GameObject and also needs to be added to the Layers list. On a [Fluid Simulation Static](#fluid-simulation-static), assign it on the [Fluid Renderer](../fluid_rendering_components#fluid-renderer) only. Use **Static** or **StaticFast**. Dynamic needs a live solver UV buffer, so a bake falls back to Static.

- **Settings** - a [Fluid Flow Mapping Settings](#flowmap-settings) asset which holds the settings to be used for this Flow Mapping Layer

<a name="flowmap-settings"></a>
### Fluid Flow Mapping Settings

A [Scriptable Object](#scriptable-object) asset containing configuration parameters for [Fluid Flow Mapping](#fluid-flow-mapping).

Using a settings asset allows for easy reuse and centralized modification of flow mapping behaviors across multiple simulation instances. 

 To create a new settings asset, navigate to: `Assets > Create > Fluid Frenzy > Flow Mapping Settings`.

 ![Flow mapping settings](../../assets/images/flowmappingsettings.png)

| Property | Description |
| :--- | :--- |
| Flow Mapping Mode | Defines the technique used to render the fluid's surface flow and texture advection.<br/><br/>- **`Off`** <br/> No flow mapping is applied.<br/> <br/>- **`Static`** <br/> Three-phase static flow mapping (best quality, three texture samples per lookup).<br/> <br/>- **`StaticFast`** <br/> Two-phase static flow mapping (two samples, triangle blend; phase speed controls crossfade only).<br/> <br/>- **`Dynamic`** <br/> Utilizes a separate simulation buffer to calculate UV offsets. The UVs are advected over time, similar to the velocity field and foam mask. This allows for complex swirling effects but may accumulate distortion over longer periods. |
| Flow Speed | A multiplier applied to the velocity vectors when calculating UV offsets.<br/><br/>Higher values create the appearance of faster-moving fluid but increase the visual distortion (stretching) of the surface texture. |
| Flow Phase Speed | Controls the frequency at which the flow map cycle resets to its original UV coordinates.<br/><br/>Continuous advection eventually distorts textures beyond recognition. To prevent this, the system resets the UVs periodically.<br/><br/>Increasing this value makes the reset occur more frequently, reducing maximum distortion. To hide the visual "pop" during a reset, the texture is sampled multiple times with offset phases and blended based on this cycle speed. |
| Flow Advect Velocity Max | Caps simulation velocity magnitude used when advecting the dynamic flow UV buffer (Flow solver units).<br/><br/>Only applied for [Flow Fluid Simulation](#flow-fluid-simulation) velocity. `0` disables clamping. Flux simulations are never clamped here.<br/>Try half of the Flow simulation `velocityMax` (e.g. 5 when max is 10) to reduce stretch on steep slopes and spawn bursts. |
| Flow Jump UV | UV jump when a flow phase wraps, in texture-tile units (0-1 per repeat), not world meters. Applied after texcoord * tiling. |

___

<a name="erosion-layer"></a>
### Erosion Layer

![Erosion Layer](../../assets/images/erosionlayer.png)

The [Erosion Layer](#erosion-layer) is an extension layer for the [Fluid Simulation](#fluid-simulation) that simulates physically-based `hydraulic erosion, slope-based slippage, and terrain modification` based on the fluid's state and terrain slope.

The `Erosion Layer` is a texture-based system that analyzes the fluid simulation's state (fluid height and velocity) and the terrain's geometry to dynamically modify the ground. Modifications are applied directly to the associated terrain input (e.g., `SimpleTerrain` or `TerraformTerrain`) and fed back into the simulation to affect fluid flow.  

#### Multi-Layer Terrain System

 The erosion system allows you to define up to `eight distinct terrain layers` (four by default on the GPU height texture). Add a fifth **Layer Settings** entry or more to allocate the second height target for layers 5–8. Each layer has its own properties (e.g., hardness, color). The layers are structured from the bottom up:  
- **Layer Structure** The first element (Layer 0) represents the bottom-most layer (e.g., bedrock), and each subsequent element represents the material stacked on top. 
- **User Clarity** For clarity in the editor, you can give each layer a custom name (e.g., "Rock," "Soil," or "Snow") to help keep track of what it represents.   

To render and sculpt layers 5–8, also enable [eight-layer terrain](../terrain#eight-layer-terrain) on the terrain data and material.


#### Terrain Modification Processes

##### 1. Hydraulic Erosion (Water-Based)

 This process converts terrain material into **sediment** using two-dimensional textures, driven by the fluid's velocity field. Hydraulic erosion uses fluid 1. A cell that also holds another fluid does not erode.  
-  **Erosion** Higher fluid velocity removes terrain material from the heightmap and transfers it into a Sediment Map.  
-  **Transport** The Sediment Map is continuously updated and moved across the grid. **Back Trace** follows the velocity field (the default). **Conservative Flux** moves sediment with the Flux solver face outflow so grid totals stay balanced on closed borders. Conservative Flux falls back to Back Trace on a [Flow Fluid Simulation](#flow-fluid-simulation). Enable **Full Precision Sediment** with Conservative Flux so small erode and deposit amounts are not rounded away.  
-  **Deposition** Sediment is redeposited back onto the terrain heightmap in areas where the fluid flow is slower.    
-  **Water tint** When **Tint Water** is enabled, carried sediment stains the water from each layer's **Sediment Color**. It is off by default so other water stays clear. Do not put sediment colours on the water material. 

##### 2. Slope-Based Slippage

 This process simulates gravity-driven effects (like landslides and thermal erosion). Material is removed and shifted to lower areas wherever the terrain's slope angle exceeds a configurable threshold (the material's angle of repose), helping to smooth steep cliffs over time.

| Property | Description |
| :--- | :--- |
| Terrain Layer | Identifies specific vertical layers within the terrain structure. |
| Terrain Layer Mask | A bitmask used to select multiple `Terrain Layer`s simultaneously. |
| Splat Channel | Identifies a specific color channel in a texture or splatmap. |
| Slippage | Toggles material slippage.<br/><br/>When enabled, material on steep slopes will naturally slide down to lower areas, smoothing the terrain over time. |
| Slippage Angle | The angle limit for slopes, in degrees.<br/><br/>Terrain slopes steeper than this angle will trigger slippage, causing material to slide down. |
| Slope Smoothness | Controls the intensity of the slippage effect.<br/><br/>Higher values result in more aggressive smoothing of slopes that exceed the `Slippage Angle`. |
| Hydraulic Erosion | Toggles hydraulic erosion.<br/><br/>When enabled, fluid 1 wears down the terrain and transports sediment based on velocity and turbulence. Erosion turns off in a cell that also holds another fluid. |
| Max Sediment | The maximum amount of sediment a fluid cell can carry.<br/><br/>Once the sediment carried by the fluid reaches this limit, no further erosion will occur in that cell until material is deposited elsewhere. |
| Sediment Dissolve Rate | The rate at which solid terrain is picked up by the fluid.<br/><br/>Higher values cause the terrain to erode faster, provided the fluid has not reached its `Max Sediment` capacity. |
| Sediment Deposit Rate | The rate at which carried sediment settles back onto the terrain.<br/><br/>Deposition occurs when the fluid slows down or when the carried material exceeds the capacity defined by `Max Sediment`. |
| Min Tilt Angle | Defines the minimum slope angle required for full hydraulic erosion efficiency.<br/><br/>This value modulates erosion based on the terrain's tilt.<br/>- **0 Degrees** <br/> No restriction. Flat surfaces erode at the same rate as slopes.<br/> <br/>- **High Degrees** <br/> Limits erosion primarily to steeper slopes, preserving flat areas. |
| Sediment Advection Speed | The speed at which sediment moves with the fluid flow.<br/><br/>Higher values transport material further across the world before it deposits.<br/><br/>With `Back Trace`, very high speeds may cause sediment to vanish at grid edges because that path is not strictly mass-conserving.<br/><br/>With `Conservative Flux`, this value scales how much carried sediment moves with each face outflow step. Grid totals stay balanced on closed borders. |
| High Precision Advection | Toggles a higher-fidelity movement calculation for sediment.<br/><br/>When enabled, the simulation uses a more accurate method to move sediment. <br/>This prevents sediment from artificially fading away due to calculation errors but increases the GPU performance cost. |
| Sediment Transport | How carried sediment moves with the water.<br/><br/>Back Trace uses velocity advection (the default). Conservative Flux uses Flux solver outflow on Flux simulations only. It ignores High Precision Advection. Sediment Advection Speed still applies in both modes. Conservative Flux falls back to Back Trace on the Flow solver. |
| Full Precision Sediment | Store carried sediment in 32-bit float textures instead of half precision.<br/><br/>Terrain heightmaps use float. Half sediment can round small erode/deposit amounts when material moves between ground and water.<br/>Uses more VRAM. Applied when the layer is initialized. Changing this at runtime does not recreate textures until re-init. |
| Tint Water | Tints water from carried sediment using each layer's [Erosion Settings](#erosion-settings).<br/><br/>Off leaves water colour unchanged and skips the colour compose blit.<br/>When enabled, carried sediment stains absorption, shortens visibility, and adds silt scatter.<br/>Murkiness scales that extra opacity and silt scatter. 1 is the default. 0 is colour only. |
| Murkiness | How much carried sediment shortens visibility and fills in silt scatter.<br/><br/>1 is the default look. Higher values make the water more opaque. 0 is colour only, with no extra murk.<br/>Does not change the dirt hue. That stays on per-layer [Erosion Settings](#erosion-settings). |
| [Layer Settings](#erosion-settings) | A list of erosion configurations, allowing different physical properties to be applied to different terrain layers. |

<a name="erosion-settings"></a>
### Erosion Settings

Contains configuration parameters for erosion behavior specific to a single terrain layer.

| Property | Description |
| :--- | :--- |
| Name | The display name for this settings entry. |
| Slippage | Toggles material slippage.<br/><br/>When enabled, material on steep slopes will naturally slide down to lower areas, smoothing the terrain over time. |
| Slippage Angle | The angle limit for slopes, in degrees.<br/><br/>Terrain slopes steeper than this angle will trigger slippage, causing material to slide down. |
| Slope Smoothness | Controls the intensity of the slippage effect.<br/><br/>Higher values result in more aggressive smoothing of slopes that exceed the `Slippage Angle`. |
| Hydraulic Erosion | Toggles hydraulic erosion.<br/><br/>When enabled, fluid 1 wears down the terrain and transports sediment based on velocity and turbulence. Erosion turns off in a cell that also holds another fluid. |
| Max Sediment | The maximum amount of sediment a fluid cell can carry.<br/><br/>Once the sediment carried by the fluid reaches this limit, no further erosion will occur in that cell until material is deposited elsewhere. |
| Sediment Dissolve Rate | The rate at which solid terrain is picked up by the fluid.<br/><br/>Higher values cause the terrain to erode faster, provided the fluid has not reached its `Max Sediment` capacity. |
| Sediment Deposit Rate | The rate at which carried sediment settles back onto the terrain.<br/><br/>Deposition occurs when the fluid slows down or when the carried material exceeds the capacity defined by `Max Sediment`. |
| Sediment Color | Colour the water takes on while carrying this layer's sediment.<br/><br/>RGB is the absorption dirt colour. Alpha is how strongly this layer's mass tints the water.<br/>Suspended sediment also shortens visibility and fills in with a lighter silt scatter derived from this colour.<br/>That fog is what reads as particles in the water.<br/>Default RGB is a dirt brown. Carried mass is curved so small amounts still reach this colour.<br/>Screenspace Tint and Alpha use water Color as the fade-to tint. This colour shifts that tint and raises opacity.<br/>Opaque tints the solid water colour. |

<a name="terraform-layer"></a>
### Terraform Layer

![Terraform Layer](../../assets/images/terraformlayer.png)

The [Terraform Layer](#terraform-layer) is an advanced extension of the [Erosion Layer](#erosion-layer) that enables dynamic **terrain synthesis and multi-fluid interaction** (e.g., "God game" mechanics) by simulating complex layer transformations.

The `Terraform Layer` extends the base erosion system by adding highly customizable rules for material transformation between fluid and terrain layers. This facilitates complex real-time behaviors like fluid mixing, liquefaction, and contact-based reactions that modify both the terrain heightmap and splatmap.  

#### Liquefaction (Solid Terrain to Fluid)

 This feature allows a terrain layer (e.g., snow or ice) to dissolve into a selected fluid layer (e.g., water) over time. You can configure the `Liquify Rate` and the `Liquify Amount` (conversion ratio of terrain height to fluid depth) independently for each terrain layer.  

#### Fluid Contact Reactions (Fluid and Terrain)

 This system allows each terrain layer to react specifically when it comes into contact with any of the fluid layers. Reactions can be configured to:  
- **Dissolve** Consume the terrain and/or the fluid over time. 
- **Convert** Change the terrain into a new terrain layer (with a new splat channel) or convert the terrain into a different fluid layer (e.g., snow reacting to `Lava` to create `Water`). 
- **Volume Control** Adjust the `Terrain Volume` and `Fluid Volume` multipliers to simulate material expansion or compression during the transformation.   

#### Fluid Mixing (Fluid + Fluid to Solid Terrain)

 When two different fluid layers occupy the same cell, this system can be triggered to simulate a reaction (e.g., water and lava mixing to cool and solidify into rock). Each distinct pair has its own Mix, Rate, Scale, Deposit, Layers, and Splat. A fluid cannot mix with itself. Column and row labels use the fluid display names.  
- **Solidification** The mixing fluids are consumed and deposited as a new, solid terrain layer onto the heightmap and splatmap. 
- **Particle Emission** The system can emit visual particles (e.g., steam) upon mixing, with customizable settings for `Emission Rate`, color, and lifetime.   

 `Setup Note:` While this component must be attached to a GameObject, it also requires registration in the [Extension Layers](#extension-layers) list to function correctly.

| Property | Description |
| :--- | :--- |
| Fluid Mixing | Toggles the interaction logic between overlapping fluid types.<br/><br/>When enabled, if two distinct fluids (e.g., Water and Lava) occupy the same grid cell, they will trigger a mixing event. <br/>In standard configurations, this results in the fluid volume being consumed and converted into solid terrain geometry. |
| Mix Pairs | A lower triangle of every distinct fluid pair.<br/>Tick Mix to consume overlapping volume. Rate, Scale, Deposit, Layers, and Splat apply to that pair.<br/>A fluid cannot mix with itself. Pair Fluid 1 × Fluid 2 is on by default.<br/>In C# use GetMixPair with 0-based fluid indices. |
| Mix | When enabled, these two fluids consume overlapping volume and deposit terrain. |
| Rate | Controls the speed of the reaction between this pair of fluids.<br/><br/>Higher values cause these fluids to consume each other and generate terrain more rapidly. |
| Scale | The volumetric conversion ratio between consumed fluid and generated terrain for this pair.<br/><br/>This value determines how much solid ground is created for every unit of fluid lost during mixing.<br/>- **1.0** <br/> One unit of fluid volume converts exactly to one unit of terrain volume.<br/> <br/>- **Greater than 1.0** <br/> The reaction expands, creating more terrain than the fluid consumed.<br/> <br/>- **Less than 1.0** <br/> The reaction contracts, creating less terrain than the fluid consumed. |
| Deposit | The rate at which the newly solidified material is integrated into the terrain's heightmap.<br/><br/>While Rate controls the fluid consumption, this controls the visual rise of the ground. |
| Layers | Which vertical terrain layer receives the newly generated geometry. |
| Splat | Which splat channel is applied to the newly generated terrain. |
| [Fluid Particles](#fluid-particle-system) | Configuration for the particle system emitted during fluid mixing events.<br/><br/>This is commonly used to create steam or smoke effects when hot fluids interact with cool fluids (e.g., Lava meeting Water). |
| Emission Rate | The time interval, in seconds, between consecutive particle spawn events at a mixing location.<br/><br/>A lower value results in a higher frequency of particle emission (more particles), while a higher value results in sparse emission. |

<a name="fluid-contact-reaction"></a>
#### Fluid Contact Reaction

Defines the changes that occur when a specific terrain layer comes into contact with fluid.

This class acts as a "recipe" for interactions, such as Lava turning Grass into Rock (scorching) or Water turning Soil into Mud.

| Property | Description |
| :--- | :--- |
| Enabled | Toggles this specific contact reaction. |
| Conversion Rate | The global speed multiplier for this reaction.<br/><br/>Defines how fast the transition happens in units per second. Higher values result in near-instant transformations. |
| Terrain Dissolve Amount | The amount of solid terrain removed per second while in contact with the fluid.<br/><br/>Use this to simulate the terrain being "eaten away" or dissolved by the fluid. |
| Fluid Consumption Amount | The amount of fluid volume consumed per second during the reaction.<br/><br/>Use this to simulate fluid evaporating (e.g., lava cooling on rock) or soaking into the ground. |
| Convert To Terrain Layer | The target terrain layer that the original terrain will transform into.<br/><br/>For example, if Water touches a "Dirt" layer, you might set this to a "Mud" layer. |
| Convert To Splat Channel | The visual texture (splat channel) applied to the transformed terrain.<br/><br/>This updates the terrain's appearance to match its new physical properties (e.g., turning green grass texture into grey rock). |
| Terrain Volume | The volumetric conversion ratio for generating new terrain.<br/><br/>Determines how much new solid ground is created relative to the amount consumed.<br/>- **1.0** <br/> One unit of consumed terrain becomes exactly one unit of new terrain.<br/> <br/>- **Greater than 1.0** <br/> The reaction expands, creating more terrain volume than was consumed. |
| Convert To Fluid Layer | The target fluid layer to generate when the terrain dissolves.<br/><br/>Use this for reactions where solid ground turns into liquid, such as Lava melting Ice into Water. |
| Fluid Volume | The volumetric conversion ratio for generating new fluid.<br/><br/>Determines how much liquid is produced relative to the amount of terrain dissolved.<br/>- **1.0** <br/> One unit of terrain height becomes one unit of fluid depth.<br/> <br/>- **Greater than 1.0** <br/> The reaction expands, creating more fluid volume than the terrain that was dissolved. |

<a name="terraform-settings"></a>
#### Terraform Settings

An extended configuration profile for the [Terraform Layer](#terraform-layer), including standard erosion settings and advanced contact interactions.

| Property | Description |
| :--- | :--- |
| Liquify | Toggles the automatic "liquefaction" of this terrain layer over time, independent of fluid contact.<br/><br/>Useful for simulating unstable materials like melting snow or ice that naturally turns into fluid. |
| Target Fluid Layer | The target fluid layer that this terrain layer dissolves into when `Liquify` is enabled. |
| Liquify Rate | The speed at which the terrain naturally dissolves into fluid, in units of height per second. Higher values mean faster melting or dissolving. |
| Terrain to Fluid Ratio | The volumetric conversion ratio of terrain height to fluid depth during liquefaction.<br/><br/>- **1.0** <br/> 1 unit of terrain height becomes 1 unit of fluid depth.<br/> <br/>- **2.0** <br/> 1 unit of terrain produces 2 units of fluid. |
| Fluid Contact | Settings to control how this terrain layer reacts to contact with a fluid.<br/><br/>Each live fluid has its own contact block. The header uses the fluid display name. See [Fluid Contact Reaction](#fluid-contact-reaction). |

Terraform mixing needs **Layer Count** 2 or more on the simulation settings. Tick mix pairs for the fluids that should consume each other. Liquify and contact reactions apply to every live fluid.

<a name="terrain-modifier"></a>
### Terrain Modifier
[Terrain Modifier](#terrain-modifier) is a component used to interactively modify the underlying terrain heightfield within the [Fluid Simulation](#fluid-simulation).

This component acts as a "brush" for precise terrain editing, allowing you to raise, lower, or set the height of the solid ground layer. It is ideal for dynamic world sculpting or in-game level editing.  

 **Note:** This component requires and works in conjunction with a specialized terrain system on the [Fluid Simulation](#fluid-simulation), such as the `TerraformLayer` or `ErosionLayer` and the `Simple/TerraformTerrain` types, to enable terrain height modifications.  

 The modification effect is defined by the [Terrain Modifier Settings](#terrain-modifier-settings) and applied within a localized area determined by the selected [Terrain Input Mode](#terrain-input-mode) and [Size](#size).

![alt text](../../assets/images/terrainmodifier.png)

<a name="terrain-modifier-settings"></a>
#### Terrain Modifier Settings

| Property | Description |
| :--- | :--- |
| Mode | Defines the shape or source of the modification brush.<br/><br/>Input modes include:<br/>- **`Circle`** <br/> The brush applies the modification within a circular area.<br/> <br/>- **`Box`** <br/> The brush applies the modification within a rectangular area.<br/> <br/>- **`Texture`** <br/> The brush uses a source texture to define the shape and intensity. |
| Blend Mode | Defines the mathematical operation used to apply the modification to the terrain.<br/><br/>This determines how the modification is applied to the terrain. Options include:<br/>- **`Additive`** <br/> Raising or lowering the height over time.<br/> <br/>- **`Set`** <br/> Setting the height to a specific value.<br/> <br/>- **`Minimum`/`Maximum`** <br/> Clamping the height to the target value. |
| Space | Specifies the coordinate space used for height modifications.<br/><br/>- **[Fluid Simulation](#fluid-simulation)** <br/> The height is interpreted as a specific world Y-coordinate.<br/> <br/>- **[Fluid Simulation](#fluid-simulation)** <br/> The height is interpreted relative to the base terrain height. |
| Strength | Controls the magnitude or intensity of the terrain deformation.<br/><br/>- For Additive blending, this is the amount of height to add/subtract *per second*.<br/><br/>- For Set, Minimum, or Maximum blending, this value contributes to the target height. |
| Remap | Adjust the range used to remap the normalized input value (e.g., from a texture) to the final output strength.<br/><br/>A normalized input of 0 is mapped to `remap.x`, and an input of 1 is mapped to `remap.y`. |
| Falloff | Adjust the softness of the brush edge (falloff) for the Circle and Box input modes.<br/><br/>Higher values create a wider and softer transition at the modification boundary. |
| Size | Adjust the size (width and height) of the modification area in world units. |
| Layer | Specifies the target terrain layer (heightmap channel) to modify.<br/><br/>Layers 1–4 are the primary heightmap (RGBA). Layers 5–8 write the second heightmap when eight-layer terrain is enabled. |
| Splat Channel | Specifies the target splatmap channel to use when the blend mode involves a terrain splatmap.<br/><br/>Used to select a specific texture layer for blending (e.g., channel 0 for Red, 1 for Green, etc.). |
| Texture | The source texture used to define the modification shape and intensity when `Mode` is set to `Texture`. |

<a name="sediment-modifier"></a>
### Sediment Modifier

[Sediment Modifier](#sediment-modifier) paints **carried sediment** on the simulation sediment maps for an [Erosion Layer](#erosion-layer). It does not change ground height until erosion deposits that sediment.

Requires [Simple Terrain](../terrain#simple-terrain) or [Terraform Terrain](../terrain#terraform-terrain) with an `ErosionLayer` on the overlapping [Fluid Simulation](#fluid-simulation).

Create from **GameObject > Fluid Frenzy > Modifiers > Sediment Modifier** or the Fluid Frenzy toolbar.

Persistent brushes register on the erosion layer each simulation step, the same as [Terrain Modifier](#terrain-modifier). There is no script API on [Fluid Simulation](#fluid-simulation) for sediment. Use `SedimentModifier.Create`.

<a name="sediment-modifier-settings"></a>
#### Sediment Modifier Settings

| Property | Description |
| :--- | :--- |
| Mode | Circle or box brush shape. |
| Blend Mode | How the brush writes sediment in the selected layer channel.<br/><br/>Additive deposits per second. Set, Minimum, and Maximum write a target sediment amount. |
| Strength | Additive rate per second, or target sediment amount for set, min, and max. |
| Falloff | Edge softness for circle and box brushes. |
| Size | Brush size in world units on X and Z. |
| Layer | Terrain layer channel that receives carried sediment.<br/><br/>Layers 5–8 use the hi sediment map when eight-layer terrain is enabled. |

<a name="terraform-modifier"></a>
### Terraform Modifier

[Terraform Modifier](#terraform-modifier) is a component used to interactively modify both the terrain and fluid layers within the [Fluid Simulation](#fluid-simulation).

![Terraform Modifier](../../assets/images/terraform_modifier.png)

This component acts as a "brush" to simulate the transformation of material layers between solid ground and liquid fluid. It enables real-time interactive effects, such as melting snow/ice (`liquify`) into water or the water into snow (`solidify`), making it ideal for "God games" or complex world interaction scenarios.

**Note:** This component requires and works in conjunction with the `TerraformLayer` (or a similar erosion/terrain modification system) on the [Fluid Simulation](#fluid-simulation) to enable the material transformation process.

The modification effect is defined by the [Terraform Modifier Settings](#terraform-modifier-settings) and applied within a localized area determined by the selected **Terraform Input Mode** and size.

<a name="terraform-modifier-settings"></a>
##### Terraform Modifier Settings

| Property | Description |
| :--- | :--- |
| Mode | Set the shape of the modification brush (Circle, Box, Sphere, Cube, Cylinder, Capsule). |
| Size | Adjust the dimensions of the modification area in world units. Interpretation varies by mode (e.g., Circle uses X for radius, Box uses X/Z for width/depth). |
| Falloff | Adjust the sharpness of the brush edge. Higher values create a softer edge. |
| Liquify | If enabled, the modifier will attempt to dissolve terrain into fluid (liquify). |
| Source Terrain Layer | Set the terrain layer (e.g. Layer 1, Layer 2) that will be dissolved. |
| Target Fluid Layer | Set the fluid layer (e.g., Layer 1, Layer 2) that this terrain will dissolve into. |
| Liquify Rate | Set the speed at which the terrain dissolves into fluid, in units of height per second. Higher values mean faster melting or dissolving.. |
| Liquify Amount | Set the conversion ratio of terrain height to fluid depth. A value of 1 means 1 unit of terrain<br/>height becomes 1 unit of fluid depth. A value of 2 means 1 unit of terrain becomes 2 units of fluid. |
| Solidify | If enabled, the modifier will attempt to solidify fluid into terrain. |
| Target Terrain Layer | Set the terrain layer (e.g. Layer 1, Layer 2) that will be built up. |
| Target Splat Channel | Set the splat channel (e.g., R, G, B, A) that will be used to paint the built-up terrain. |
| Source Fluid Layer | Set the fluid layer (e.g., Layer 1, Layer 2) that will be consumed to create terrain. |
| Solidify Rate | Set the speed at which the fluid solidifies into terrain, in units of height per second. Higher values mean faster build-up of terrain. |
| Fluid to Terrain Ratio | Set the conversion ratio of fluid depth to terrain height. A value of 1 means 1 unit of fluid<br/>depth becomes 1 unit of terrain height. A value of 2 means 2 units of fluid become 1 unit of terrain. |


<a name="particle-generator"></a>
### Fluid Particle Generator
<sub>**This functionality is subject to future changes.**</sub>

[Fluid Particle Generator](#fluid-particle-generator) is an [Fluid Layer](#fluid-layer) extension that analyzes the fluid simulation's dynamics to spawn and manage visual particle effects for foam and spray.

This component generates two distinct types of particles by detecting areas of high turbulence and breaking waves within the fluid simulation:   
-  **Splash Particles (Spray/Droplets)**  Ballistic particles spawned at high-energy events (e.g., breaking waves, collisions). These particles inherit the fluid's velocity at the moment of spawn and follow a physical trajectory (like spray or droplets) until their lifetime expires.  
-  **Surface Particles (Foam/Bubbles)**  Particles spawned on top of the fluid surface, primarily in areas of high turbulence. They are continuously advected (moved) by the simulation's velocity field, acting as a visual representation of sea foam or churn. These particles can often be rendered to an off-screen buffer for use as a `foam mask` in the water shader.

#### Splash Particles

![Splash Particles](../../assets/images/fluidparticlegenerator_splash.png)

| Property | Description |
| :--- | :--- |
| Breaking Wave Splashes | Toggles the emission of splash particles from cresting or breaking waves. |
| Steepness Threshold | The minimum surface angle (steepness) required to trigger a splash.<br/><br/>Higher values restrict splashes to only the sharpest peaks of the waves. |
| Rise Rate Threshold | The minimum vertical (upward) velocity required to trigger a splash.<br/><br/>Used to identify waves that are rising rapidly before they break. |
| Wave Length Threshold | The minimum physical length a wave must have to emit particles.<br/><br/>Helps prevent small, high-frequency noise from generating excessive spray. |
| [Breaking Wave Cascades](#cascade-definition) | Configures distance-based optimization levels (Cascades) for breaking wave sampling.<br/><br/>This system divides the view frustum into distance slices. Closer slices can differ in sampling frequency compared to distant slices.<br/><br/>By increasing the [Cascade Definition](#cascade-definition) value at greater distances, the simulation drastically reduces the number of grid cells checked per frame, saving GPU performance without noticeable visual degradation in the distance. |


##### Particle System
| Property | Description |
| :--- | :--- |
| Update Mode | Defines the execution strategy for the particle update loop. |
| Max Particles | The maximum number of particles that can be active simultaneously in the simulation buffer.<br/><br/>This value determines the size of the GPU [Graphics Buffer](#graphics-buffer) allocated for the system. Increasing this allows for denser effects but increases VRAM usage and GPU processing cost. |
| Material | The material used to render the particle geometry.<br/><br/>Requirement: The assigned material must use a shader capable of procedural instantiation, such as the included `ProceduralParticle` or `ProceduralParticleUnlit` shaders. |
| Layer | The Unity Layer index assigned to the rendered particles.<br/><br/>This is used to control visibility via Camera Culling Masks, allowing specific cameras (e.g., UI or reflection probes) to ignore these particles. |
| Cull Submerged | If enabled, particles that fall below the fluid surface are automatically culled.<br/><br/>When active, this prevents particles from being rendered while submerged, <br/>improving performance by terminating the lifetime of underwater particles. |

#### Surface Particles

![Surface Particles](../../assets/images/fluidparticlegenerator_surface.png)

| Property | Description |
| :--- | :--- |
| Turbulence Splashes | Toggles the emission of spray particles from areas of high turbulence (diverging velocities). |
| Spray Turbelence Threshold | The minimum turbulence value required to trigger a splash particle. |
| [Turbulence Splash Cascades](#cascade-definition) | Configures distance-based optimization levels (Cascades) for turbulence spray sampling.<br/><br/>Similar to shadow cascades, this allows high-frequency sampling (stagger 1 or 2) near the camera for detailed spray, <br/>while falling back to low-frequency sampling (stagger 8 or 16) for distant turbulent areas. |
| [Splash Particle System](#fluid-particle-system) | Configuration settings for the ballistic splash particles (movement, rendering, and limits). |
| Turbulence Surface | Toggles the emission of surface particles (foam) in turbulent areas.<br/><br/>Unlike splashes, these particles stick to the fluid surface and move with the flow. |
| Surface Turblence Threshold | The minimum turbulence value required to trigger a surface particle. |
| [Surface Cascades](#cascade-definition) | Configures distance-based optimization levels (Cascades) for surface foam sampling.<br/><br/>Foam generation often requires checking many grid cells. Using cascades ensures that distant foam, which is often less visible, consumes significantly less processing time. |
| [Surface Particles System](#fluid-particle-system) | Configuration settings for the advected surface particles (movement, rendering, and limits). |
| Render Offscreen | If enabled, surface particles are rendered to a dedicated offscreen texture buffer instead of the main camera.<br/><br/>This generated texture is globally available to shaders (e.g., as a foam mask) to create effects like white water trails without drawing individual particle geometry to the screen. |
| Frustum Culling | When enabled, skips particle spawn work for grid cells outside the (expanded) camera frustum past a short distance. |
| Distance Reference | World-space origin used for cascade LOD distance calculations.<br/><br/>When assigned, particle emission cascades measure distance from this transform instead of the main camera.<br/>Frustum culling still uses the main camera. When unset, the main camera position is used for distance. |

<a name="fluid-particle-system"></a>
#### Fluid Particle System

A GPU-accelerated particle system designed to spawn, simulate, and render large quantities of particles from compute or fragment shaders. Unlike standard Unity particle systems, it is optimized for high-density interaction with the fluid simulation.

It is used for steam when fluids mix ([Terraform Layer](#terraform-layer)), ballistic splash and spray from [Fluid Particle Generator](#fluid-particle-generator), and impact splashes from [Fluid RigidBody Lite](#fluid-rigid-body-lite).

| Property | Description |
| :--- | :--- |
| Update Mode | Defines the execution strategy for the particle update loop. |
| [Emitter Desc](#particle-emitter-desc) | Configuration settings defining the physical behavior and visual appearance of emitted particles.<br/><br/>This structure controls parameters such as initial velocity, acceleration, color gradients, and lifetime randomization. |
| Max Particles | The maximum number of particles that can be active simultaneously in the simulation buffer.<br/><br/>This value determines the size of the GPU `Graphics Buffer` allocated for the system. <br/>Increasing this allows for denser effects but increases VRAM usage and GPU processing cost. |
| Material | The material used to render the particle geometry.<br/><br/>Requirement: The assigned material must use a shader capable of procedural instantiation, such as the included `ProceduralParticle` or `ProceduralParticleUnlit` shaders. |
| Cull Submerged | If enabled, particles that fall below the fluid surface are automatically culled.<br/><br/>When active, this prevents particles from being rendered while submerged, <br/>improving performance by terminating the lifetime of underwater particles. |
| Layer | The Unity Layer index assigned to the rendered particles.<br/><br/>This is used to control visibility via Camera Culling Masks, allowing specific cameras (e.g., UI or reflection probes) to ignore these particles. |

<a name="particle-emitter-desc"></a>
##### Particle Emitter Desc

Describes the configuration parameters for a particle emitter, defining the minimum and maximum bounds used to randomize particle initialization.

| Property | Description |
| :--- | :--- |
| Min Color | The minimum color bound for the particle's random selection. |
| Max Color | The maximum color bound for the particle's random selection. |
| Min Velocity | The minimum velocity bound for the particle's random selection. |
| Max Velocity | The maximum velocity bound for the particle's random selection. |
| Min Acceleration | The minimum acceleration bound for the particle's random selection. |
| Max Acceleration | The maximum acceleration bound for the particle's random selection. |
| Min Offset | The minimum position offset bound for the particle's random selection. |
| Max Offset | The maximum position offset bound for the particle's random selection. |
| Min Angular Velocity | The minimum angular velocity of the particles. |
| Max Angular Velocity | The maximum angular velocity of the particles. |
| Min Size | The minimum size (scale) bound for the particle's random selection. |
| Max Size | The maximum size (scale) bound for the particle's random selection. |
| Min End Size | The minimum size (scale) at end of life. Interpolates from spawn size over the particle lifetime. |
| Max End Size | The maximum size (scale) at end of life. Interpolates from spawn size over the particle lifetime. |
| Min Life | The minimum lifetime bound for the particle's random selection. |
| Max Life | The maximum lifetime bound for the particle's random selection. |

<a name="cascade-definition"></a>
##### Cascade Definition

Defines a specific Level of Detail (LOD) zone for particle generation based on camera distance. [Fluid Particle Generator](#fluid-particle-generator) uses cascades for breaking-wave splashes, turbulence spray, and surface foam so distant areas are sampled less often.

| Property | Description |
| :--- | :--- |
| Distance | The distance from the camera in meters where this cascade level ends.<br/><br/>Particles generated within this distance (but further than the previous cascade) will use the settings defined in this struct. |
| Stagger | The grid sampling interval for this cascade zone.<br/><br/>Controls how often a specific grid cell is sampled for particle emission.<br/>- **1** <br/> Sample every frame (High Quality, High Cost). Use this for close-up views.<br/> <br/>- **2** <br/> Sample every 2nd frame.<br/> <br/>- **8** <br/> Sample every 8th frame (Low Quality, Low Cost). Use this for distant waves. |

<a name="fluid-rigidbody"></a><a name="fluid-density"></a>
### Fluid RigidBody

Enables high-fidelity, two-way physics coupling between a [Rigidbody](#rigidbody) and a [Fluid Simulation](#fluid-simulation)'s heightfield grid, allowing the body to be affected by the fluid and to generate displacement, wakes, and splashes.

The component performs geometry-to-fluid interaction using an optimized system that leverages **Unity Jobs** for multithreaded performance.  

![Fluid Rigid Body](../../assets/images/fluidrigidbody.png)

#### Prerequisite

For buoyancy on [Fluid RigidBody](#fluid-rigidbody), use a [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) in multi-tile setups, enable [Read Back Height](#read-back-height) (`CPU Height Read`) on each [Fluid Simulation](#fluid-simulation) the body should interact with, or overlap a [Fluid Simulation Static](#fluid-simulation-static). A static sim copies height once. The body can sit and drift on the frozen field. It cannot stamp the bake.

#### Fluid Density Calibration

To ensure objects float correctly, calibrate [Fluid Density](#fluid-density) (`FluidRigidBody.FluidDensity`, default `1000`) from script. There is no Inspector control; the value is global and applies to every [Fluid RigidBody](#fluid-rigidbody). It must match your project's physics scale (where mass and size often do not follow real-world proportions).

If Rigidbodies (e.g., a vehicle with a mass of 1500) sink when they should float, the fluid density is likely too low for that mass magnitude. A good starting point is to set `FluidRigidBody.FluidDensity` to a value similar to the mass of an average-sized object you expect to float.

#### Interaction Calculation
  
-  **Fluid to Solids Coupling (Forces)**   The component calculates and applies realistic forces to the object's [Rigidbody](#rigidbody). Forces are determined by analyzing the volume and state of the body's submerged **sub-triangulated geometry** against the fluid's state. These include:  `Buoyancy`: Calculated from the weight of the displaced fluid, based on the submerged volume. `Drag and Lift`: Applied based on the relative velocity of the body to the fluid.    
-  **Solids to Fluid Coupling (Displacement)**   The object's movement displaces the fluid, generating wakes and splashes. This is calculated by applying the volume and velocity changes of the submerged sub-triangles to the fluid's closest `height field` and `velocity grid cells`. The effect is decayed exponentially with increasing distance from the surface.   
-  **Requirements and Limitations**   The component requires a [Rigidbody](#rigidbody) and a supported [Collider](#collider), such as [Mesh Collider](#mesh-collider), [Sphere Collider](#sphere-collider), [Box Collider](#box-collider), or [Capsule Collider](#capsule-collider), on the same GameObject. This Collider is for Unity physics and buoyancy sampling. It does not make fluid flow around the object. Use a [Fluid Simulation Obstacle](#fluid-simulation-obstacle) for that. See [Physics Colliders](../tiled_simulations#physics-colliders). This component is `not compatible with WebGL` due to its reliance on compute shaders.

| Property | Description |
| :--- | :--- |
| [Fluid Density](#fluid-density) | Global static (`FluidRigidBody.FluidDensity`, default `1000`). Scales buoyancy and drag for all rigid bodies. Set from script; not shown in the Inspector. |
| Enable Fluid Displacement | A toggle for the solid-to-fluid interaction. If true, this object will<br/>displace the fluid, creating splashes and wakes. |
| [Displacement Profile](#fluid-displacement-profile) | A profile containing the detailed physics parameters that control how this object<br/>displaces the fluid (e.g., wave height, current strength). |
| Subdivision Area Threshold | The area threshold used to recursively subdivide a MeshCollider's triangles for the solid-to-fluid displacement pass.<br/><br/>Each triangle of the source mesh is checked against this value. If its area is larger, it is recursively split<br/>into four smaller sub-triangles until all resulting triangles are below this area. This creates a higher-density<br/>representation of the mesh, leading to more accurate and detailed fluid displacement (splashes and wakes).<br/>Lowering this value increases visual quality at the cost of higher memory usage (for the GraphicsBuffer) and<br/>GPU processing time. |
| Enable Buoyancy & Forces | A toggle for the fluid-to-solid interaction. If true, the fluid will apply forces like buoyancy, drag, and lift to this object's Rigidbody. |
| Center Of Mass Offset | The custom center of mass for the Rigidbody ofset, calculated in local space.<br/><br/>By default, a Rigidbody's center of mass is at its geometric center, which is often too high for a boat,<br/>making it "top-heavy" and prone to capsizing in turns or rough water.<br/><br/>By setting a negative Y value, you can artificially lower the center of mass, making the object "bottom-heavy."<br/>This creates a strong restoring torque that resists rolling and keeps the object upright, similar to the keel on a real boat. |
| [Interaction Profile](#fluid-interaction-profile) | A profile containing the detailed physics parameters that control how the fluid affects this object (e.g., drag and lift coefficients). |
| Sampling Group Size | The size of the grid cells used to group the object's surface points for optimization.<br/><br/>A performance tuning parameter that groups the object's surface points into a grid for optimized fluid sampling.<br/>Smaller values increase accuracy at a potential performance cost. A good starting value<br/>roughly matches the cell size of the fluid simulation. |
| Sphere Sample Count | The total number of sample points to generate on the surface of a SphereCollider for the fluid-to-solid (buoyancy) calculations. |
| Box Face Sample Count | The number of sample points to generate along each axis of a BoxCollider's face.<br/>For example, a value of 8 will create an 8x8 grid of points on each of the 6 faces. |
| Capsule Sample Count | The total number of sample points to generate on the surface of a CapsuleCollider,<br/>distributed proportionally across its cylindrical body and hemispherical caps. |

<a name="fluid-displacement-profile"></a>
#### Fluid Displacement Profile

A container for the physics coefficients that define how a solid object displaces and applies forces TO the fluid simulation. This controls the "splash" and "wake" created by the object.

| Property | Description |
| :--- | :--- |
| Height Influence | Controls how strongly the object's volume displaces the water's height.<br/>This is the primary factor in determining the size of waves generated by the object.<br/><br/>A higher value will cause the object to create larger waves and splashes upon impact,<br/>making it feel like it's displacing more water. A value of 0 would mean the<br/>object slices through the water without changing its height at all. |
| Velocity Influence | Controls how much of the object's velocity is transferred to the water,<br/>creating currents and wakes.<br/><br/>A higher value will cause the object to "drag" the water along with it more effectively, creating stronger<br/>currents in its wake. A value of 0 would mean the object moves through the water without affecting its velocity.<br/>This is applied as a direct gain on the velocity coupling output (the paper's C_adapt default of 0.2 corresponds<br/>to an influence of 0.2 with the current formulation). |
| Velocity Scale | Scales the rigid body's effective velocity when coupling to the fluid.<br/>This acts as a global artistic control for the object's overall displacement.<br/><br/>This is a non-physical parameter useful for tuning the visual impact. It scales the<br/>sampled rigid-body velocity before height and velocity coupling, so both splashes and<br/>wakes respond together. Use `Height Influence` and `Velocity Influence`<br/>to balance height versus wake strength independently. |

<a name="fluid-interaction-profile"></a>
#### Fluid Interaction Profile

A container for the physics coefficients that define how a Rigidbody is affected by fluid forces (drag, lift).

| Property | Description |
| :--- | :--- |
| Drag Coefficient | The drag coefficient (CD), representing how much the fluid resists the object's motion through it.<br/>This is a dimensionless number that models the "thickness" or resistance of the fluid.<br/><br/>A higher value increases resistance, making the object feel like it's moving through a thicker substance (e.g., mud or honey).<br/>A lower value reduces resistance, making the object feel lighter and more slippery. |
| Lift Coefficient | The lift coefficient (CL), representing the force generated perpendicular to the direction of fluid flow.<br/>This models how a surface's shape can act like a wing or a spoiler in the water.<br/><br/>This can create an upward force (like on a hydrofoil) or a downward force (like a spoiler on a race car)<br/>depending on the surface's angle relative to the flow. It's crucial for simulating dynamic, unstable behavior. |
| Effective Area Weight | The weighting factor that blends between using the full surface area and the<br/>projected area that directly faces the fluid flow.<br/><br/>A value of 0 means the object's orientation to the flow doesn't matter; it experiences the same drag from all sides.<br/>A value of 1 means only the surface area directly facing the flow contributes, making the object highly sensitive to its angle.<br/>A value of 0.5 provides a balanced mix. |
| Fluid Velocity Influence | Scales how much sampled fluid velocity contributes to drag and lift.<br/>Does not affect buoyancy or slam resistance.<br/><br/>At 1, the body feels the full simulated currents. At 0, drag and lift use only the body's motion<br/>relative to still water (currents are ignored). Drag and lift coefficients are unchanged. |
| Slam Resistance | Anti-slam strength. Controls how strongly the hull resists punching through waves.<br/>At zero: pure buoyancy and drag only.<br/>Above zero: adds per-triangle impact resistance on hull entry, a soft center-of-mass<br/>surface follow that activates just before the hull hits a wave, and light planing lift at speed. |

<a name="fluid-rigidbody-lite"></a>
### Fluid RigidBody Lite

[Fluid Rigid Body Lite](#fluid-rigid-body-lite) is a lightweight component for simplified interaction between a [Rigidbody](#rigidbody) and the [Fluid Simulation](#fluid-simulation).

This component applies physics effects such as buoyancy, drag, and advection (movement by the current), and allows the object to generate visual wave and splash effects on the fluid surface. It is designed for performance with minimal setup.  

 **Requirement:** This component requires both a [Rigidbody](#rigidbody) and a [Collider](#collider) to be attached to the [Game Object](#game-object). See [Physics Colliders](../tiled_simulations#physics-colliders) if you need the water to flow around the object, or to walk on the surface.  

 **Prerequisite:** To allow the CPU to access the fluid height for buoyancy calculations, enable [Read Back Height](#read-back-height) (`CPU Height Read`) on the [Fluid Simulation](#fluid-simulation), or overlap a [Fluid Simulation Static](#fluid-simulation-static).

![Fluid Rigidbody Lite](../../assets/images/fluidrigidbody_lite.png)

##### Waves

| Property | Description |
| :--- | :--- |
| Create Waves | If enabled, the object will interact with the fluid simulation by creating waves in its direction of movement (e.g., wakes). |
| Wave Radius | Adjusts the radius (size) of the generated wave/wake on the fluid surface. |
| Wave Strength | Adjusts the height (amplitude) or intensity of the wave. |
| Wave Exponent | Adjusts the falloff curve of the wave's strength. Higher values mean a faster falloff, which can be used to create sharper or flatter wave/vortex shapes. |

##### Splashes

| Property | Description |
| :--- | :--- |
| Create Splashes | If enabled, the object will interact with the fluid simulation by generating splashes when falling into the fluid. |
| Splash Force | Adjusts the force applied to the fluid simulation when the object lands in the fluid. Faster falling objects create bigger splashes. |
| Splash Radius | Adjusts the size of the splash area on the fluid surface. |
| Splash Time | Adjusts the time duration over which the splash force is applied while surface contact is made. |
| [Splash Particles](#splash-particle-system) | A list of [Splash Particle System](#splash-particle-system) settings that will be spawned when the rigid body makes contact with the fluid. |

##### Physics

| Property | Description |
| :--- | :--- |
| Advection Speed | Adjusts the influence the [Fluid Simulation](#fluid-simulation) velocity field (current) has on the object. Higher values will move the object through the fluid at faster speeds. |
| Drag | Adjusts the amount of linear drag applied to the object when it is in contact with the fluid. |
| Angular Drag | Adjusts the amount of angular (rotational) drag applied to the object when it is in contact with the fluid. |
| Buoyancy | Adjusts the buoyancy of the object. Higher values increase the upward force, causing the object to float higher. Lower values make the object float lower or sink. |

<a name="splash-particle-system"></a>
##### Splash Particle System

| Property | Description |
| :--- | :--- |
| System | The `Particle System` to be emitted when the rigidbody hits the fluid. |
| Override Splash Particles | If enabled, the particle system's start velocity and emission rate will be overwritten based on the rigidbody's impact speed with the fluid. |
| Splash Emission Rate | The static or overridden number of particles to emit when the rigidbody hits the fluid. |
| Splash Particle Speed Scale | Adjusts the starting speed multiplier of the emitted particles. |


<a name="fluid-floater"></a>
### Fluid Floater

[Fluid Floater](#fluid-floater) pins a GameObject to the fluid surface. It does not simulate buoyancy or sinking.

Use this for debris, lily pads, and foliage that should sit on the water. Use [Fluid RigidBody Lite](#fluid-rigidbody-lite) when you need buoyancy, wakes, and splashes.

A configurable local XZ plane (default at the pivot) is sampled on a grid. The transform is then placed so that plane sits on the water, and can optionally tilt with the waves and drift with the current.

**Prerequisite:** With a [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) and packed world atlas, height includes ocean FFT (same GPU path as [Fluid RigidBody](#fluid-rigidbody)). Otherwise enable [Read Back Height](#read-back-height) (`CPU Height Read`) on the [Fluid Simulation](#fluid-simulation) for shallow-water sampling only, or overlap a [Fluid Simulation Static](#fluid-simulation-static).

No [Rigidbody](#rigidbody) or [Collider](#collider) is required. If a Rigidbody is present, this component drives its pose so the object cannot punch through the surface.

![Fluid Floater](../../assets/images/fluidfloater.png)

##### Sample Plane

| Property | Description |
| :--- | :--- |
| Size | Width (X) and depth (Z) of the sample plane in local space. The plane is centered on Local Offset and scaled by the transform. |
| Local Offset | Local-space center of the sample plane. Leave at zero to sit the plane on the object's pivot (typically the base). |
| Sample Resolution | Samples per axis on the plane (N×N). Higher values catch more ocean FFT chop. |

##### Follow Slope

| Property | Description |
| :--- | :--- |
| Follow Slope | If enabled, pitch and roll follow the slope of the sampled water plane. Yaw is preserved. |
| Slope Amount | How much of the sampled wave slope is applied. 1 matches the plane; lower values keep the object more level while still heaving with the waves. |

##### Follow Current

| Property | Description |
| :--- | :--- |
| Follow Current | If enabled, the object drifts with the sampled fluid velocity (current). Height follow is always applied. |
| Current Influence | Scales how strongly the current moves the object. 0 keeps it locked in XZ; 1 uses the full sampled velocity. |

##### Smoothing

| Property | Description |
| :--- | :--- |
| Position Sharpness | How quickly the object matches the water height. Higher is snappier. |
| Rotation Sharpness | How quickly pitch and roll match the water slope. Higher is snappier. |


<a name="fluid-simulation-obstacle"></a>
### Fluid Simulation Obstacle
[Fluid Simulation Obstacle](#fluid-simulation-obstacle) is a component that can be added to any object with a [Renderer](#renderer) component attached, or configured to use a procedural shape.

When this component is attached, its shape and height are `orthographically rendered` onto the fluid simulation's underlying ground heightfield. This tells the [Fluid Simulation](#fluid-simulation) where the obstacle is, allowing the fluid to correctly flow around or over it. The obstacle itself can be `moved dynamically` during runtime. A Unity Collider on the same object is not a substitute. See [Physics Colliders](../tiled_simulations#physics-colliders) if you are unsure which collider system you need.  

 `Important Note on Movement:` The simulation's heightfield model means the fluid cannot flow under the obstacle. If the obstacle moves quickly into a location where water is currently present, that water will be instantly forced on top of the obstacle. `Rapidly moving a large obstacle can cause extreme visual artifacts` (like large, unnatural splashes or wild fluid behavior) due to the sudden volume displacement. It is generally advised to use this component on objects that are mostly rounded (e.g., rocks or islands) or those that do not create highly concave shapes with the surrounding terrain.

![alt text](../../assets/images/fluidsimulationobstacle.png)

#### Settings

| Property | Description |
| :--- | :--- |
| Obstacle Mode | Defines the source used to determine the obstacle's height and shape within the fluid simulation grid. |
| Obstacle Shape | Defines the type of procedural shape to use when `Mode` is set to `Shape`. |
| Mode | The method used to define the obstacle's shape for the heightmap render. Defaults to `Renderer`. |
| Shape | The type of procedural primitive to use when `Mode` is `Shape`.<br/>- Sphere<br/>- Box<br/>- Cylinder<br/>- Capsule<br/>- Ellipsoid<br/>- CappedCone<br/>- HexPrism<br/>- Wedge |
| Center | Local offset from the Transform position. |
| Size | The XYZ dimensions for non-uniform procedural shapes.<br/>- **Box:** The full width, height, and depth.<br/>- **Ellipsoid:** The diameter of the X, Y, and Z axes.<br/>- **Wedge:** The bounding dimensions of the wedge base and height. |
| Radius | The primary radius for rounded procedural shapes.<br/>- **Sphere:** The radius of the sphere.<br/>- **Cylinder:** The radius of the base.<br/>- **HexPrism:** The radius of the base.<br/>- **Capsule:** The radius of the cylinder body and the hemispherical end-caps.<br/>- **Capped Cone:** The radius of the bottom base. |
| Secondary Radius | An secondary radius used for complex shapes.<br/>- **Capped Cone:** The radius of the top cap. |
| Height | The total length or height of the procedural shape along its alignment `Direction`. |
| Direction | The local axis that the procedural shape's height or length is aligned with.<br/>- **0:** X-Axis (Horizontal)<br/>- **1:** Y-Axis (Vertical)<br/>- **2:** Z-Axis (Forward) |
| Conservative Rasterization | Ensures that even sub-pixel geometry is captured during the heightfield bake.<br/><br/>Standard rasterization only renders a pixel if its center is covered by a triangle. <br/>Conservative Rasterization renders a pixel if any part of it is touched by a triangle.<br/><br/>Enabling this prevents thin obstacles like thin walls from being missed <br/>if they happen to fall between pixel centers, ensuring more reliable collision data.<br/>This may cause the obstacle to appear slightly larger than its actual mesh.<br/><br/>When enabled, the bake also evaluates the maximum triangle height inside each texel's<br/>world footprint (not just the pixel-center sample). That pairs with conservative coverage.<br/>A center-only sample on a partially covered texel is extrapolated past the triangle and can spike above the mesh.<br/>The bake keeps the highest point of the triangle that actually overlaps the texel.<br/><br/>Warning: This feature requires hardware-level support. It is not supported on platforms like WebGL, OpenGL ES, <br/>or older mobile devices. The system will automatically fall back to standard <br/>rasterization on unsupported hardware. |
| Smooth Rasterization | Enables multi-sampling to produce smoother edges for procedural shapes.<br/><br/>When disabled, procedural shapes are sampled at a single point per grid cell, which can result in jagged edges or<br/>stair stepping in the heightfield. When enabled, the shader performs a multi-sample average <br/>to create a soft, anti-aliased edge.<br/><br/>Warning: Because this averages height values within a local neighborhood, perfectly vertical drops <br/>(like the sides of a box) might be turned into slopes. This can lead to height leakage or cause fluid <br/>to climb the edges of an obstacle instead of colliding with a sharp wall. |

<a name="fluid-simulation-event"></a>
### Fluid Event Trigger

[Fluid Event Trigger](#fluid-simulation-event) samples the [Fluid Simulation](#fluid-simulation) at its transform. It reports whether that point is in fluid, which layer is on top, the surface height, and the fluid depth. When layers overlap, the highest layer is reported.

The [Pool](../samples#samples-pool) sample uses this. An object in that scene turns red when it enters the water.

**Prerequisite:** Enable [Read Back Height](#read-back-height) (`CPU Height Read`) on the [Fluid Simulation](#fluid-simulation), or overlap a [Fluid Simulation Static](#fluid-simulation-static). Live queries return nothing until a readback cycle has finished. A static sim copies height once.

![Fluid Event Trigger](../../assets/images/fluid_trigger_event.png)

- **onFluidEnter** - invoked when the object goes from outside fluid to submerged.
- **onFluidExit** - invoked when the object goes from submerged to outside fluid.
- **fluidLayer** - the dominant fluid layer at this position.
- **fluidHeight** - the world-space surface height at this position.
- **fluidDepth** - the fluid depth above the terrain at this position. This is the water column, not how far the object is underwater.
- **isInFluid** - true while the trigger is inside fluid.

Add these methods to a script and hook them to **On Fluid Enter** and **On Fluid Exit** as shown above.
```c#
public void OnFluidEnter(FluidFrenzy.FluidEventTrigger evt)
{
    Debug.LogFormat("{0} entered fluid layer {1}", evt.name, evt.fluidLayer);
}
public void OnFluidExit(FluidFrenzy.FluidEventTrigger evt)
{
    Debug.LogFormat("{0} left fluid layer {1}", evt.name, evt.fluidLayer);
}
```

<a name="fluid-ripple-zone"></a>
### Fluid Ripple Zone (Beta)

[Fluid Ripple Zone](#fluid-ripple-zone) is a small moving patch of extra ripple height that follows a target. It is not a [Fluid Simulation](#fluid-simulation).

[Fluid Ripple Zone](#fluid-ripple-zone) and [Fluid Ripple Impulse](#fluid-ripple-impulse) are a **beta** feature. The components, inspector, and behavior may change in future versions. If you encounter any bugs, issues, or have suggestions, please report them [here](https://github.com/FrenzyByte/fluidfrenzy/issues).

These ripples are a visual overlay on top of the water surface. They do not change the simulated water column. Buoyancy, [Fluid RigidBody](#fluid-rigidbody) physics, surface colliders, and height queries still use the [Fluid Simulation](#fluid-simulation). Use a Fluid Ripple Zone when the main simulation is too coarse for the small wakes around a player, camera, or other focus object. Large waves, current, and volume displacement still come from the simulation and from [Fluid RigidBody Lite](#fluid-rigidbody-lite).

The window follows a target in world XZ. Scale on this GameObject is ignored. Set the size with Window World Size. [Fluid Ripple Impulse](#fluid-ripple-impulse) components write a wake or splash into every enabled zone that overlaps them and shares a fluid channel. The water shader samples one active zone at a time.

| Property | Description |
| :--- | :--- |
| Fluid Channels | Bitmask of fluid channels this zone belongs to.<br/><br/>Channel bit labels are defined in [Fluid Frenzy Settings](../setup#fluid-frenzy-settings) (Edit > Project Settings > Fluid Frenzy > Channels).<br/>A [Fluid Ripple Impulse](#fluid-ripple-impulse) writes to this zone when `(impulse mask & fluidChannels) != 0`.<br/>Use `~0` to match all channels. |
| Resolution | Number of cells along one edge of the follow window.<br/><br/>Higher values add more detail. They also cost more. The window size in meters stays the same. |
| Wave Speed | How fast ripples travel across the water in meters per second. |
| Window World Size | World-space width of the square follow window. Transform scale on this GameObject is ignored. |
| Follow Target | Transform the ripple window follows in world XZ. If empty, this GameObject is used. |
| Damping Factor | How quickly ripples die out. Higher values fade faster. |
| Edge Fade | How far from the window edge ripples fade out. This is a fraction of the window size. |

<a name="fluid-ripple-impulse"></a>
### Fluid Ripple Impulse (Beta)

[Fluid Ripple Impulse](#fluid-ripple-impulse) drives every matching [Fluid Ripple Zone](#fluid-ripple-zone) from this transform. Horizontal motion leaves a trail. Crossing into the fluid downward adds a splash.

This component is part of the same **beta** overlay as [Fluid Ripple Zone](#fluid-ripple-zone). The stamp shape, inspector, and behavior may change in future versions.

Place this on a player or other moving object. The stamp is a Circle, Cube, or Capsule footprint, not a mesh. One shape is used for both the wake and the splash. This still does not write into the [Fluid Simulation](#fluid-simulation). It only stamps the local ripple overlay.

 **Prerequisite:** A [Fluid Ripple Zone](#fluid-ripple-zone) must be enabled in the scene, and [Read Back Height](#read-back-height) (`CPU Height Read`) should be enabled on the overlapping [Fluid Simulation](#fluid-simulation) so the impulse can tell when the object is in the water.

##### Stamp

| Property | Description |
| :--- | :--- |
| Shape | Footprint of this object on the water. Used for both the wake and the splash.<br/><br/>- **Circle** <br/>Round stamp. Wake uses a raised front and a lowered back.<br/><br/>- **Cube** <br/>Square or rectangular footprint. Matches a box or cube.<br/><br/>- **Capsule** <br/>Stadium footprint. Straight section with round ends. |
| Spacing | Length of the stamp along the object. For Circle this is the distance between the front and back stamps. For Cube this is the box length. For Capsule this is the straight section between the round ends. |
| Radius | Size of the stamp across the object. Radius for Circle and Capsule. Half-width for Cube. |

##### Wake

| Property | Description |
| :--- | :--- |
| Wake Offset | Local offset from this transform for the wake. Place this at the front of the object. |
| Wake Strength | Strength of the trail left along the path this frame. Grows with horizontal speed. Slow motion stays small so it does not pile under the object. |

##### Splash

| Property | Description |
| :--- | :--- |
| Splash Offset | Local offset from this transform for the splash. Leave at zero for the middle of the object. |
| Splash Enabled | Adds a splash when the object enters the water while moving downward. |
| Splash Strength | Splash strength. Scales up with downward entry speed. |

##### Contact

| Property | Description |
| :--- | :--- |
| Fluid Channels | Bitmask of fluid channels this impulse writes to.<br/><br/>Channel bit labels are defined in [Fluid Frenzy Settings](../setup#fluid-frenzy-settings) (Edit > Project Settings > Fluid Frenzy > Channels).<br/>A [Fluid Ripple Zone](#fluid-ripple-zone) receives this impulse when `(impulse mask & zone mask) != 0`.<br/>Use `~0` to match all channels. |
| Contact Y Offset | Shifts the bottom contact test. Negative moves the test downward. |

---

<div style="page-break-after: always;"></div>

<a name="fluid-rendering-components"></a>
