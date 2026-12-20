# Procedural Generation — Research Guide

**Status:** Initial research map  
**Scope:** General game-development techniques, not a specification of Pocket capabilities.

## 1. What procedural generation actually means

Procedural Content Generation (PCG) is the automatic or computer-assisted creation of game content. It can generate levels, landscapes, objects, rules, quests and other content. It does not necessarily mean infinite, random or runtime-only generation.

A useful distinction:

- **Random generation:** samples variation from a random process.
- **Deterministic generation:** the same seed and inputs reproduce the same output.
- **Rule-based generation:** output follows explicit design rules.
- **Constraint-based generation:** candidates must satisfy required relationships or limits.
- **Search-based generation:** candidate content is evaluated and improved against objectives.
- **Authored/procedural hybrid:** human-designed templates and rules are combined with algorithmic variation.
- **Adaptive generation:** content responds to player state, context or other changing inputs.

A mature system often combines several of these rather than relying on one algorithm.

## 2. Core families of techniques to study

### 2.1 Noise, fractals and field functions
Useful for terrain, elevation, climate-like fields, material variation and broad spatial patterns.

Topics:
- Value noise, gradient noise and simplex-style noise.
- Fractal Brownian motion (fBm), octave layering and domain warping.
- Ridged and billowy noise.
- Distance fields and signed distance fields.
- Cellular/Voronoi patterns.
- Filtering, sampling frequency and aliasing.

Questions:
- How do frequency, amplitude and octave count affect perceived naturalness?
- How can roads, rivers and building zones constrain or modify a noise-generated terrain?
- How do adjacent chunks sample the same continuous field without seams?
- When should noise be replaced by explicit structure?

Warning: noise creates variation, not design coherence by itself.

### 2.2 Grammar-based generation and shape grammars
A grammar describes how a structure can be expanded from rules.

Applications:
- Building massing and façades.
- Street furniture and architectural detail.
- Vegetation and branching structures.
- District-level urban patterns.

Study:
- Production rules.
- Hierarchical grammars.
- Shape grammars.
- L-systems.
- Stochastic grammars with controlled probabilities.
- Rule priorities and termination conditions.

A building generator could start with a building type, split a mass into floors and façade bays, then apply window, balcony, entrance and roof rules. Rules should be conditioned on building function, height, structural plausibility and district identity.

### 2.3 Constraint-based generation
Instead of asking only “what can be generated?”, ask “what must be true of the result?”

Possible city constraints:
- Buildings must fit inside parcels.
- Entrances must connect to accessible streets or paths.
- Road intersections must be topologically valid.
- Buildings must respect slope and setbacks.
- A building's floors, footprint and structural supports must be plausible.
- Vegetation must respect biome, moisture, altitude and available space.
- Land-use patterns should have sensible adjacency and access.

Investigate hard constraints, soft constraints, constraint propagation, constraint satisfaction problems and declarative solvers.

### 2.4 Search-based and evolutionary generation
Generate candidates, score them, then select or evolve better candidates.

Potential uses:
- District layouts.
- Road network quality.
- Building silhouettes.
- Procedural compositions.
- Balancing density, walkability and visual variety.

Study fitness functions, multi-objective optimization, novelty search, evolutionary algorithms and quality-diversity methods.

Important risk: an optimizer can exploit a weak score while producing poor human-facing results. Evaluation must include visual inspection and domain-specific constraints.

### 2.5 Modular and template-driven generation
Use a library of authored components combined by rules.

For buildings:
- Base modules, floors, corners, windows, doors, balconies, roofs, storefronts and façade materials.
- Compatibility metadata: dimensions, attachment points, style, structural role and permitted neighbors.
- Weighted selection constrained by building type and district.

This hybrid is often more controllable than generating every vertex from scratch. The library provides authored quality; the rules provide scale and variation.

### 2.6 Graph and network generation
Cities are not just meshes; they are networks.

Study:
- Road graphs and hierarchical street networks.
- Graph grammars.
- Minimum spanning trees and connectivity repair.
- Voronoi-based parcel subdivision.
- Space syntax and centrality measures.
- Procedural road growth and arterial/local hierarchy.
- Parcelization from road boundaries.

A visually attractive road pattern can still be functionally broken. Test connectivity, dead ends, intersection geometry and accessibility independently from rendering.

### 2.7 Agent-based and ecological generation
Agents or interacting systems create patterns through local rules.

Potential applications:
- Urban growth and land-use development.
- Traffic and pedestrian flows.
- Vegetation distribution.
- Wildlife populations and ecosystem-like relationships.
- Resource placement and settlement growth.

Study local rules, global emergent behavior, stability, feedback loops and simulation cost. Emergence is not automatically believable: it needs constraints and evaluation.

### 2.8 Procedural creatures and morphology
Creature generation requires more than random body-part selection.

Study:
- Parameterized body plans.
- Skeletal topology and rig generation.
- Joint limits and limb attachment.
- Proportion constraints.
- Locomotion compatibility.
- Habitat/environment conditioning.
- Animation retargeting and procedural gait.
- Shape descriptors and symmetry/asymmetry.
- Quality filters and invalid-candidate rejection.

The No Man's Sky creature pipeline has been described as using authored blueprints/templates plus algorithms that assemble features and determine skeletal structures. This is a useful hybrid-generation case, not evidence that unconstrained random assembly is sufficient.

A coherence system should validate relationships such as:
- Body mass versus limb thickness.
- Limb length versus body scale.
- Foot size versus locomotion type.
- Fin morphology versus aquatic movement.
- Neck/head mass versus support.
- Joint arrangement versus reachable poses.

Use parameter relationships, constraint ranges and motion tests rather than independent random sliders.

