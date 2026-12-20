# Chunks, World Streaming and Large-Scale Crowds

**Status:** technical synthesis in progress.  
**Scope:** engine-independent architecture for large or effectively unbounded worlds and populations. This document complements `procedural-generation.md` and `performance-optimization.md`; it does not assume that a particular engine exposes threads, jobs, instancing, or a specific streaming API.

## 1. Chunks: spatial units, not necessarily squares

A **chunk** is a bounded region used as a unit of generation, loading, unloading, caching, persistence, or simulation. A chunk may be a square grid cell, a 3D volume, a terrain tile, a city sector, or another partition appropriate to the world.

For a regular 2D grid with chunk width (S), a world position maps conceptually to:

`chunkX = floor(worldX / S)`  
`chunkY = floor(worldY / S)`

Use mathematical floor, not integer truncation toward zero: negative coordinates otherwise map incorrectly. The local coordinate is the world coordinate minus the chunk origin.

Chunk size is a trade-off:
- Smaller chunks give finer streaming, culling, persistence and simulation control, but increase bookkeeping, boundaries and scheduling overhead.
- Larger chunks reduce management overhead, but may load/generate too much content and make culling or updates less granular.
- The appropriate size depends on movement speed, content density, generation cost, memory, visibility and target hardware. There is no universal 32×32 answer.

A chunk grid is one possible spatial partition. Different systems may need different partitions: terrain chunks, navigation tiles, audio regions, NPC simulation cells and render batches do not necessarily need identical boundaries.

## 2. Infinite-world illusion and streaming lifecycle

An “infinite” world is generally a finite active window over a much larger coordinate space, with regions generated or loaded as needed.

A typical lifecycle:

1. Determine the player's current chunk and movement direction.
2. Compute the desired active set using a view/streaming radius or shape.
3. Find missing chunks and enqueue them.
4. Prioritize work by relevance: imminent visibility, distance, direction of travel, gameplay importance and predicted arrival.
5. Generate or load data in bounded jobs.
6. Validate that a completed job is still relevant, then integrate it into the live world.
7. Unload or cache regions outside the active set, subject to persistence and gameplay rules.

### 2.1 Scheduling and frame budgets

Do not assume that “one or two chunks per frame” is a robust universal limit. Chunk costs vary widely. Prefer a measured time/work budget, such as a maximum amount of CPU time or a bounded number of tasks per frame. Track worst-case frame time, not only average time.

Useful scheduling practices:
- Use a priority queue rather than a fixed “front, sides, back” rule alone.
- Predict likely movement, but retain a fallback for sudden turns or teleportation.
- Add hysteresis: use different enter/leave thresholds or a short retention window to prevent chunks repeatedly loading and unloading at a boundary.
- Cancel obsolete work where safe, or discard its result when it completes.
- Tag jobs with chunk coordinates and generation/version identifiers so a late result cannot overwrite a newer request.
- Keep a safety margin around active regions when algorithms need neighboring data.

### 2.2 Background work and thread safety

Generation can be asynchronous or parallel **only to the extent permitted by the engine and data structures**. A robust division is:
- Background/job work: pure calculations, deterministic terrain samples, procedural descriptors, mesh buffers or navigation data when the API allows.
- Main/render thread: scene graph mutations, GPU resource creation, physics registration and other engine operations that are explicitly thread-affine.

If worker threads are unavailable, divide generation into small resumable stages and process them under a per-frame time budget. Asynchronous does not automatically mean parallel, and moving unsafe engine calls to another thread can cause crashes or corruption.

### 2.3 Boundaries, halos and seams

Neighboring chunks often need shared context. Examples include terrain normals, vegetation rules, roads, rivers, structures, navigation and voxel faces.

