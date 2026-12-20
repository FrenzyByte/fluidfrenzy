---
title: Setup
permalink: /docs/setup/
---


Fluid Frenzy is easy and quick to set up ready for use with just a few clicks. To set up a scene to use Fluid Frenzy follow the steps below:
<sub>*Note that Fluid Frenzy has two Fluid Simulation methods called **Flux** and **Flow** and the is the users choice which version they wish to use.</sub>

<a name="setup-simulation-timestep"></a>
### Simulation Time Step

The fluid simulation always advances in small, fixed steps of **60 per second** (one step every `0.01667` seconds). This keeps the water stable. Your game's frame rate can be higher or lower. The simulation will skip or repeat steps as needed to stay on that 60 Hz clock.

By default, the simulation is tied to Unity's **Fixed Timestep** setting (Edit → Project Settings → Time). Unity's default is `0.02` (50 updates per second). If that value does not match the simulation's 60 Hz rate, the water can look choppy or fall behind real time.

**Recommended:** Set **Fixed Timestep** to `0.0166667` in Project Settings → Time. Use this when your whole project can run physics at 60 Hz. It is the simplest setup and keeps the simulation in sync with Unity physics.

**If you need a different Fixed Timestep** (for example `0.02` because the rest of your game already relies on it): add the scripting define symbol `FLUIDFRENZY_RUN_UPDATE`. Go to Edit → Project Settings → Player → Other Settings → Scripting Define Symbols, add `FLUIDFRENZY_RUN_UPDATE`, and apply. The fluid simulation will then update on the normal render loop instead of Fixed Update, so it keeps its own 60 Hz clock without changing your physics settings.

<a name="setup-water-simulation"></a>
### Water Simulation

These steps will describe how to set up a fluid simulation that will simulate and render water.

![Water Simulation Setup](../../assets/images/gameobject_fluidfrenzy_watersimulation.png)

