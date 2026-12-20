# Flow Fields, Chunk Boundaries and Procedural World Reliability

**Status:** technical synthesis in progress.  
**Scope:** engine-independent algorithms and debugging practices. The examples are conceptual; API availability and performance must be verified in the target engine.

## 1. Flow-field pathfinding: the three-layer model

A flow-field system commonly separates navigation into three related representations:

1. **Cost / obstruction field:** whether a cell is traversable and how expensive it is to cross.
2. **Integration field:** accumulated cost from each cell to a destination set.
3. **Flow / direction field:** a direction that descends the integration cost toward a destination.

This separation is useful because the terrain cost map can persist while integration and direction fields are rebuilt for new goals or changed navigation conditions.

### 1.1 Cost field

Each grid cell stores a traversal cost or an impassable marker. Example values might represent ordinary ground, mud, water, fire or blocked terrain. The numeric scale is a design choice: what matters is that costs are non-negative and consistently interpreted.

Important details:
- Decide whether the cost is associated with entering a cell, leaving a cell, or traversing an edge. This affects the integration update.
- For diagonal movement, account for diagonal distance and prohibit corner cutting when either adjacent orthogonal cell is blocked, if that matches the movement model.
- A cell marked traversable does not guarantee that an agent with nonzero radius can pass. Inflate obstacles or use clearance/distance data appropriate to the agent size.
- Different agent classes may need different cost fields: a flying unit, a large vehicle and a small humanoid do not share identical traversability.

### 1.2 Integration field

Initialize the destination cell or destination set with cost zero, then propagate outward through the navigation graph.

- Uniform edge costs: breadth-first search (BFS) can be used when each move has equal cost.
- Non-uniform non-negative edge costs: Dijkstra's algorithm is the standard general choice.
- A* is usually associated with a single start and goal query; Dijkstra's full distance map is useful when many starts share a destination.
- More advanced grid solvers, including Eikonal / Fast Marching / Fast Iterative approaches, can produce smoother approximations in some settings, with different complexity and implementation trade-offs.

For a node (u) reached from neighbor (v), the update must include the appropriate traversal cost and movement distance, for example:

`integration[u] = min(integration[u], integration[v] + traversalCost(v,u) * stepDistance(v,u))`

The exact formula depends on whether cost is per-cell, per-edge, and how diagonal movement is modeled. Do not blindly add the destination cell's cost if the chosen convention defines cost on departure.

### 1.3 Direction field

For each reachable cell, choose a neighboring direction that reduces integration cost, or estimate the negative gradient of the integration field. Mark unreachable cells explicitly.

A simple “choose the lowest of eight neighbors” implementation is easy to debug but can create grid-shaped or diagonal artifacts. Smoother gradient-based fields or Eikonal-style integration can improve path shape, but must still respect obstacles and connectivity.

**Important:** a vector field is guidance, not a proof that a continuous agent can safely move along the vector. Validate the proposed movement against collision geometry and local constraints.

### 1.4 Agent movement and actual complexity

The expensive global path computation is shared by agents using the same field and navigation assumptions. It is therefore misleading to say that 10 and 1,000 agents cost almost the same.

A more accurate model is:

- Field construction: primarily related to the number of traversable cells/edges and the chosen solver.
- Per-agent work: field lookup, movement integration, local avoidance, collision, animation, perception and state updates.
- Rebuild work: required when destination, topology or relevant traversal costs change.

Flow fields are especially attractive when many agents share one destination or destination set. Multiple goals can be initialized as multiple zero-cost sources; each cell then follows the least-cost reachable goal, subject to the graph and cost model.

References:
- Amit Patel, *Variants of graph search — Flow fields*: https://theory.stanford.edu/~amitp/GameProgramming/Variations.html
- openage, *Field Types*: https://github.com/SFTtech/openage/blob/master/doc/code/pathfinding/field_types.md
- Caleb Wiebolt, *Group Pathfinding With Flow Fields*: https://therealcaleb116.github.io/Portfolio/Pages/Projects/FlowFieldPathfinding.html

## 2. Flow-field optimization and failure modes

### 2.1 Rebuild policy

Rebuilding only when the target changes cell is a useful baseline, not a complete invalidation rule. Rebuild or incrementally repair the field when relevant conditions change, such as:
- destination cell or destination set;
- newly blocked or opened passages;
- terrain cost changes that alter optimal routes;
- navigation topology or agent capability changes.

If the target moves within its current cell, the discrete field may remain usable, though local steering can still track the precise target position. Use a threshold or hysteresis to avoid rebuilding repeatedly around cell boundaries.

### 2.2 Bounded fields and hierarchical navigation