Common strategies:
- **Halo/ghost border:** each chunk samples a margin of neighboring data, but only owns and writes its interior.
- **Global-coordinate sampling:** evaluate procedural functions in world coordinates so the same location receives the same value regardless of which chunk asks.
- **Deterministic ownership:** define which chunk owns a boundary object or edit, avoiding duplicate trees, props or entities.
- **Neighbor-aware meshing:** delay final boundary geometry until required neighbor information exists, or rebuild affected borders when neighbors arrive.
- **Seam stitching:** use compatible edge vertices, transition meshes or LOD stitching when adjacent chunks use different resolutions.

A margin is not a magic fix by itself. The width and data required depend on the operation: normals may need nearby samples, while a large tree or road spline may cross many chunks. Define cross-boundary ownership and update rules explicitly.

## 3. Deterministic generation and persistence

A useful model is:

`chunkData = generate(worldSeed, chunkCoordinate, generatorVersion, parameters)`

This makes regions independently reproducible when the generator is deterministic and its inputs remain stable. For robust saves, record enough metadata to reproduce old worlds: generator version, relevant parameters, coordinate conventions and any content/configuration identifiers that affect output.

Separate three kinds of state:

1. **Regenerable base content:** terrain, static placement and other data reproducible from the generation inputs.
2. **Persistent deltas:** player edits, opened containers, harvested resources, destroyed structures and other changes relative to the base.
3. **Dynamic simulation state:** NPC identities, positions, health, schedules, ownership, timers and events that must survive unloading if the game promises continuity.

Saving only player edits is insufficient if distant agents or world systems evolve in ways that matter. A game may instead intentionally abstract or reset distant simulation, but that is a design rule and should be explicit.

For large worlds, consider compact delta records, region snapshots, event logs or periodic checkpoints. The right persistence model depends on save size, rollback needs, multiplayer authority and how much off-screen simulation must remain continuous.

## 4. Chunk geometry and rendering

### 4.1 Mesh consolidation and exposed faces

In block/voxel worlds, emitting only faces adjacent to empty or transparent space can avoid hidden geometry. Greedy meshing can merge compatible coplanar faces into larger quads, reducing vertex and triangle counts further.

A chunk mesh can reduce per-object overhead and draw submissions, but “one mesh per chunk” is not always optimal:
- Different materials, transparency, render layers or lighting paths may require separate batches.
- Very large meshes reduce culling granularity.
- Rebuilding a whole mesh after a small edit can be expensive; submeshes or smaller mesh sections may help.
- Chunk boundaries need neighbor information to avoid internal faces or visible cracks.

### 4.2 Render LOD and simulation LOD are different

Render LOD changes visual representation: geometry density, material, animation detail or impostor representation. Simulation LOD changes how much world logic is updated. They can be coordinated, but should not be treated as the same system.

Use distance and projected screen size together where appropriate. A distant but important object may need more detail than an unimportant object at the same distance.

### 4.3 Physics and unloading

Distant chunks often do not need full collision or active rigid-body simulation. Use simplified collision, static representations, query-only data or no active collider when gameplay allows. Preserve required world interactions and ensure that enabling collision on approach does not create visible popping or invalid overlaps.

Unloading a chunk should also stop its scheduled updates and release or cache resources correctly. Pooling may reduce allocation churn, but pools consume memory and need reset rules; they are not automatically beneficial.

## 5. Large populations: simulation LOD

A crowd does not require every individual to be a fully instantiated scene object at all times. Separate **agent state** from **agent presentation**.

A useful tier model:

- **Near / high relevance:** full navigation, perception, combat, animation and collision.
- **Middle distance:** lower-frequency decisions, simplified movement and cheaper collision.
- **Far:** compact agent records or group-level simulation; update only the properties that affect future gameplay.
- **Very far / abstract:** aggregate counts, resources, threat levels or scheduled events, if individual identity and exact continuity are not required.

Promotion from abstract data to a live agent needs a defined reconstruction rule. Demotion needs a snapshot of the state that matters. Avoid spawning all agents at one point or resetting their positions when a chunk wakes up.

