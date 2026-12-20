# Performance Engineering — Research Guide

**Status:** Initial research map  
**Primary target:** Mobile devices and the Pocket runtime, without assuming native-engine features are available.

## 1. Performance is a system property

A game can be limited by CPU, GPU, memory, bandwidth, garbage collection, asset loading, shader compilation, thermal throttling or synchronization. “FPS optimization” is not one technique.

First identify the bottleneck. A GPU optimization does little for a CPU-bound frame; reducing polygons does not fix expensive AI updates or allocation spikes.

Record frame time, not only average FPS:
- 60 FPS corresponds to about 16.67 ms per frame.
- 30 FPS corresponds to about 33.33 ms per frame.
- A stable frame time is usually more important to perceived smoothness than a high but erratic average.

These are timing conversions, not a performance promise for Pocket.

## 2. Profile before optimizing

Build a measurement discipline:
- Establish a repeatable scene and fixed camera path.
- Record device model, OS, runtime, browser/webview, quality settings and test duration.
- Measure CPU frame time and GPU frame time separately when tools permit.
- Track memory, object counts, draw calls, triangles, texture sizes and active simulation entities when measurable.
- Test cold start, warm start, camera turns, streaming boundaries and long sessions.
- Repeat tests; do not rely on one run.
- Keep baseline results and compare after each change.

For Pocket, use only metrics the environment actually exposes. If GPU time or memory is unavailable, mark it UNKNOWN rather than inventing a value.

## 3. Rendering efficiency

### 3.1 Visibility culling
Avoid submitting invisible work:
- View-frustum culling: skip objects outside the camera view.
- Back-face culling: avoid rendering back-facing triangle sides where appropriate.
- Occlusion culling: skip objects hidden behind other geometry.
- Distance culling: remove objects whose screen contribution is negligible.
- Portal/PVS methods: useful in structured indoor or cell-based spaces; less directly applicable to open outdoor views.

Culling has its own CPU and data-management cost. Measure whether the saved rendering work exceeds that cost.

### 3.2 Level of Detail (LOD)
Use simpler representations as objects become smaller on screen.

LOD can apply to:
- Mesh complexity.
- Materials and shader complexity.
- Texture resolution.
- Animation.
- Shadows.
- Audio and simulation.
- NPC decision frequency.

Distance alone is not always the best criterion. Screen-space size, visibility, importance and motion can provide better decisions.

### 3.3 Instancing, batching and draw-call control
Many repeated objects can be expensive if each creates independent render submissions.

Study:
- GPU instancing for repeated meshes/materials.
- Static batching or merged geometry for suitable static objects.
- Dynamic batching where its CPU cost is justified.
- Texture atlases and material consolidation.
- Spatially partitioned batches so distant or hidden groups can still be culled.

Trade-offs:
- Merging everything can make culling coarse and memory use larger.
- Batching can reduce draw-call overhead but may increase CPU work or reduce flexibility.
- Instancing support must be verified in the target renderer.

### 3.4 Overdraw and fill rate
Rendering many layers over the same pixels can become costly, especially with transparency, particles, foliage and full-screen effects.

Investigate:
- Front-to-back rendering where appropriate.
- Opaque geometry before transparent layers.
- Smaller transparent particle counts.
- Avoiding full-screen effects unless they materially improve the image.
- Fog as an artistic and visibility tool, not a substitute for real culling.

### 3.5 Shadows and lighting
Dynamic shadows and many dynamic lights can be expensive.

Potential strategies:
- Limit the number and range of dynamic lights.
- Use baked or precomputed lighting for static environments where supported.
- Use light probes or approximated ambient lighting for moving entities.
- Reduce shadow distance and resolution.
- Disable small-object shadow casting.
- Use simpler lighting at distance.

All such capabilities must be verified in Pocket before adoption.

## 4. Streaming and loading

A large world should not be fully resident or fully simulated.