## 3. Coherence: the difference between variety and believable variety

The early procedural creature examples remembered by players illustrate a central failure mode: components can be individually valid but mutually incompatible.

Build a hierarchy of validation:

1. **Syntactic validity:** all required components exist and connect.
2. **Geometric validity:** no impossible intersections, gaps or degenerate geometry.
3. **Structural plausibility:** proportions and support relationships make sense.
4. **Functional plausibility:** the creature/building/road can perform its intended role.
5. **Contextual plausibility:** the result fits its climate, district, terrain or ecosystem.
6. **Aesthetic quality:** the result is visually readable and has a deliberate identity.
7. **Gameplay quality:** the result supports the intended experience.

Useful techniques:
- Conditional parameter distributions rather than independent random values.
- Constraint graphs.
- Rule-based compatibility tables.
- Template families and archetypes.
- Candidate rejection and regeneration.
- Fitness scoring and human review.
- Context-aware parameter fields.
- Controlled novelty: vary within a coherent design space.

## 4. Multi-scale generation

Generate at several levels of abstraction:

- World/region: geography, climate and broad urban structure.
- District: density, land use and architectural identity.
- Block: parcel layout and street frontage.
- Parcel: building footprint and access.
- Building: massing, floors and structural organization.
- Façade: bays, openings and materials.
- Detail: props, signs, damage and decoration.

A higher level should constrain lower levels. Do not let each building generator independently decide everything.

## 5. Determinism and reproducibility

A procedural world must be reproducible.

Recommended principles:
- Derive independent seeds from stable world, region, chunk and object identifiers.
- Separate structural randomness from cosmetic randomness.
- Avoid dependence on generation order.
- Version generation algorithms and parameters.
- Persist player modifications separately from generated defaults.
- Define how old saves behave when generation rules change.

A global seed alone is insufficient if one random call changes the sequence for every later object. Prefer stable sub-seeds per domain or entity.

## 6. Quality evaluation

A generator should be tested as a system, not judged from one attractive screenshot.

Measure:
- Valid output rate.
- Duplicate/repetition rate.
- Distribution of sizes and types.
- Connectivity and accessibility.
- Constraint violations.
- Chunk seam errors.
- Visual diversity.
- Performance and memory cost.
- Human-rated coherence.
- Gameplay usefulness.

Maintain a gallery of fixed seeds and regression scenes. Every algorithm change should be tested against the same seeds.

## 7. No Man's Sky — initial case study

Primary GDC sessions:
- “Continuous World Generation in No Man's Sky” — Innes McKendrick, GDC 2017. The session description identifies a pipeline from voxel-based world generation through polygonization, texturing, population and simulation, with seamless real-time transitions.
- “Building Worlds Using Math(s)” — Sean Murray, GDC 2017. Focuses on mathematical generation of varied, plausible terrain and the challenges of testing vast generated worlds.

Secondary developer reporting describes a blueprint/template approach for non-terrain assets such as animals and ships, with algorithms assembling components and determining skeletal structures.

Research questions:
- Which rules constrain terrain, biome and asset relationships?
- How is the world represented at different scales?
- How is generation scheduled during traversal?
- How are generated assets validated?
- How are seed stability and updates handled?
- Which parts are authored, generated offline or generated at runtime?

Do not assume the game's exact internal implementation beyond what sources explicitly disclose.

## 8. Academic starting points

- Shaker, Togelius and Nelson, *Procedural Content Generation in Games* (2016): broad reference covering search-based, constructive, fractal/noise, grammar-based, constraint-based, terrain, dungeon and narrative generation.
- *A Survey on the Procedural Generation of Virtual Worlds* (2017): survey of virtual-world generation approaches, including terrain, vegetation and creatures.
- Further work should map newer research on quality-diversity, learned generative models, constraint solvers, urban procedural modeling and evaluation.

## 9. Experiments for the Procedural City Engine

Prioritize small, isolated experiments:

1. Terrain field continuity across chunk borders.
2. Road graph generation with connectivity validation.
3. Parcel subdivision from irregular blocks.
4. Grammar-generated façade with structural constraints.
5. Building archetypes conditioned on district type.
6. Vegetation conditioned on slope and environmental fields.
7. Seed stability under generation-order changes.
8. Fixed-seed visual regression gallery.
9. Generation-time and memory profiling by chunk.
10. Candidate scoring for coherence and repetition.

Each experiment must record device/runtime, seed, parameters, output, timing, memory if measurable, failures and conclusion.

## 10. Sources

- Springer, *Procedural Content Generation in Games*: https://link.springer.com/book/10.1007/978-3-319-42716-4
- GDC, *Continuous World Generation in No Man's Sky*: https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-Noby
- GDC, *Building Worlds Using Math(s)*: https://www.gdcvault.com/play/1024514/Building-Worlds-Using
- Game Developer, *Video: How continuous world generation works in No Man's Sky*: https://www.gamedeveloper.com/programming/video-how-continuous-world-generation-works-in-i-no-man-s-sky-i-
- GamesBeat, *Unraveling the mysteries of No Man's Sky's 18 quintillion planets*: https://gamesbeat.com/unraveling-the-mysteries-of-no-mans-skys-18-quintillion-planets/
- MDPI, *A Survey on the Procedural Generation of Virtual Worlds*: https://www.mdpi.com/2414-4088/1/4/27

## Open questions

- Which generation stages should be offline, cached or runtime?
- How should urban design constraints be represented?
- What metrics best predict whether a generated district feels hand-designed?
- How can we detect visual repetition at city scale?
- How should generation algorithms evolve without invalidating saved worlds?
- Which procedural techniques are feasible in Pocket's actual execution and rendering environment?