Chunk population can be represented by per-agent records, groups or aggregates. Choose the least detailed representation that preserves the game's promises. A count such as “40 enemies” cannot preserve unique health, inventory or individual pursuit history unless those properties are intentionally discarded or stored elsewhere.

## 6. Flow-field pathfinding

A flow field is a shared direction field that guides many agents toward a common destination or destination set.

### 6.1 Basic construction

For a grid or navigation graph:
1. Choose the destination cell (or destination region).
2. Run a graph search outward from the destination, recording a distance/cost value for reachable cells.
3. For each cell, select a valid neighboring cell with lower accumulated cost.
4. Store a direction toward that neighbor, or derive/interpolate a vector from the cost field.
5. Each agent samples the field at its position and follows the direction, with local steering for obstacles and crowd separation.

For uniform movement costs, breadth-first search can compute distances. With weighted terrain or movement costs, use Dijkstra's algorithm or another suitable weighted shortest-path method. The field can be reused by many agents heading to the same goal.

### 6.2 What it saves—and what it does not

The expensive global path computation is shared rather than independently repeated for every agent. However, total cost is not constant as agent count grows:
- Each agent still samples the field and updates its movement.
- Local avoidance, collision, animation and perception still cost CPU/GPU time.
- Rebuilding the field after moving the goal or changing obstacles can be expensive.
- Multiple destinations, factions or movement capabilities may require multiple fields or specialized policies.

Use region hierarchies or coarse-to-fine fields for large maps. Update the field when meaningful changes occur, not necessarily every frame. Cache fields for stable goals where appropriate.

### 6.3 Flow field versus local steering

A flow field provides global route guidance; it does not automatically solve close-range crowd movement. Combine it with local steering, obstacle avoidance and separation. If the navigation graph is disconnected, agents need unreachable-state handling or alternate goals.

## 7. Flocking, spatial hashing and update scheduling

### 7.1 Boids / flocking

The classic flocking model combines three local tendencies:
- **Separation:** avoid crowding or collision with nearby agents.
- **Alignment:** steer toward the average heading of nearby agents.
- **Cohesion:** steer toward the local group's center.

These are steering influences, not a complete navigation or combat AI. Weighting, neighbor radius, speed limits, obstacles and the global goal determine the resulting behavior. Flocking can look organic, but can also cause oscillation, clumping or poor navigation without constraints.

### 7.2 Spatial partitioning

A naive all-pairs neighbor check costs roughly (O(n^2)). A uniform grid or spatial hash places agents into cells so each agent checks only nearby cells. Query adjacent cells too; checking only the current cell misses neighbors near cell boundaries.

Cell size should be chosen relative to interaction radius and density. Spatial partitioning reduces unnecessary comparisons but has overhead: moving agents must update their cell membership, and dense hotspots can still contain many neighbors. A grid is not guaranteed to make every query constant-time.

### 7.3 Staggered updates

Updating a fraction of agents each frame can reduce spikes. For example, distribute agents across update groups and process a different group each frame. But “one fifth per frame” is only an example:
- High-priority or nearby agents may need more frequent updates.
- Staggering should avoid synchronized bursts.
- Interpolate or predict between updates to prevent visible stutter.
- Critical events (damage, target changes, collision) may require immediate handling.

## 8. Crowd rendering and animation

- **Instancing** can reduce draw submissions when agents share compatible geometry/material and the renderer supports it. It does not remove per-agent animation, visibility, shadow, overdraw or GPU costs.
- Vary shared models through instance attributes, palettes or animation offsets where supported; variation is not literally free.
- Use simpler rigs, fewer animation updates, impostors or sprites at distance when visually acceptable.
- Vertex Animation Textures (VAT) can move animation work toward texture sampling/shader evaluation, but require a compatible pipeline and have memory, precision and flexibility trade-offs.
- Use simple collision shapes for crowd interactions when they adequately represent gameplay. Avoid expensive mesh-vs-mesh collision for routine neighbor avoidance.
- Set active-agent budgets from profiling and gameplay requirements, not arbitrary universal numbers such as 150.

