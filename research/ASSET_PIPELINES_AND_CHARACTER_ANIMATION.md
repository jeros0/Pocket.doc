# Asset Pipelines, Character Animation & the “Decomp” Observation

**Status:** Research note / preliminary.  
**Evidence labels:** the game creator's workflow below is **REPORTED BY USER**, not independently verified. Technical distinctions are supported by the references at the end. Nothing in this note is **POCKET-TESTED**.

## 1. Observation that motivated this note

A creator reportedly showed a visually rich, fluid 3D shooter with detailed zombie characters and animation. In a comment, the creator said they used “Decomp” to obtain models and mentioned using multiple PNG files containing model data so that assets would not need to be imported one by one.

We do not have the original video, exact comment, software name/version, game title, engine, or project files. Therefore:

- **REPORTED:** the creator attributed part of the workflow to a tool/process called “Decomp” and to a multi-image asset workflow.
- **NOT VERIFIED:** which exact program “Decomp” refers to, whether it extracts models, whether the PNG statement was quoted accurately, and whether either technique contributed to the game's frame rate.
- **IMPORTANT:** a polished and fluid game is not evidence that decompilation itself improves runtime performance.

The term *decomp* is ambiguous. It can refer to decompilation (reconstructing readable code from compiled code), a particular community project, or an asset extraction/decompilation tool. These are related but different workflows. For example, the current decompdecomp project describes itself as an agent-assisted effort to reconstruct game code in C/C++ and match original compiled bytes; that is not, by itself, a general-purpose 3D character asset importer. See https://decomp.ndelic.com/ and https://github.com/n-delic/decompdecomp.

A different category of tool can inspect game archives and identify/extract models, textures, sounds and other assets. ValveResourceFormat, for example, documents decompiling Source 2 model resources into model/DMX data and related structures. This is format- and game-specific, not a universal “Decomp” button. See https://github.com/ValveResourceFormat/ValveResourceFormat.

## 2. PNGs versus 3D model data

A PNG is normally a 2D raster image. In a 3D asset pipeline, PNGs commonly contain:

- Base-color/albedo textures.
- UI images, sprites or sprite sheets.
- Texture atlases that pack multiple smaller images into one larger image.
- Masks or packed material maps, depending on the engine and shader.
- Normal-map-like image data, when encoded and interpreted by a compatible material pipeline.

A PNG does **not normally contain a complete 3D mesh, skeleton, skin weights, rig, or animation clips**. Those are generally stored in model/scene/animation formats or engine-specific binary resources. Common interchange formats include glTF/GLB, FBX and OBJ, although each format has different capabilities; OBJ, for example, is not a full skeletal-animation interchange format.

There are advanced exceptions in which image textures encode animation or vertex data (for example, vertex-animation textures), but this is a specialized technique and should not be assumed from the creator's brief comment.

### Likely interpretation of “many PNGs”

The creator may have been referring to a **texture atlas** or a set of texture maps associated with imported models. A texture atlas packs several images into one texture and lets multiple meshes address regions of that atlas through UV coordinates. This can reduce texture changes and, when material/batching conditions permit, draw-call overhead. It does not combine the underlying 3D meshes or automatically import a character's skeleton and animation.

Android's game-development documentation explains that shared textures and texture atlases can reduce texture assets and draw calls, particularly when the renderer can batch objects using the same texture/material:
https://developer.android.com/games/optimize/textures

Unity's Sprite Atlas documentation similarly describes combining several textures into one atlas to reduce batch breaks/draw calls:
https://docs.unity3d.com/es/current/Manual/class-SpriteAtlas.html

**Practical distinction:** atlas = image/texture organization; mesh = geometry; rig/skeleton = deformation structure; animation clip = motion data; importer/asset pipeline = process that brings these pieces into the engine.

## 3. What probably makes the zombie characters look convincing

The visible quality of a zombie is usually a combined result of several independent elements:

1. **Silhouette and proportions:** a readable body shape, asymmetry, posture and recognizable damage.
2. **Topology and deformation:** enough geometry in joints and deforming areas, with sensible edge flow.
3. **Skeleton and skin weights:** a rig whose bones and weights produce believable shoulder, elbow, spine, hip, knee, neck and jaw motion.
4. **Animation library:** idle, walk, run, stagger, attack, hit reactions, falls, recovery, turning and death states.
5. **Animation blending:** smooth transitions between locomotion, aiming/attacking, hit reactions and locomotion speed/direction.
6. **Procedural layers:** head/torso variation, look-at, additive flinches, foot placement or secondary motion, if supported and affordable.
7. **Materials and lighting:** skin, clothing, wounds, roughness, normal detail, lighting and shadows.
8. **Audio and timing:** impacts, breathing, vocalizations and animation timing reinforce the perceived weight of movement.

A high-polygon model alone does not create good animation. A detailed mesh with a weak rig or abrupt state transitions can look worse than a simpler character with excellent movement.

## 4. What probably makes a large 3D game remain fluid

The creator's visual result does not reveal their actual optimization architecture. The following are established optimization families to investigate, not claims about that creator's implementation:

- **LOD for skeletal characters:** use a detailed mesh nearby and simpler meshes/materials—and, where appropriate, simpler skeletons—at distance. Epic's documentation describes skeletal-mesh LODs as reducing triangles, skeleton complexity and sometimes material complexity:
  https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-skeletal-mesh-pipeline-in-unreal-engine