A local field around the player can reduce work, but agents outside it need a valid policy. Options include:
- a coarser global navigation graph or region graph;
- a larger cached field;
- a high-level route to the local field boundary;
- direct steering only when line of sight and obstacle checks make it safe.

“Walk in a straight line until entering the field” is not generally safe in obstacle-rich worlds.

### 2.3 Incremental calculation

Large fields can be processed over multiple frames or jobs. While a field is incomplete:
- retain the previous valid field if possible;
- mark unfinished cells as unavailable rather than treating default values as valid directions;
- avoid exposing a partially built field as if it were complete;
- version requests so an obsolete calculation cannot replace a newer one.

Preallocated arrays and reusable queues can reduce allocation pressure in hot paths. The appropriate representation (byte, integer, fixed-point or floating point) depends on maximum path cost, precision and overflow handling. A byte is not automatically sufficient for a large map.

### 2.4 Bilinear interpolation and obstacle safety

Interpolating direction vectors from neighboring cells can reduce visible grid-stepping. However:
- normalize the interpolated direction when appropriate;
- reject or reproject vectors that point into obstacles;
- do not interpolate across disconnected or unreachable regions;
- consider sampling the integration gradient and then applying collision-aware steering.

A safe alternative is to use the field for coarse direction and apply local collision/avoidance checks to the final velocity.

### 2.5 Common bugs

- **Corner trapping:** use agent-clearance-aware navigation, obstacle inflation or collision-aware steering; prohibit diagonal transitions through blocked corners.
- **Blocked target:** project the target to the nearest reachable walkable cell, not merely the geometrically nearest walkable cell if that cell is disconnected.
- **Crowd bottlenecks:** combine global guidance with local separation/avoidance, capacity-aware goals or multiple approach corridors.
- **Stale field:** version and invalidate fields after relevant topology/cost changes.
- **Oscillation:** use consistent tie-breaking, smoothing with safety checks, and hysteresis where agents switch between equivalent directions.
- **Unreachable cells:** store an explicit unreachable sentinel and define fallback behavior.

## 3. Chunk boundaries: continuity rules

### 3.1 Sample procedural functions in global coordinates

For a world-space sample at position (p), evaluate procedural functions using the same global coordinate regardless of which chunk requests it. A conceptual mapping is:

`worldX = chunkX * chunkSize + localX`  
`worldY = chunkY * chunkSize + localY`

This avoids restarting the noise domain at each chunk. Ensure adjacent chunks use identical coordinate units, transforms, precision conventions and generator versions.

For negative coordinates, use mathematical floor for chunk mapping. Languages whose integer division truncates toward zero need explicit floor division. A positive modulo helper may also be required for local coordinates.

### 3.2 Halos, ghost cells and normal calculation

A chunk may need samples outside its owned interior. A **halo** (also called ghost border) stores or samples a margin around the chunk to support neighborhood operations such as:
- finite-difference terrain normals;
- smoothing filters;
- erosion or cellular updates;
- vegetation and prop rules that inspect nearby cells;
- voxel meshing that needs adjacent occupancy.

One sample of padding may be enough for a simple first-order finite difference, but wider stencils and larger structures require a wider halo. Define which chunk owns each output cell: halo samples provide context and should not create duplicate ownership.

For meshes, adjacent chunks must agree on shared edge positions and normals. If normals are computed independently, use consistent sampling and compatible boundary rules.

### 3.3 Cross-boundary objects

Large props, buildings, trees, roads and rivers can cross chunk boundaries. Common approaches:
- **Deterministic anchor ownership:** assign each object to exactly one chunk using a stable anchor coordinate.
- **Spatial overlap queries:** each chunk asks which anchored objects intersect its bounds, including the maximum object radius/extent.
- **Global object records:** keep the object as one logical entity and render/cull its parts in affected chunks.
- **Multi-stage generation:** establish terrain/navigation first, then place structures and decoration using a shared region context.

Do not let each chunk independently roll a random chance to create an object near its edge. That causes duplicates, gaps and order-dependent results.

### 3.4 LOD seams

Adjacent chunks at different mesh resolutions can develop T-junctions or cracks. Solutions include:
- edge stitching / transition topology;
- skirts (extra vertical geometry hiding small gaps);
- geomorphing or compatible edge sampling;
- enforcing compatible neighbor LOD levels.

Skirts hide cracks but do not fix all normal, shadow, collision or topology inconsistencies. They are a rendering workaround, not a universal seam solution.

### 3.5 Floating-point precision and large worlds

Single-precision coordinates lose representational precision as magnitudes grow. Symptoms can include jitter, unstable transforms and visible rendering artifacts. Strategies include:
- integer or high-precision chunk coordinates plus small local coordinates;
- camera-relative rendering;
- floating-origin/origin shifting;
- high/ double precision world state where supported;
- keeping physics and rendering coordinate systems consistent during origin shifts.

