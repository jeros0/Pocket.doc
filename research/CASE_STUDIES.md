# Case Studies & Research Sources

This file records what is actually disclosed by sources, what can reasonably be inferred and what still requires deeper investigation. It is not a claim that we know the proprietary internals of the games listed.

## 1. No Man's Sky — continuous procedural worlds

### Primary source: GDC 2017
**Talk:** *Continuous World Generation in No Man's Sky* — Innes McKendrick, Hello Games.

The GDC session description identifies a technical pipeline from voxel-based world generation through polygonization and texturing to population and simulation. It focuses on supporting continuous real-time transitions across a vast world.

**DOCUMENTED:** the talk's stated subject and pipeline scope.

**Research implications:**
- Procedural generation is a pipeline, not a single random function.
- Geometry creation, surface representation, population and simulation must coordinate.
- Seamless traversal requires runtime support around generation, not just a large seed space.

### Primary source: GDC 2017
**Talk:** *Building Worlds Using Math(s)* — Sean Murray, Hello Games.

The session description focuses on mathematical techniques for generating varied terrain and the challenge of creating and testing vast worlds with a small team.

**DOCUMENTED:** the talk's stated focus.

### Secondary reporting: creature and asset blueprints
GamesBeat reporting describes a blueprint/template approach for assets such as animals and ships, with algorithms assembling features and determining skeletal structures.

**REPORTED:** template-driven assembly and procedural variation.

**INFERENCE:** a hybrid of authored archetypes and algorithmic composition can produce much more controllable results than independent random body-part selection.

**Not established here:** the full creature algorithm, exact validation rules, or the precise evolution of every creature-generation revision.

## 2. Days Gone — large horde behavior

### Developer/academic reporting
A DigiPen article reports that Days Gone's hordes can include several hundred enemies and describes open-world systems for locating hordes and determining their behavior across day/night conditions.

A GamesBeat interview describes the horde as a moving flow influenced by the environment and density.

**DOCUMENTED/REPORTED:** large hordes, dedicated horde technology and world-level behavior systems are described by sources.

**INFERENCE:** perceived crowd scale can come from coordinating group behavior and environment-aware movement, not simply running every entity as a fully independent high-cost AI.

**Unknown:** exact per-agent simulation frequency, animation architecture, GPU use, memory budgets and low-level optimizations. Do not invent these details.

## 3. Academic crowd simulation

A 2019 *Computers & Graphics* paper describes a position-based method for real-time crowd simulation at the scale of roughly one hundred thousand agents, using planning velocities, local collision handling and collective behavior approximations.

**DOCUMENTED:** a research result under its paper's experimental conditions.

**Important distinction:** this is not proof that one hundred thousand fully animated, individually intelligent game characters can be rendered on a phone. Simulation, rendering, animation and gameplay AI are separate costs.

## 4. Mobile rendering guidance

Android Developers recommends profiling CPU/GPU bottlenecks and describes optimization areas including geometry complexity, LOD, draw-call reduction, culling, precision and render-pass management.

Unity's mobile graphics guidance discusses batching, GPU instancing, texture atlases, LOD and occlusion culling.

**INFERENCE:** the city should be designed around visibility, repetition, screen-space importance and resource budgets from the beginning.

**Pocket gate:** native engine recommendations are not automatically Pocket features. Validate each candidate in the actual WebGL/Three.js environment.

## 5. Older engines and visibility

Historical game-engine literature describes BSP trees, portals and potentially visible sets as ways to organize world geometry and avoid processing regions that cannot be seen. These techniques were especially valuable when hardware budgets were tight.

**Transferable principle:** organize the world so the renderer can reject large groups of work cheaply.

**Caution:** a modern open city has different visibility patterns from a tightly partitioned indoor level. BSP/portal techniques may be inappropriate or excessive for some city regions.

## 6. Research links

### Procedural generation
- GDC — Continuous World Generation in No Man's Sky: https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-Noby
- GDC — Building Worlds Using Math(s): https://www.gdcvault.com/play/1024514/Building-Worlds-Using
- Springer — Procedural Content Generation in Games: https://link.springer.com/book/10.1007/978-3-319-42716-4
- MDPI — A Survey on the Procedural Generation of Virtual Worlds: https://www.mdpi.com/2414-4088/1/4/27
- GamesBeat — No Man's Sky asset blueprints: https://gamesbeat.com/unraveling-the-mysteries-of-no-mans-skys-18-quintillion-planets/

### Performance and crowds
- Android Developers — CPU and GPU optimization tips: https://developer.android.com/games/optimize/optimization-tips
- Unity — Mobile graphics and assets: https://unity.com/blog/games/optimize-your-mobile-game-performance-expert-tips-on-graphics-and-assets
- Unity/Arm — Mobile profiling: https://unity.com/blog/games/tackling-profiling-for-mobile-games-with-unity-and-arm
- DigiPen — Days Gone open-world hordes: https://www.digipen.edu/showcase/news/three-digipen-alumni-turn-the-pacific-northwest-into-post-apocalyptic-playground-with-days-gone
- GamesBeat — Days Gone horde technology: https://gamesbeat.com/how-days-gone-creators-built-the-horde-of-zombie-like-creatures-in-their-e3-demo/
- Weiss et al. — Position-based real-time simulation of large crowds: https://www.sciencedirect.com/science/article/pii/S0097849318301699

## 7. Next research targets

- Procedural urban modeling and street-network generation.
- Constraint-based architecture and façade grammars.
- Quality-diversity and novelty search.
- Procedural vegetation and ecological distribution.
- Large-world streaming and asynchronous asset pipelines.
- GPU-driven rendering and crowd animation.
- Data-oriented design, entity-component systems and cache locality.
- Mobile thermal behavior and sustained performance.
- Procedural animation and locomotion validation.
- Runtime generation versus offline baking/caching.