Study:
- Chunk/cell streaming.
- Predictive prefetch based on velocity and heading.
- Priority queues.
- Incremental work budgets per frame.
- Background workers where supported.
- Asset caching and reuse.
- Memory budgets and eviction policies.
- Hysteresis between load and unload radii.
- Graceful fallback representations.

Avoid visible stalls by spreading work over frames. But incremental work does not make expensive work free; it controls when and how much work is performed.

For this city:
- Keep a nearby high-detail ring.
- Keep a lower-detail representation farther away.
- Generate or load upcoming sectors before they become visible.
- Unload only after a safety margin to prevent rapid load/unload oscillation.
- Persist changes before releasing chunk-owned resources.

## 5. Simulation LOD and crowds

Do not simulate every entity at full fidelity all the time.

Possible tiers:
- Near: full navigation, collision, animation, decision-making and interaction.
- Mid-range: simplified movement and less frequent decisions.
- Far: group-level or statistical behavior.
- Very far: persistent aggregate state, no per-frame actor updates.

Crowd optimization topics:
- Spatial grids, uniform grids, quadtrees or other neighbor-search structures.
- Local-neighbor queries rather than all-pairs comparisons.
- Flow fields and shared navigation.
- Group/cluster behavior.
- Animation instancing or GPU-driven animation where supported.
- Reduced update frequency.
- Representation changes at distance.
- Event-driven updates rather than polling every entity each frame.

Important: rendering many characters and simulating intelligent individuals are different problems. A crowd may look dense while most distant members use cheap representations and simplified behavior.

### Days Gone case study — what is documented

Developer/academic reporting describes Days Gone's horde technology and open-world systems. A DigiPen article reports hordes that can include several hundred enemies and describes systems for deciding where hordes are located and how they behave during day and night. A GamesBeat interview describes the horde as a flowing mass whose movement responds to environmental geometry and density.

What this supports:
- Horde behavior was treated as a dedicated technical system.
- Environmental flow and group behavior mattered.
- The system included world-level placement and time-of-day behavior.

What it does NOT establish:
- Exact CPU/GPU budgets.
- Exact per-agent AI architecture.
- Exact animation, rendering or threading implementation.
- That the same approach can run on a mobile web runtime.

Research the actual talks/interviews and separate disclosed details from speculation.

## 6. Memory and asset management

Memory exhaustion can cause crashes or severe stutter.

Study:
- Texture compression and mipmaps.
- Mesh reuse and instancing.
- Asset streaming.
- Resource disposal.
- Object pools for frequently created/destroyed entities.
- Avoiding per-frame allocations.
- Bounded caches.
- Releasing GPU resources when chunks unload.
- Avoiding duplicate copies of large geometry/material data.

Object pooling is not automatically beneficial: pools consume memory and add management complexity. Use them for measured allocation hotspots.

## 7. Frame-time stability and scheduling

Techniques to investigate:
- Fixed-step simulation with variable rendering.
- Frame budgets for generation and streaming.
- Work queues with priority.
- Staggered AI updates.
- Time slicing.
- Debouncing expensive rebuilds.
- Avoiding synchronous parsing or geometry generation in one large frame.
- Shader warm-up/caching where supported.
- Avoiding excessive React state updates inside animation loops.

Pocket-specific guide already documents an important pattern: high-frequency frame values should generally live in refs/direct render objects rather than triggering React state updates every frame. This must be checked against the current platform guide and implementation.

## 8. Adaptive quality

A scalable game should have quality tiers.

Possible controls:
- Render resolution.
- View distance.
- LOD thresholds.
- NPC active radius and count.
- Shadow quality/distance.
- Particle density.
- Foliage density.
- Reflection and post-processing quality.
- Update rates for distant simulation.

Adapt quality gradually and use hysteresis to avoid constant switching. Prefer reducing expensive low-value work before degrading core interaction or input response.

## 9. Lessons from older games

Older hardware encouraged techniques that remain conceptually useful:

- BSP trees and spatial partitioning to organize geometry and visibility.
- Potentially Visible Sets (PVS) and portal systems to avoid drawing unseen regions.
- Front-to-back rendering and overdraw reduction.
- Static/precomputed lighting and lightmaps.
- Sprite billboards and impostors for distant objects.
- Texture atlases and palette-efficient assets.
- Fog and controlled view distance to limit visible complexity.
- Fixed-function or simplified materials and fewer dynamic lights.
- Level design that controls sightlines and hides expensive transitions.

Do not copy an old technique just because it was fast historically. Modern GPUs, APIs and content pipelines change the trade-offs. Study the underlying principle and benchmark a modern adaptation.

## 10. Mobile-specific concerns

Mobile performance includes:
- Thermal throttling over long sessions.
- Battery and power consumption.
- Memory pressure and background app competition.
- GPU bandwidth and fill rate.
- Driver and device variation.
- Touch input latency.
- WebView/browser implementation differences.
- Device pixel ratio and render resolution.

A short desktop preview is not a mobile benchmark. Test sustained play on representative low-, mid- and high-tier devices whenever possible.

## 11. Pocket-specific validation gates

Before using a technique, classify it:

- **DOCUMENTED:** supported by current Pocket documentation.
- **VERIFIED IN TEST:** executed in a minimal Pocket test.
- **PROJECT-TESTED:** measured in the actual city prototype.
- **UNKNOWN:** not yet verified.

Do not assume native engine systems such as GPU instancing, workers, offscreen rendering, compute shaders, occlusion queries, advanced texture formats or asynchronous GPU upload are exposed or performant in Pocket.

The existing Pocket guide documents Three.js r187 and WebGL/WebGL2 experiments, but every advanced feature still needs an isolated compatibility and performance test.

## 12. Practical experiment ladder

1. Baseline: empty scene and simple geometry.
2. Draw-call test: many separate meshes versus merged/instanced variants, if supported.
3. LOD test: same scene with distance-based mesh simplification.
4. Visibility test: frustum and chunk culling.
5. Streaming test: incremental chunk construction under a fixed camera path.
6. Crowd test: 10, 50, 100, 250 agents with multiple simulation tiers.
7. Asset test: texture sizes, compression and memory behavior.
8. Lighting test: one directional light versus many local lights and shadow settings.
9. Long-session test: observe memory growth, frame-time spikes and thermal degradation.
10. Integrated city test: combine only techniques that demonstrated measurable benefit.

Each experiment should have a baseline, one changed variable, repeated runs, device/runtime details and a written conclusion.

## 13. Sources

- Android Developers, *CPU and GPU optimization tips*: https://developer.android.com/games/optimize/optimization-tips
- Unity, *Optimize your mobile game performance: Expert tips on graphics and assets*: https://unity.com/blog/games/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
- Unity/Arm, *Tackling profiling for mobile games*: https://unity.com/blog/games/tackling-profiling-for-mobile-games-with-unity-and-arm
- GamesBeat, *How Days Gone creators built the horde*: https://gamesbeat.com/how-days-gone-creators-built-the-horde-of-zombie-like-creatures-in-their-e3-demo/
- DigiPen, *With Days Gone, Three DigiPen Alumni Turn the Pacific Northwest into a Post-Apocalyptic Playground*: https://www.digipen.edu/showcase/news/three-digipen-alumni-turn-the-pacific-northwest-into-post-apocalyptic-playground-with-days-gone
- Weiss et al., *Position-based real-time simulation of large crowds*: https://www.sciencedirect.com/science/article/pii/S0097849318301699
- Game Developer, *Rendering the Great Outdoors: Fast Occlusion Culling for Outdoor Environments*: https://www.gamedeveloper.com/programming/rendering-the-great-outdoors-fast-occlusion-culling-for-outdoor-environments

## Open questions

- What is the actual CPU/GPU bottleneck profile of Pocket on target phones?
- What is the practical memory ceiling for a long-running 3D gizmo?
- Which Three.js/WebGL optimizations work in Pocket's WebView?
- Can chunk generation be time-sliced without visible hitches?
- Which LOD and culling strategies offer the best benefit/cost ratio for an urban environment?
- How many visible and simulated entities can be sustained on low-end hardware?