- **Visibility and distance culling:** do not render characters or details that cannot contribute meaningfully to the current view.
- **Animation LOD:** reduce update frequency or animation complexity for distant characters; use cheaper representations when the screen-space contribution is low.
- **Crowd tiers:** near enemies receive full gameplay/animation; mid-range enemies use simplified decisions; far groups may use cheaper collective or impostor representations. Rendering and AI simulation are separate costs.
- **Shared materials and atlases:** reduce unnecessary material/texture switches where batching is possible.
- **Instancing/batching where compatible:** useful for repeated static props and suitable repeated geometry; skinned characters often need a different strategy from static objects.
- **Culling and spatial partitioning:** organize enemies and props so whole groups can be skipped efficiently.
- **Profiling:** measure CPU frame time, GPU frame time, memory, draw calls, triangles, animation cost and long-session thermal behavior. Do not infer performance from a single screenshot or a short desktop demo.

Epic documents skeletal-mesh LODs as a way to use reduced geometry and potentially fewer bones for characters farther from the camera:
https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-lods-in-unreal-engine

The key lesson is that **asset acquisition, visual quality and runtime performance are separate stages**. Decompilation or extraction may make assets available; it does not automatically optimize them or make animation fluid.

## 5. Safe and useful asset workflow for our games

For our own projects, prefer this sequence:

1. **Source assets legitimately:** create them, commission them, use public-domain assets, or obtain packs with a license that explicitly permits the intended use.
2. **Inspect the license and provenance:** keep the source URL, author, license, attribution requirements and permitted commercial uses with the asset.
3. **Use an interchange format:** prefer a well-supported runtime format such as glTF/GLB when it preserves the needed mesh, materials, skeleton and animation data for the target engine. Verify actual importer support before standardizing.
4. **Validate the asset:** inspect scale, orientation, pivots, UVs, normals, material count, skeleton hierarchy, skin weights, animation clips and collision.
5. **Optimize offline:** remove hidden geometry, reduce material slots, create texture atlases where appropriate, generate LODs, compress textures using formats supported by the target runtime, and simplify distant animation.
6. **Package related data coherently:** keep a model and its required materials/textures/animations in a predictable manifest or asset bundle. Batch importing is an editor/pipeline convenience; it does not mean all data should be placed into PNG files.
7. **Test in the real runtime:** compare visual quality, loading time, memory and frame-time stability on target devices.

For assets extracted from commercial games, decompilation or extraction does not grant a license to reuse the original models, textures, sounds, code or animations. Use extraction only where you own the content or have permission and where the applicable terms and law allow the activity. For learning, prefer freely licensed sample projects and assets.

## 6. Relevance to Pocket / Three.js projects

This note is a research direction, not an instruction to import ripped assets or replace the procedural city.

Potentially transferable lessons:

- Build a repeatable asset pipeline instead of importing assets manually one at a time.
- Keep geometry, textures, materials, skeletons and animation clips as distinct but linked asset components.
- Use atlases to reduce texture/material switching when the rendering setup can benefit.
- Reuse skeletons and animation sets across compatible character variants where technically valid.
- Use distance- and screen-size-based LOD for characters and props.
- Separate full-fidelity near actors from simplified distant crowds.
- Profile the actual Pocket runtime before adopting any native-engine optimization claim.

Do not assume that Unity or Unreal features map directly to Pocket. Verify the current React/Three.js/WebGL runtime, asset loader, supported compression, animation system and device behavior with a small isolated test.

### Minimal future experiment

When a licensed character asset is available, create one controlled test scene:

- One fully rigged character with several animation clips.
- One lower-detail LOD using the same compatible rig (if possible).
- One atlas/material variant and one non-atlased baseline.
- A fixed camera path and repeatable actor counts (for example 1, 5, 10, 20).
- Record load time, memory where measurable, CPU/GPU frame time where available, draw calls, triangles, animation update cost and visual defects.
- Compare near, mid and far representations on a representative phone.

Change one variable at a time. Mark unavailable metrics as **UNKNOWN**, not zero.

## 7. Evidence status and conclusion

| Claim | Status |
|---|---|
| A creator reportedly used “Decomp” and PNG files in a successful 3D game workflow | **REPORTED BY USER; exact source/tool unknown** |
| Decompilation and asset extraction are distinct from runtime optimization | **DOCUMENTED / TECHNICAL DISTINCTION** |
| PNGs are commonly textures/atlases, not complete skeletal 3D models | **DOCUMENTED / GENERAL FORMAT PRACTICE** |
| Texture atlases can reduce texture switches and draw calls when batching conditions permit | **DOCUMENTED** |
| Skeletal LODs can reduce character rendering cost at distance | **DOCUMENTED** |
| The creator's game used LOD, atlases, crowd tiers or any specific optimization | **UNKNOWN** |
| Any of these techniques have been tested in Pocket | **NOT TESTED** |

**Conclusion:** the useful lesson is not “use Decomp and the game becomes smooth.” It is to build a professional asset pipeline: legally sourced models, clean rigs and animation clips, organized textures/atlases, LOD, visibility management, simplified distant simulation and measured profiling. The exact “Decomp” tool and the PNG statement remain unresolved until the original comment or video is available.

## 8. References

- decompdecomp — project description and supported decompilation workflow: https://decomp.ndelic.com/
- decompdecomp source repository: https://github.com/n-delic/decompdecomp
- ValveResourceFormat — Source 2 resource/model decompilation and format support: https://github.com/ValveResourceFormat/ValveResourceFormat
- Game Design Skills — overview of extracting models from games and limitations/licensing concerns (secondary source): https://gamedesignskills.com/game-art/rip-models-from-games/
- Android Developers — Textures and draw-call considerations: https://developer.android.com/games/optimize/textures
- Unity Manual — Sprite Atlas: https://docs.unity3d.com/es/current/Manual/class-SpriteAtlas.html
- Epic Games — FBX Skeletal Mesh Pipeline and skeletal LODs: https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-skeletal-mesh-pipeline-in-unreal-engine
- Epic Games — Skeletal Mesh LODs: https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-lods-in-unreal-engine
