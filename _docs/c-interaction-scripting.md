---
title: C# Interaction & Scripting
permalink: /docs/c_interaction_scripting/
---


Fluid Frenzy exposes a static API on `FluidFrenzy.FluidSimulationManager` for querying and modifying all registered [Fluid Simulation](../fluid_simulation_components#fluid-simulation) components in the scene. Each call iterates every active simulation and applies the operation where the world position falls inside that simulation's bounds.

The manager is driven automatically by `FluidSimulationLoop`, which hooks into Unity's player loop (FixedUpdate by default, or Update when `FLUIDFRENZY_RUN_UPDATE` is defined). Set `automaticStepping` to false and call `Tick` when a custom tick loop owns the clock. For networked sessions write `externalTime` instead of feeding Unity delta time. See [Multiplayer Support (Beta)](../third_party_support#multiplayer-support) for the full feature.

<a name="fluid-simulation-manager"></a>
### Fluid Simulation Manager

#### Simulation control

```c#
FluidSimulationManager.simulations          // List<FluidSimulation> of all registered sims
FluidSimulationManager.globalTimeScale      // float multiplier for all sim time (script-only)
FluidSimulationManager.useExternalTime      // follow externalTime instead of Unity delta time
FluidSimulationManager.externalTime         // shared session time in seconds
FluidSimulationManager.simulationStep       // 60 Hz steps applied this session
FluidSimulationManager.automaticStepping    // false to stop the player-loop driver
FluidSimulationManager.Tick(int steps)      // exact 60 Hz steps from a custom tick loop
FluidSimulationManager.Step(deltaTime, maxSteps)
FluidSimulationManager.WarmupSimulation(int simulationFrames)
FluidSimulationManager.WarmupSimulationRoutine(int simulationFrames, int framesPerBatch)
FluidSimulationManager.CreateState(onComplete, downsample, groupID)
FluidSimulationManager.LoadState(states)
FluidSimulationManager.MarkSettingsChanged(bool changed)
FluidSimulationManager.RequestObstacleUpdate(bool changed)
```

`Step` advances every registered simulation, runs solid-to-fluid coupling on [Fluid RigidBody](../fluid_simulation_components#fluid-rigidbody) instances, and updates cull/pause state from active game cameras. It only catches the clock up by at most `maxSteps` steps (default 2). A large delta does not fast-forward the water. `MarkSettingsChanged` and `RequestObstacleUpdate` broadcast to all simulations when shared settings or obstacle geometry change at runtime.

<a name="prewarm-simulation"></a>
#### Prewarming

`WarmupSimulation` runs a fixed number of 60 Hz solver steps on every initialized simulation. One second of water is 60 steps. Use it after a procedural level is generated so sources have already been flowing when gameplay starts.

`WarmupSimulation(int simulationFrames)` runs those steps on the current frame. A long warmup will hitch. `WarmupSimulationRoutine(int simulationFrames, int framesPerBatch)` yields between batches so a loading screen stays responsive. `framesPerBatch` defaults to 1.

Call warmup after the terrain, obstacles, and sources exist. `ResetSimulation` on each simulation clears the fluid, copies the current terrain, and rebakes static sources. Dynamic sources (the default) add water on every warmup step. A source with **Dynamic** turned off is baked only by `ResetSimulation`, so it has to exist before the reset. The simulation must already be initialized (`Start`, or an explicit `Init()`).

Leave `simulationTimeScale` and `globalTimeScale` at 1. Each warmup step is then 1/60 second. Turn off **Pause When Out Of View** and **Pause When Far** for the warmup, or keep a camera on the simulation bounds. Those culls skip the solver. Do not call warmup while `useExternalTime` is true.

```c#
using System.Collections;
using FluidFrenzy;
using UnityEngine;

public class FluidPrewarm : MonoBehaviour
{
    public float seconds = 5f;
    public int stepsPerFrame = 4;

    IEnumerator Start()
    {
        foreach (FluidSimulation sim in FluidSimulationManager.simulations)
        {
            if (sim != null && sim.isInitialized)
                sim.ResetSimulation();
        }

        int frames = Mathf.RoundToInt(seconds * 60f);
        yield return FluidSimulationManager.WarmupSimulationRoutine(frames, stepsPerFrame);
    }
}
```

<a name="multiplayer-hooks"></a>
#### Multiplayer hooks (Beta)

These calls keep solver state close across players. They are a **beta** API. Fluid Frenzy does not ship a netcode library. The Fluid Frenzy calls stay the same whether you test locally or send the bytes over the network. For what is possible, what is not, and how the clock and snapshot fit together, see [Multiplayer Support (Beta)](../third_party_support#multiplayer-support).

```c#
// Every peer. networkTime is your session clock, not Time.time.
FluidSimulationManager.useExternalTime = true;
FluidSimulationManager.externalTime = networkTime;

// Host, when a player joins.
source.CreateState(state =>
{
    byte[] blob = state.ToBytes();
    // send blob with your netcode
}, downsample: 1);

// Joiner, when the blob arrives.
FluidSimulationState received = FluidSimulationState.FromBytes(blob);
target.LoadState(received);
FluidSimulationManager.simulationStep = received.simulationStep;
```

Write `externalTime` from the game's network clock on every peer. `CreateState` is an async GPU readback. `ToBytes` / `FromBytes` is the RPC payload. `LoadState` resumes the joiner from that tick. Replicate `AddFluid`, modifier toggles, and rigidbody poses yourself.

You can also call `FluidSimulationManager.CreateState` / `LoadState` to capture or apply every registered simulation. Pass a `groupID` to limit the set.

The [State Sync](../samples#samples-statesync) sample does this in one process with two simulations. It is not a networked session. Do not stream the field every frame. Do not expect bit-identical water.

#### Adding fluid

```c#
AddFluid(Vector3 worldPos, Vector2 size, float amount, float falloff, int layer, float timestep)
```

Adds fluid in a circular region at the specified world position and size. `layer` selects the fluid layer index. `falloff` controls the radial gradient. `timestep` is the delta time for this application (typically `Time.deltaTime`).

#### Adding sediment

```c#
AddSediment(Vector3 worldPos, Vector2 worldSize, float rotation, float strength, float falloff, ErosionLayer.TerrainLayer layer, float timestep)
```

Adds carried sediment in a circular region. The simulation needs an [Erosion Layer](../fluid_simulation_components#erosion-layer). `layer` is the terrain sediment channel, not the fluid layer. `rotation` is the brush rotation in degrees. `timestep` is typically `Time.deltaTime`. This paints suspended sediment. It does not change ground height until erosion deposits that sediment.

<a name="add-fluid-on-click"></a>
##### Example

This script adds fluid at the mouse cursor while the left mouse button is held. Create a new C# script, paste this in, and add it to any GameObject in the scene. The objects you click need a Collider so the raycast can hit them. `layer` 0 is the first fluid layer. Use `Input.GetMouseButtonDown(0)` instead if you want a single burst per click.

```c#
using FluidFrenzy;
using UnityEngine;

public class AddFluidOnClick : MonoBehaviour
{
    public float amount = 2f;
    public float size = 2f;
    public float falloff = 1f;
    public int layer = 0;

    void Update()
    {
        if (!Input.GetMouseButton(0))
            return;

        Camera camera = Camera.main;
        if (camera == null)
            return;

        Ray ray = camera.ScreenPointToRay(Input.mousePosition);
        if (!Physics.Raycast(ray, out RaycastHit hit))
            return;

        FluidSimulationManager.AddFluid(
            hit.point,
            Vector2.one * size,
            amount,
            falloff,
            layer,
            Time.deltaTime);
    }
}
```

The camera needs the MainCamera tag. This uses the Legacy Input Manager. The samples also work with the Input System package.

#### Applying flow and forces

```c#
ApplyFlow(Vector3 worldPos, Vector2 direction, Vector2 size, float strength, float falloff, float timestep)
ApplyFlowVortex(Vector3 worldPos, Vector2 size, float innerStrength, float outerStrength, float timestep)
ApplyForce(Vector3 worldPos, Vector2 direction, Vector2 size, float strength, float falloff, float timestep, bool splash)
ApplyForceVortex(Vector3 worldPos, Vector2 size, float strength, float falloff, float timestep)
ApplyForce(Texture texture, float strength, float timestep)
```

These mirror [Fluid Modifier Volume](../fluid_modifiers#fluid-modifier-volume) behaviors programmatically. Flow methods write to the velocity field; force methods displace the height field. Set `splash` to true on `ApplyForce` for an outward radial impulse instead of a directional push. The texture overload applies a red-channel height/force mask in simulation UV space.

#### Sampling the simulation

Height, velocity, and normal queries need **Readback Height & Velocity** (`readBackHeight`) enabled on the [Fluid Simulation](../fluid_simulation_components#fluid-simulation) settings. That option is on by default. Nearest-fluid queries need **Readback Distance Field** (`distanceFieldReadback`). That option is off by default. Queries return `false` until at least one readback cycle has finished. CPU data lags the GPU by a few frames.

##### Height & velocity

```c#
bool GetHeight(Vector3 worldPos, out Vector2 heightData)
bool GetHeightBilinear(Vector3 worldPos, out Vector2 heightData)
bool GetHeightLayer(Vector3 worldPos, out Vector2 heightData, out int layer)
bool GetHeightVelocity(Vector3 worldPos, out Vector2 heightData, out Vector3 velocity)
```

Samples height and/or velocity at the specified world space position when inside a simulation's bounds.

- `heightData.x` contains the total height in world space, including the height of the underlying terrain.
- `heightData.y` contains depth of the fluid in relation to the underlying terrain.
- `velocity` contains the fluid velocity in world space.
- `GetHeightLayer` also returns the dominant (highest) fluid layer index at that point, from 1 to 4. One water always reports 1. Two fluids use 1 and 2. Three and four fluids also report 3 and 4.
- `GetHeightBilinear` returns the same height data as `GetHeight`, with bilinear filtering instead of nearest-cell sampling. Use this when gameplay tracks the water surface smoothly.

Returns `false` when no simulation contains the position or no valid data is available.

##### Normals

```c#
bool GetNormal(Vector3 worldPos, out Vector3 normal)
```

Samples the world-space surface normal at the specified position.

##### Distance field

```c#
bool GetNearestFluidLocation2D(Vector3 worldPos, out Vector3 fluidLocation)
bool GetNearestFluidLocation3D(Vector3 worldPos, out Vector3 fluidLocation)
```

Samples the fluid distance field to find the nearest location containing fluid.

- **2D** returns the nearest XZ location from the distance field; Y is copied from `worldPos.y`. Use this when you will sample other data at that horizontal location.
- **3D** returns the nearest location including the fluid surface height. Useful for placing audio sources or markers directly on the water line.

##### Example

This script places a GameObject containing an AudioSource at the nearest fluid location relative to the object. Attach it to a camera or player.

```c#
public class FluidFinder : MonoBehaviour
{
    public GameObject audioSource;

    void Update()
    {
        FluidFrenzy.FluidSimulationManager.GetNearestFluidLocation3D(transform.position, out Vector3 location);
        audioSource.transform.position = location;
    }
}
```

Enable **Readback Distance Field** on the simulation settings or this returns `false`.

<a name="per-simulation-brushes"></a>
### Per-simulation brushes

The manager applies to every overlapping simulation. When you already have a `FluidSimulation` reference, call the instance methods on that sim instead.

```c#
AddFluidCircle(Vector3 worldPos, Vector2 size, float amount, float falloff, int layer, float timestep)
AddFluidSquare(Vector3 worldPos, Vector2 size, float amount, float falloff, int layer, float timestep)
AddFluid(Vector3 worldPos, Vector2 worldSize, Texture source, float amount, int layer, float timestep)

SetFluidHeightCircle(Vector3 worldPos, Vector2 size, float height, float falloff, int layer, FluidModifierSpace space)
SetFluidDepthCircle(Vector3 worldPos, Vector2 size, float height, float falloff, int layer, FluidModifierSpace space)

DampenVelocityCircle(Vector3 worldPos, Vector2 size, float strength, float falloff, float timestep)
DampenVelocity(Vector3 worldPos, Vector2 size, Texture texture, float strength, float timestep)
```

`AddFluidCircle` is what the manager `AddFluid` call uses. Square and texture overloads follow the same pattern. The texture red channel is the mask. The `layer` argument is a 0-based fluid index. 0 is fluid 1. 3 is fluid 4.

`SetFluidHeight*` writes a total surface height. `SetFluidDepth*` writes depth above the terrain. `FluidSimulation.FluidModifierSpace.WorldHeight` is world Y. `LocalHeight` is relative to the terrain. Min and max variants clamp instead of writing a value. Square and texture overloads exist for those as well.

`DampenVelocityCircle` reduces flow in a circular region. The texture overload uses the same red-channel mask as add-fluid.

Sediment has the same circle and square split on the simulation: `AddSedimentCircle`, `AddSedimentSquare`, plus set, min, and max variants. The manager `AddSediment` call uses the circle add.

<a name="creating-simulations-modifiers-obstacles"></a>
### Creating simulations, modifiers, and obstacles

`FluidSimulationManager` is the query and one-shot brush API. To spawn persistent objects (the same types the Scene View toolbar places), call `Create` on the component types. These methods work in play mode and in the editor. Created components register themselves in `OnEnable`, so every active simulation picks them up.

#### Simulations

```c#
FlowFluidSimulation sim = FluidSimulation.Create(
    settings, position, Quaternion.identity, terrain);

sim.AddFluidLayer<FluidFlowMapping>();
```

`Create` without a type argument uses Flow. Flux still works through `FluidSimulation.Create<FluxFluidSimulation>(...)`.

`settings` must be assigned before the simulation can `Init` (that happens from `Start`, or call `Init` yourself if you need GPU resources the same frame). `terrain` is optional and is passed to `SetTerrain` (Unity `Terrain`, `SimpleTerrain`, `Texture2D`, or `MeshCollider`).

#### Surfaces

You still need a material. These methods only spawn and wire the renderer.

```c#
WaterSurface.Create(sim, waterMaterial, flowMapping);
LavaSurface.Create(sim, lavaMaterial, flowMapping, sim.transform, "Fluid Renderer");
```

Pass parent as null (or omit it) to add the component on the simulation GameObject. Pass a parent transform to spawn a child renderer.

For a [Fluid Surface Bake](../fluid_simulation_components#fluid-surface-bake) with no live solver:

```c#
WaterSurface.Create(bake, waterMaterial, flowMapping);
LavaSurface.Create(staticSimulation, lavaMaterial, flowMapping);
```

`Create(bake, ...)` also spawns a [Fluid Simulation Static](../fluid_simulation_components#fluid-simulation-static). Pass an existing static simulation when you already have one. Set Mode to Static. Use Static or StaticFast flow mapping. See [Baked Surface Playback](../setup#setup-baked-surface).

#### In-memory settings

At runtime, create layer or simulation settings without writing assets:

```c#
FoamLayerSettings foam = FluidSettingsFactory.Create<FoamLayerSettings>(s => { /* optional */ });
FoamLayerSettings copy = FluidSettingsFactory.Duplicate(existingAsset);
```

#### Extension layers

Prefer these over raw `AddFluidLayer` when you need settings assigned in one call:

```c#
sim.AddFoamLayer(existingFoamSettings);
sim.AddHeatLayer(existingHeatSettings);
sim.AddFlowMapping(configure: s => s.flowMappingMode = FluidFlowMapping.FlowMappingMode.Static);
sim.AddWetnessLayer();
sim.AddErosionLayer();
sim.AddTerraformLayer();
sim.AddParticleGenerator(generator => { /* tune cascades, materials, etc. */ });
```

Pass `null` for settings to get a new in-memory instance from `FluidSettingsFactory`.

#### Terraform terrain and simulation

```c#
TerraformTerrain ground = TerraformTerrain.Create(
    position, terrainMaterial, Vector2.one, new Vector2Int(512, 512), parent);

FlowFluidSimulation sim = FluidSimulation.CreateTerraformSimulation(
    ground, waterMaterial, lavaMaterial, initSimulation: true);

// Or with Flux:
FluidSimulation.CreateTerraformSimulation<FluxFluidSimulation>(
    ground, waterMaterial, lavaMaterial);
```

`CreateTerraformSimulation` adds dual-layer fluid settings (or uses your settings asset), foam, static flow, `TerraformLayer`, and water/lava child surfaces. Mix pair Fluid 1 × Fluid 2 is on by default. Use `GetMixPair(a, b)` with 0-based fluid indices to tick other pairs. Pass `null` for a material to skip that surface.

#### Editor presets

In the editor, `FluidSimulationMenu` still writes settings assets and default materials. Call the same methods the GameObject menu uses:

```c#
FluidSimulationMenu.CreateWaterSimulation(terrainObject);
FluidSimulationMenu.CreateLavaSimulation(terrainObject);
FluidSimulationMenu.CreateWaterWorldSimulation(terrainObject);
FluidSimulationMenu.CreateTerraformSimulation(terraformTerrainObject);
```

Those wrappers create a Flow simulation. Pass Flux types to the generic overloads if you still need that solver.

Use `FluidSimulation.Create` at runtime when you already have settings and a material. Use the menu presets when you want a new simulation with settings assets in the scene. The [Runtime Setup](../samples#samples-runtimesetup) sample does this with lava on a Unity Terrain.

#### Fluid modifiers

```c#
FluidModifierVolume.CreateSource(position, rotation, size, strength, layer);
FluidModifierVolume.CreateFlow(position, rotation, size, strength);
FluidModifierVolume.CreateFlowBox(position, rotation, size, strength);
FluidModifierPath.Create(position, rotation, length, width, strength);
FluidModifierVolume.CreateForce(position, rotation, size, strength);
FluidModifierVolume.CreateVortex(position, rotation, size);
```

Yaw of `rotation` sets flow and force direction. After create, change the public `sourceSettings` / `flowSettings` / `forceSettings` fields as needed. `CreateFlowBox` uses Set blend and a rectangle. Size X is width. Size Y is length along the flow.

#### Terrain and terraform brushes

```c#
TerrainModifier.Create(position, rotation, size, strength, layer, splat);
SedimentModifier.Create(position, rotation, size, strength, layer);
TerraformModifier.Create(position, rotation, size);
```

`TerrainModifier` and `SedimentModifier` need an `ErosionLayer` on the simulation. `TerraformModifier` needs a `TerraformLayer`. `SedimentModifier` paints carried sediment. It does not change ground height until erosion deposits that sediment.

#### Obstacles

```c#
FluidSimulationObstacle.CreateBox(position, rotation, size);
FluidSimulationObstacle.CreateSphere(position, rotation, radius);
FluidSimulationObstacle.Create(shape, position, rotation, size);
```

Shape helpers also exist for cylinder, ellipsoid, wedge, hex prism, cone, and capsule. Changing an obstacle at runtime still goes through `FluidSimulationManager.RequestObstacleUpdate` when you edit it by hand; `Create` already registers the new object.

---

<div style="page-break-after: always;"></div>

<a name="using-shadergraph"></a>