## 9. Case study lead: Days Gone

**REPORTED:** public developer-related material describes Days Gone's horde technology and open-world systems supporting hordes that could encompass several hundred enemies. This is evidence that large visible crowds were a real production goal, not evidence for any particular internal algorithm.

**Do not infer** that Days Gone used one shared flow field, a particular spatial hash, a fixed active-agent cap, or the exact LOD scheme described in this document without a technical presentation or primary source establishing those details.

Sources:
- DigiPen, developer interview/profile discussing the open-world horde systems: https://www.digipen.edu/showcase/news/three-digipen-alumni-turn-the-pacific-northwest-into-post-apocalyptic-playground-with-days-gone
- GamesBeat interview discussing the team's “horde tech” concept: https://gamesbeat.com/how-days-gone-creators-built-the-horde-of-zombie-like-creatures-in-e3-demo/

## 10. Common oversimplifications to reject

- “The world is infinite”: usually an effectively unbounded coordinate space with finite active resources.
- “Same seed means same world forever”: only with stable generator version, parameters, dependencies and conventions.
- “Generate 1–2 chunks per frame”: fixed counts ignore variable task cost; use measured budgets.
- “Always use a worker thread”: engine APIs and resource operations may be thread-affine.
- “One chunk equals one draw call”: material, pass, transparency and renderer constraints can split submissions; huge batches can harm culling.
- “Flow field cost is almost identical for 10 or 1,000 agents”: shared path construction helps, but per-agent and rebuild costs remain.
- “Only visible agents need simulation”: audio, persistence, world consequences and gameplay continuity may require off-screen updates.
- “Zero allocations in the main loop”: a useful optimization target for hot paths, not a blanket guarantee or substitute for profiling.

## 11. Experiments to build

All items below are **proposed experiments**, not completed validations.

1. **Chunk size benchmark:** compare several chunk dimensions under the same world density; record generation time, active memory, draw submissions, culling efficiency and hitch frequency.
2. **Streaming scheduler:** compare distance-only priority with direction-aware priority and predictive scheduling; measure visible pop-in and wasted work after turns.
3. **Seam test:** generate terrain, roads and large props across chunk boundaries; test deterministic edge samples, duplicate ownership and LOD transitions.
4. **Persistence test:** modify a chunk, unload/reload it, restart the game and compare base generation plus deltas.
5. **Flow-field benchmark:** compare per-agent A* (or another individual path strategy) against a shared field at multiple crowd sizes and obstacle-change rates.
6. **Spatial hash benchmark:** compare all-pairs neighbor checks with grid/hash queries at different densities and cell sizes.
7. **Simulation LOD test:** compare full simulation with near/mid/far tiers; inspect CPU time, memory and visible continuity after promotion/demotion.
8. **Crowd rendering test:** compare individual meshes, batching and instancing where supported; record CPU, GPU, draw calls, shadows and animation cost.

## 12. Implementation checklist

- [ ] Chunk coordinate mapping handles negative coordinates correctly.
- [ ] Chunk dimensions are justified by profiling and content density.
- [ ] Active-set scheduling includes priority, hysteresis and stale-job handling.
- [ ] Background work respects engine thread-safety constraints.
- [ ] Chunk borders use global sampling, halos or explicit seam/ownership rules.
- [ ] Generator version and parameters are part of save compatibility.
- [ ] Regenerable content, persistent deltas and dynamic state are distinguished.
- [ ] Rendering LOD and simulation LOD are designed separately.
- [ ] Distant NPC state preserves the continuity the game promises.
- [ ] Flow fields account for weighted costs, unreachable cells and changing goals/obstacles.
- [ ] Spatial queries include neighboring cells and are benchmarked under dense hotspots.
- [ ] Crowd update cadence prioritizes relevant agents and avoids visible stutter.
- [ ] Instancing and animation methods are verified on the target renderer/device.
- [ ] Memory, CPU, GPU, frame pacing and thermal behavior are measured on target hardware.