Do not assume that storing chunk coordinates as integers alone solves precision problems: conversion to large float world positions can reintroduce them. Floating-origin systems must shift or rebase all relevant world systems consistently, including physics, particles, audio and cached transforms as applicable.

References:
- Babylon.js, *Large World Rendering / Floating Origin*: https://doc.babylonjs.com/features/featuresDeepDive/scene/large_world
- Godot, *Large world coordinates*: https://docs.godotengine.org/en/4.5/tutorials/physics/large_world_coordinates.html

## 4. Deterministic procedural randomness

### 4.1 Coordinate-derived randomness

A region or object can derive its random stream from stable identifiers:

`objectSeed = hash(worldSeed, systemId, objectCoordinate, generatorVersion)`

This makes generation independent of chunk load order and prevents one subsystem's random calls from shifting another subsystem's sequence.

Use separate domains/identifiers for terrain, vegetation, structures, enemies, loot and decoration. Prefer stable numeric IDs or explicitly specified string hashing rather than runtime-dependent string hash functions.

### 4.2 Cross-platform determinism

Integer hashing can be more reproducible than relying on floating-point random calculations, but it is not automatically cross-platform deterministic. Specify:
- integer width and signedness;
- overflow/wrapping semantics;
- byte order if hashing serialized data;
- exact hash algorithm and version;
- conversion from hash bits to ranges;
- floating-point operations and rounding if results later use floats.

For gameplay-critical placement, use a well-defined integer pipeline where practical. For visual noise, small floating-point differences may be acceptable, but must not silently alter collision, loot or other authoritative game state.

### 4.3 Save model

A seed alone reproduces only the base world under the same generator and configuration. Persist:
- world seed and generator version;
- relevant parameters/content version;
- player edits and persistent world deltas;
- dynamic entity state that must survive unloading;
- migration information if old generator versions are no longer executable.

A debug HUD showing seed, chunk coordinate, generator version and job timings is extremely useful for reproducing bugs.

## 5. Terrain composition: scale, biomes and drainage

### 5.1 Build from large scale to small scale

A robust terrain pipeline often combines:
1. macro-scale landmass and elevation structure;
2. regional terrain forms and mountain ranges;
3. local detail and erosion-like features;
4. materials, vegetation and small props.

fBm combines noise layers across frequencies and amplitudes. Octaves, lacunarity and gain are controls, not magic realism sliders. More octaves increase evaluation cost and can introduce detail that is invisible or unstable at the target resolution. Use filtering/LOD appropriate to sampling scale.

Ridged noise can create ridge-like structures by transforming the noise signal (often involving an absolute value and inversion), but it does not automatically create geologically plausible mountain systems. Domain warping distorts coordinates and can make patterns less regular; it is not physical erosion.

### 5.2 Continents and islands

Low-frequency fields can help define broad land/sea regions. Radial falloff can create island-like masks, but tends to produce a designed island shape rather than natural global geography. Combine large-scale fields, tectonic-inspired constraints or authored masks when stronger geographic coherence is required.

### 5.3 Biomes

Temperature and moisture are useful axes for biome classification. Elevation, latitude, slope, exposure and seasonality can also matter. Use weighted blending near biome transitions for materials and vegetation density, while retaining discrete gameplay categories where needed.

A biome map should not be only two independent noise samples if the goal is coherent ecology. Derive climate fields from macro geography where possible, then apply biome suitability rules and local constraints.

### 5.4 Rivers and drainage

A river network should be consistent with terrain and drainage. A more principled procedural approach uses a height field, determines downhill flow directions, accumulates upstream contributing area, and extracts channels above a threshold. Then enforce connected drainage toward basins, lakes or ocean and handle sinks/depressions.

Following the gradient of arbitrary noise or using the zero contour of another noise field can create decorative stream-like patterns, but does not by itself guarantee hydrological consistency. Label these as artistic river patterns, not physically derived drainage.

### 5.5 Artistic erosion versus physical erosion

Smoothing, sharpening, slope masks and multi-scale noise can imitate selected erosion cues at low cost. They should be described as **erosion-inspired shaping** or **artistic erosion**, not as a physical erosion simulation. Hydraulic/thermal erosion models explicitly move sediment or modify terrain according to modeled processes and have different costs and artifacts.

## 6. Hordes and crowd-system refinements