1. *(Optional)* Select the Terrain you want to fluid simulation to interact with.
2. Add a [Fluid Simulation](../fluid_simulation_components#fluid-simulation) by clicking the GameObject menu and selecting *`Fluid Frenzy > Flux > Create Water Simulation`* or *`Fluid Frenzy > Flow > Create Water Simulation`*.
3. You should now have a GameObject in your Scene Hierarchy named WaterSimulation with 4 Components:
    - Fluid Simulation
    - Foam Layer
    - Fluid Flow Mapping
    - Water Surface
4. If you followed step 1 go to step 5. The Terrain and its settings have been automatically assigned to the Fluid Simulation Component. If you did not follow step 1 you will have to assign the following fields:
    - Dimension: The size of your simulation/terrain domain.
    - Terrain Type: **Unity Terrain**, **Heightmap**, **Simple Terrain** which specifies the type of terrain you wish to use.
    - Terrain/[Simple Terrain](../terrain#terrain)/Heightmap: The object you want the Fluid Simulation to interact with.
    - For indoor pools and custom mesh environments see [Layer Capture Simulation](#setup-layer-capture).
5. Fluid settings, assets, and materials are automatically created in the folder of your scene. You can tweak these values to your liking.
6. Add a [Fluid Modifier Volume](../fluid_modifiers#fluid-modifier-volume) by clicking the GameObject menu and selecting *`Fluid Frenzy > Fluid Source`*.
7. Setup the new Fluid Modifier by placing it in the desired location in the scene and setting up the settings in the Inspector

You now have a functional Fluid Simulation using Fluid Frenzy. Use [Edit Mode Preview](../simulation_debugger#edit-mode-preview) in the Scene view, or hit Play, and see your Terrain being flooded by water!

<a name="setup-terraform-simulation"></a>
### Terraform Simulation

![Terraform Simulation Setup](../../assets/images/gameobject_fluidfrenzy_terraform.png)

These steps will describe how to set up a fluid simulation that will simulate god game-like terraforming. The simulation supports water, lava, and extra fluids, with erosion and fluid mixing that can turn overlapping fluids into rock. In the current version of **Fluid Frenzy** terraforming only works the [Terraform Terrain](../terrain#terraform-terrain).
1. Add a [Terraform Terrain](../terrain#terraform-terrain) to your scene by clicking the GameObject menu and selecting *`Fluid Frenzy > Terraform Terrain`*.
2. Set up your [Terraform Terrain](../terrain#terraform-terrain) by assigning all required settings.
2. Set up the newly created [Terraform Terrain](../terrain#terraform-terrain) to your liking.
3. Select your [Terraform Terrain](../terrain#terraform-terrain) and add a Terraform Simulation by clicking *`Fluid Frenzy > Flux > Terraform Simulation`* or *`Fluid Frenzy > Flow > Terraform Simulation`*.
5. Fluid settings, assets, and materials are automatically created in the folder of your scene. You can tweak these values to your liking.
6. Add a [Fluid Modifier Volume](../fluid_modifiers#fluid-modifier-volume) by clicking the GameObject menu and selecting *`Fluid Frenzy > Fluid Source`*.
7. Set up the new Fluid Modifier by placing it in the desired location in the scene and setting up the settings in the Inspector. You can change the layer to control which fluid the modifier should add to. Layer 1 is Water. Layer 2 is Lava. Layers 3 and 4 are extra fluids when Layer Count is 3 or 4.

Optional: enable [eight-layer terrain](../terrain#eight-layer-terrain) if you need more than four stacked height layers. On the [Erosion Layer](../fluid_simulation_components#erosion-layer) or [Terraform Layer](../fluid_simulation_components#terraform-layer), enable **Tint Water** if carried sediment should stain the water. Set **Sediment Transport** to **Conservative Flux** on a Flux simulation when you want mass-conserving sediment movement on closed borders.

You now have a functional Terraform Simulation using Fluid Frenzy. Use [Edit Mode Preview](../simulation_debugger#edit-mode-preview) in the Scene view, or hit Play, and see your Terrain being filled with water and lava!

If water should sit on lava or sludge instead of mixing through it, see [Stacked Fluids](#setup-stacked-fluids).

<a name="setup-stacked-fluids"></a>
### Stacked Fluids

These steps will describe how to sit one fluid on another, for example water on lava or sludge. Fluids sit side by side on the terrain until you stack them.

1. On the simulation settings asset, set **Layer Count** under **Extra Fluid Layers** to 2 or more. Add a [Water Surface](../fluid_rendering_components#water-surface), [Lava Surface](../fluid_rendering_components#lava), or [Fluid Renderer](../fluid_rendering_components#fluid-renderer) for each fluid. Set each material **Layer** (`_Layer`) to Layer1 through Layer4.
2. Open the **Stack** board. Terrain is the bottom. The top of the stack is lighter. Drag a fluid onto another to sit on it. Drop it onto a second fluid to sit on both. Drop on the same fluid again to stop sitting on it. Drop in empty space or on terrain to unstack. Fluids that sit on the same fluid draw side by side. **Side by side** clears stacking.
3. In C# call `SetStackLayers`. Water on lava is `settings.SetStackLayers(0, FluidSurfaceLayers.Layer2)`. Water on lava and sludge is `SetStackLayers(0, FluidSurfaceLayers.Layer2 | FluidSurfaceLayers.Layer3)`. Leave `stackLayers` at None to keep fluids side by side.
4. Set **Render Queue** on each fluid material to match the stack. The lowest fluid (closest to terrain) should have the lowest queue.
   - Terrain uses 2000.
   - Lava or sludge under water: around **2400**. This still draws with opaque objects, so screenspace refraction can see it.
   - Water on top: **2510**, or a little higher than the lava or sludge.

   2000 is the terrain queue and will z-fight if used on a fluid. The [Terraform](../samples#samples-terraform) sample uses lava at 2401 and water at 2511.
5. In URP, enable Opaque Texture and Depth Texture on the pipeline asset. See [Universal Render Pipeline](#setup-urp).

If you are using a [Terraform Layer](../fluid_simulation_components#terraform-layer), mixing will still consume overlapping fluids into rock. Untick Mix for that pair if you want a lake sitting on lava.

You now have stacked fluids. Use [Edit Mode Preview](../simulation_debugger#edit-mode-preview) or hit Play to check refraction through the water.

<a name="setup-layer-capture"></a>
### Layer Capture Simulation

These steps will describe how to set up a fluid simulation that uses scene meshes as the ground instead of a Unity Terrain. This is the method used by the [Pool](../samples#samples-pool) sample. Use it for indoor pools and other environments that are built from regular GameObjects.

The simulation captures a top-down orthographic heightmap of the objects on the Unity Layers you pick. Those objects become the floor and walls the fluid sits on.

1. Put the meshes you want the fluid to sit on (pool floor, walls, rocks) on a dedicated Unity Layer. Do not put the water renderer on that same layer.
2. Add a [Fluid Simulation](../fluid_simulation_components#fluid-simulation) by clicking the GameObject menu and selecting *`Fluid Frenzy > Flux > Create Water Simulation`* or *`Fluid Frenzy > Flow > Create Water Simulation`*. Do not select a Terrain first.
3. You should now have a GameObject in your Scene Hierarchy named WaterSimulation with 4 Components:
    - Fluid Simulation
    - Foam Layer
    - Fluid Flow Mapping
    - Water Surface
4. Move the WaterSimulation to the lowest point of your pool. Set **Dimension** so the domain covers the area you want filled.
5. On the Fluid Simulation component set the following:
    - Terrain Type: **Layers**
    - Capture Layers: the Unity Layer from step 1
    - Capture Height: high enough to include the top of the walls. The capture starts at the simulation object's Y position and goes up by this amount.
6. Set every boundary side to **Closed** so the water stays in the pool instead of flowing out of the domain.
7. Set **Initial Fluid Height** to the world Y you want the water surface to start at. Geometry below that height will be submerged. You can also add a [Fluid Modifier Volume](../fluid_modifiers#fluid-modifier-volume) with *`Fluid Frenzy > Fluid Source`* if you want the pool to fill over time instead.
8. Fluid settings, assets, and materials are automatically created in the folder of your scene. You can tweak these values to your liking.

Enable **Update Ground Every Frame** only if the captured meshes move or deform during play. Leave it off for a static pool.

<sub>Note: Do not include the **Water** layer in Capture Layers. The water surface would be captured as ground.</sub>

You now have a functional Fluid Simulation using scene geometry instead of a Terrain. Use [Edit Mode Preview](../simulation_debugger#edit-mode-preview) in the Scene view, or hit Play, and see the pool fill. The [Pool](../samples#samples-pool) sample is a complete example of this setup with underwater rendering, caustics, buoyancy, and a [Fluid Event Trigger](../fluid_simulation_components#fluid-simulation-event).

If you only have a single static mesh you can set Terrain Type to **Mesh Collider** and assign that collider instead of using Layers. See [Physics Colliders](../tiled_simulations#physics-colliders) for obstacles, walking on the water, and buoyancy.

<a name="setup-baked-surface"></a>
### Baked Surface Playback

These steps will describe how to capture one settled frame of a [Fluid Simulation](../fluid_simulation_components#fluid-simulation) and play it back without a live solver. Height stays frozen. [Flow Mapping](../fluid_simulation_components#flowmapping) in **Static** or **StaticFast** still scrolls textures along the baked velocity.

Use this for low-end, VR, or any scene that wants the Fluid Frenzy look without the solver cost.

| | |
| :--- | :--- |
| **Pros** | **Cons** |
| No solver cost at runtime. | Height does not change. |
| Flow mapping still animates the surface. | No wakes, pouring, or modifiers writing into the bake. |
| Buoyancy can sit on the frozen field. | Dynamic flow mapping is not used. |
| Same water and lava shaders as a live sim. | HDRP Water Surface mode needs a live sim. |

Terrain height is required for shoreline fade. Foam is optional and only exported when a [Foam Layer](../fluid_simulation_components#foam-layer) is present. Several bakes in one [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) is not supported.

1. Set up a live [Fluid Simulation](../fluid_simulation_components#fluid-simulation) as usual. Let it settle to the look you want.
2. Start [Edit Mode Preview](../simulation_debugger#edit-mode-preview) or enter Play Mode. Export needs GPU data.
3. On the [Fluid Simulation](../fluid_simulation_components#fluid-simulation) inspector click **Export Surface Bake...**. You can also use *Window > Fluid Frenzy > Debugger* **Export Bake...**, or the component context menu **Export Surface Bake...**.
4. Choose a folder inside `Assets/`. Unity writes EXR textures and a [Fluid Surface Bake](../fluid_simulation_components#fluid-surface-bake) asset.
5. Add a GameObject with [Fluid Simulation Static](../fluid_simulation_components#fluid-simulation-static) (*Add Component > Fluid Frenzy > Fluid Simulation Static*).
6. Assign the bake on **Surface Bake**.
7. On your [Water Surface](../fluid_rendering_components#water-surface) or [Lava Surface](../fluid_rendering_components#lava) set **Mode** to **Static**. Assign the static simulation.
8. Keep a [Fluid Flow Mapping](#fluid-flow-mapping) on the renderer. Use the settings from the bake, or any Static / StaticFast settings. Do not use Dynamic.
9. You can delete or disable the original live simulation. Do not keep a disabled sim just to hold textures.

From script:

```c#
WaterSurface.Create(bake, waterMaterial, flowMapping);
```

Move the static simulation object to place the surface. Bounds follow that transform and the bake dimension.

You now have a Fluid Frenzy surface that looks alive without the solver cost. The [Fluid Simulation Static](../fluid_simulation_components#fluid-simulation-static) and [Fluid Surface Bake](../fluid_simulation_components#fluid-surface-bake) sections describe every field.

<a name="setup-simulation-regions"></a>
### Simulation Regions
As of version 1.2.1 a simulation does not need to match the exact size of the **Unity Terrain** and can be smaller to cover only a select region by setting a smaller **Dimension** and moving the simulation to the desired location.

**Auto Unity Terrain** is the other way around. One simulation can cover every Unity Terrain that overlaps it, including a 3×3. Leave the Unity Terrain field empty. Set **Dimension** to the full area and place the simulation at the center. The inspector lists the tiles it found. That list is read-only.

<sub> Note: Those tiles need the same Terrain Height and the same base height. The bottom-left tile supplies the height scale. Detail is the simulation **Number Of Cells** spread over the whole area, not each terrain heightmap. **Update Ground Every Frame** copies every overlapping tile again each frame.</sub>

The simulation can also be non-square by setting the **Number Of Cells** of the [Fluid Simulation Settings](../fluid_simulation_components#flux-fluid-simulation-settings) to a non-square size. 
It is recommended to set the **Dimension Mode** to *CellSize* and scale the **dimensions** of the fluid simulation using **World Space Cell Size** of the [Fluid Simulation](../fluid_simulation_components#fluid-simulation). This will help the simulation run at a constant speed in both directions as it will maintain the correct aspect ratio. 

<sub> Note: Mixing square and non-square dimensions and **Number Of Cells** 
is possible but not recommended as the aspect ratio correction code might not match at all configurations.</sub>

<sub> Note: Non square simulation regions are currently only officially supported on the **Unity Terrain** mode of the fluid simulation, support for other modes is not guaranteed but will be added in the future.</sub>

<a name="fluid-channels"></a>
<a name="fluid-frenzy-settings"></a>
### Fluid Channels

Fluid channels are bitmask tags, similar to Unity layers, that identify what kind of fluid a simulation represents and which [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) should include it.

Configure the display names at **Edit → Project Settings → Fluid Frenzy → Channels**. Names are stored in [Fluid Frenzy Settings](#fluid-frenzy-settings) (`Assets/FluidFrenzy/Resources/FluidFrenzySettings.asset`) so they are available at runtime and in builds.

Each [Fluid Simulation](../fluid_simulation_components#fluid-simulation) and [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) exposes a **Fluid Channels** mask. A simulation is included in the composited world surface when `(renderer mask & simulation.fluidChannels) != 0`. Use `~0` on both sides to include all channels, or assign disjoint masks so separate world renderers draw water, lava, or other fluid types independently.

New projects start with these default names for the first five bits:

| Bit | Default name |
| :--- | :--- |
| 0 | Default |
| 1 | River |
| 2 | Ocean |
| 3 | Lake |
| 4 | Lava |

Bits 5–31 default to `Channel N` until renamed. Up to 32 channels are supported.

<a name="fluid-shader-stripper-settings"></a>
### Shader Stripper

Fluid Frenzy strips unused shader variants from its water, lava, sludge, current displacement, terraform, and prepass shaders during player builds. This reduces build size and shader load time. The build callback lives in `FluidFrenzyShaderStripper`; project toggles live under **Edit → Project Settings → Fluid Frenzy → Shader Stripper** and are stored in `ProjectSettings/Packages/com.frenzybyte.fluidfrenzy/FluidShaderStripperSettings.asset`.

Only the active render pipeline subshader is kept for each FluidFrenzy shader (HDRP, URP, or Built-in, depending on project defines). Additional variants are removed automatically (for example incompatible instancing combinations, unused fog keywords, and WebGL GPULOD limits). Sludge and current displacement graphs keep Unity fog because Shader Graph Lit uses it. Lightmap variants are stripped from sludge and from the current grass and mesh graphs. Those surfaces are not lightmapped.

Use **Auto Optimize** to scan enabled build scenes and FluidFrenzy materials, then enable only the keyword combinations your project needs. Use **Enable All** to reset every toggle before testing a smaller strip profile.

#### GPULOD

| Property | Description |
| :--- | :--- |
| Fluid Frenzy Instancing | Keep GPULOD / Fluid Frenzy instancing shader variants.<br/><br/>Used by [Fluid Renderer](../fluid_rendering_components#fluid-renderer) and [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) when render mode is GPULOD. |
| World Atlas | Keep world-atlas shader variants.<br/><br/>Requires Fluid Frenzy Instancing. Used by [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer). |

#### Displacement Waves

| Property | Description |
| :--- | :--- |
| 2D Waves | Keep 2D detail-wave displacement variants.<br/><br/>Used when [Detail Wave Settings](../fluid_rendering_components#detail-wave-settings) use baked, dynamic, or non-flipbook modes. |
| Flipbook Array | Keep flipbook detail-wave displacement variants.<br/><br/>Used when [Detail Wave Settings](../fluid_rendering_components#detail-wave-settings) animation mode is Flipbook. |

#### Flow Mapping

| Property | Description |
| :--- | :--- |
| Off | Keep flow-mapping variants with flow disabled.<br/><br/>Used when [Fluid Flow Mapping](#fluid-flow-mapping) is off or missing. |
| Static Fast | Keep static-fast flow-mapping variants. |
| Static | Keep static flow-mapping variants. |
| Dynamic | Keep dynamic flow-mapping variants. |

#### Ocean FFT Cascades

| Property | Description |
| :--- | :--- |
| Off | Keep ocean FFT disabled variants.<br/><br/>Used on tile [Fluid Renderer](../fluid_rendering_components#fluid-renderer) surfaces and when [Fluid World Renderer](../fluid_rendering_components#fluid-world-renderer) has Ocean Fft Enabled off. |
| Cascade 1 | Keep ocean FFT cascade 1 variants. |
| Cascade 2 | Keep ocean FFT cascade 2 variants. |
| Cascade 3 | Keep ocean FFT cascade 3 variants. |
| Cascade 4 | Keep ocean FFT cascade 4 variants. |

#### Sampling

| Property | Description |
| :--- | :--- |
| Non-Tiled Sampling | Keep non-tiled fluid sampling variants. |
| World UV Space | Keep world UV space variants. |

#### Surface Reflections

| Property | Description |
| :--- | :--- |
| Planar Reflections | Keep planar reflection shader variants.<br/><br/>Used when [Water Surface](../fluid_rendering_components#water-surface) or [Water World Renderer](../fluid_rendering_components#water-world-renderer) has planar reflections enabled. Water Surface turns this keyword on at runtime. |
| Screen Space Reflections | Keep screen-space reflection shader variants.<br/><br/>Used when [Water Surface](../fluid_rendering_components#water-surface) or [Water World Renderer](../fluid_rendering_components#water-world-renderer) has screen-space reflections enabled. Water Surface turns this keyword on at runtime. |

#### Fluid Layers

| Property | Description |
| :--- | :--- |
| Multiple Fluids | Keep surface variants for simulations with 2 to 4 fluids. |

<a name="setup-urp"></a>
### Universal Render Pipeline

Fluid Frenzy supports seamless integrating with Unity's [Universal Render Pipeline](https://unity.com/srp/universal-render-pipeline).
Almost all simulation and rendering components are interchangeable between Built-in and URP without having to assign new shaders or materials.
The following features require configuration changes of the [Universal Render Pipeline Asset](https://docs.unity3d.com/6000.0/Documentation/Manual/urp/universalrp-asset.html).

- #### Screenspace Refraction
    When **Screenspace Refraction** is enabled on the FluidFrenzy/Water shader/material URP requires the following setting to be enabled:
    ![URP Opaque Texture](../../assets/images/urp_opaque_texture.png)

<a name="setup-hdrp"></a>
### High-Definition Render Pipeline

Fluid Frenzy support for HDRP requires different shaders on most materials. This is due to Unity recommending the use of ShaderGraph to create custom shaders for future compatibility with newer features. The one exception for this is the **FluidFrenzy/Water** shader, which is interchangeable with URP and Built-in. The table below will show which shader to use for which rendering feature.

| Feature                   | Built-in                                  | Universal Render Pipeline (URP)           | High Definition Render Pipeline (HDRP)         |
|---------------------------|-------------------------------------------|-------------------------------------------|------------------------------------------------|
| WaterSurface              | FluidFrenzy/Water                         | FluidFrenzy/Water                         | FluidFrenzy/Water                              |
| WaterSurfaceHDRP          | N/A                                       | N/A                                       | FluidFrenzy/HDRP/WaterSurfaceHDRP              |
| LavaSurface               | FluidFrenzy/Lava                          | FluidFrenzy/Lava                          | FluidFrenzy/HDRP/Lava                          |
| FluidRenderer (Sludge)    | FluidFrenzy/Sludge                        | FluidFrenzy/Sludge                        | FluidFrenzy/HDRP/Sludge                        |
| TerraformTerrain          | Fluidfrenzy/TerraformTerrain              | Fluidfrenzy/TerraformTerrain              | FluidFrenzy/HDRP/TerraformTerrain              |
| FluidParticleGenerator    | FluidFrenzy/ProceduralParticle (or Unlit) | FluidFrenzy/ProceduralParticle (or Unlit) | FluidFrenzy/HDRP/ProceduralParticle (or Unlit) |
| FluidFloaterVolume        | N/A                                       | Universal Render Pipeline/Lit             | N/A                                            |

Fluid Floater Volume is URP only. Each instance is drawn with Universal Render Pipeline/Lit, which is the shader that can take the GPU instance positions. Built-in and HDRP have no Lit shader that accepts those positions. On Unity 2022.3, a player build strips that Lit variant unless `com.unity.entities.graphics` is installed.