- **LOD hysteresis:** use different thresholds for promotion and demotion to avoid rapid switching at a boundary. The actual distances depend on camera, visibility, movement speed and cost.
- **Off-screen spawning:** spawn outside view or behind occluders only when this does not violate simulation continuity or player knowledge. It is a presentation rule, not a substitute for population state.
- **AI Director:** a pacing system may adapt encounters to player state, but should respect fairness, authored constraints and reproducibility. Do not assume every game needs dynamic difficulty adjustment.
- **Budgets:** cap active agents, corpses, particles, audio voices, raycasts and expensive queries based on profiling and gameplay needs.
- **Queued path requests:** useful for individual pathfinding systems; prioritize urgent agents and cancel stale requests.
- **RVO / ORCA:** reciprocal collision avoidance is a local velocity-selection method, not global pathfinding. It complements navigation guidance and has assumptions about agent behavior and feasible velocities. The original ORCA work formalizes reciprocal responsibility and demonstrates large multi-agent simulations.
- **Audio aggregation:** distant crowds can use layered ambience or grouped emitters instead of one fully detailed sound source per agent.
- **Distant representations:** sprites, impostors or particles can communicate crowd presence, but must be reconciled with the underlying population state when the player approaches.

Reference:
- ORCA research project and publications: https://gamma-web.iacs.umd.edu/ORCA/

## 7. Procedural quality: avoid quantity without identity

Procedural volume does not guarantee meaningful variety. A world can contain thousands of technically different objects and still feel repetitive.

Useful controls:
- combine authored landmarks and handcrafted templates with procedural placement;
- give regions distinct identities through coherent combinations of climate, terrain, resources, architecture and population;
- use budgets or constraints for danger, loot, resources and encounter density;
- validate connectivity, spawn safety, objective reachability and required resource availability;
- run automated seed batches and record failing seeds;
- expose a small number of high-impact parameters and visualize their effects.

Flood fill is useful for simple grid connectivity, but it does not prove that a 3D space is traversable for a character of finite size. Validation should use the same movement and clearance assumptions as gameplay.

## 8. Debugging and validation tools

Recommended debug overlays and telemetry:
- chunk borders, coordinates, active/loading/unloading state;
- generation queue and priority;
- per-chunk generation, mesh-build and upload time;
- seed, generator version and parameter fingerprint;
- halo/ownership visualization for cross-boundary objects;
- LOD level and seam visualization;
- cost, integration and flow fields rendered as heatmaps/arrows;
- unreachable cells, blocked target and obstacle-clearance visualization;
- agent simulation tier, update age and path/avoidance state;
- memory, CPU/GPU timings and frame-time spikes.

Automated tests should cover many seeds, negative coordinates, chunk load-order permutations, unload/reload cycles, generator-version changes and boundary cases. A test over hundreds of seeds is a useful stress test, not proof that all rare failures have been eliminated.

## 9. Proposed experiments (not yet validated)

1. **Flow-field solver comparison:** BFS vs Dijkstra vs an Eikonal-based method on the same maps; measure build time, path quality, memory and artifacts.
2. **Dynamic invalidation:** add/remove obstacles and alter terrain costs; compare full rebuild, local repair and stale-field failure behavior.
3. **Interpolation safety:** compare discrete directions, bilinear vector interpolation and gradient sampling near corners and narrow passages.
4. **Chunk load-order test:** generate adjacent chunks in different orders and compare shared edge samples and object placement.
5. **Halo-width test:** compare one-cell and wider halos for normals, smoothing, vegetation and large structures.
6. **Negative-coordinate test:** test positions just below, at and above chunk boundaries on both sides of zero.
7. **Determinism test:** compare results across repeated runs, reordered chunk requests and target platforms; record exact integer/hash and floating-point assumptions.
8. **Drainage test:** compare decorative noise rivers with height-derived flow accumulation; inspect connectivity, sinks and ocean/lake outlets.
9. **Seed-batch validation:** generate a large seed batch and automatically test spawn safety, reachability and resource/objective constraints.

## 10. Implementation checklist

- [ ] Cost-field convention (cell vs edge cost) is explicit.
- [ ] BFS is used only for equal-cost edges; weighted costs use an appropriate weighted solver.
- [ ] Diagonal movement accounts for corner cutting and agent clearance.
- [ ] Integration fields handle unreachable cells and multiple goals.
- [ ] Direction interpolation cannot steer agents through obstacles.
- [ ] Field invalidation responds to relevant goal, topology and cost changes.
- [ ] Global-coordinate sampling is identical across chunk boundaries.
- [ ] Halo width matches the largest neighborhood operation.
- [ ] Cross-boundary objects have deterministic ownership.
- [ ] LOD transitions are tested for cracks, normals, shadows and collision.
- [ ] Large-world precision strategy covers rendering and simulation systems.
- [ ] Hashing and integer overflow behavior are explicitly specified.
- [ ] Save data includes generator compatibility and persistent dynamic state.
- [ ] Biome transitions, rivers and erosion claims match the actual model.
- [ ] Procedural output is validated over many seeds and boundary cases.
- [ ] Debug overlays expose the state needed to reproduce failures.
