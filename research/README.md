# Procedural Worlds & Performance Engineering

Research area for the study, evaluation and practical adaptation of procedural-generation and high-performance game-development techniques.

This research area is intentionally separate from **Pocket, Explained..md**:
- `Pocket, Explained..md` documents the capabilities, constraints and observed behavior of the Pocket platform.
- This directory documents general game-development knowledge, published research, case studies, hypotheses and experiments that may inform games built on Pocket or elsewhere.

It is also separate from ACP documentation. Do not merge or modify ACP material from this research area.

## Documents

- [Procedural Generation](PROCEDURAL_GENERATION.md) — methods for generating coherent, varied, controllable worlds and assets.
- [Performance Engineering](PERFORMANCE_ENGINEERING.md) — rendering, simulation, memory, streaming, mobile constraints and profiling.
- [Asset Pipelines & Character Animation](ASSET_PIPELINES_AND_CHARACTER_ANIMATION.md) — model/texture/rig/animation formats, atlases, LOD, extraction/decompilation distinctions, legal provenance and performance lessons.
- [Case Studies & Research Sources](CASE_STUDIES.md) — documented lessons from games, academic research and engine/platform guidance.

## Evidence labels

Every important claim should be classified:

- **DOCUMENTED** — supported by a primary source, technical paper, official documentation or developer presentation.
- **REPORTED** — stated by a developer/interview but not independently verified here.
- **INFERENCE** — reasoned interpretation of available evidence.
- **HYPOTHESIS** — a possible approach that still needs investigation.
- **POCKET-TESTED** — implemented and tested in the Pocket environment; include device/editor/runtime details.
- **NOT TESTED** — not yet validated in our target environment.

Never convert an inference or hypothesis into a confirmed Pocket capability.

## Research method

For each technique, record:
1. Problem it addresses.
2. Core idea and algorithmic family.
3. Data structures and computational costs.
4. Visual or gameplay trade-offs.
5. Failure modes and edge cases.
6. Hardware/platform assumptions.
7. Examples of shipped games or published research.
8. Whether it is relevant to procedural city generation.
9. Whether it can plausibly be adapted to Pocket.
10. A minimal experiment that could validate it.

Prefer primary sources: GDC talks, developer interviews, official engine/platform documentation, peer-reviewed papers and source code where available. Secondary articles may help locate primary material but should be labelled accordingly.

## Relationship to the Procedural City Engine

This research informs every subsystem: world generation, roads, blocks, buildings, vegetation, crowds, traffic, streaming, rendering, atmosphere and persistence.

Do not treat a technique as selected for implementation merely because it appears in this knowledge base. Adoption requires a project-specific trade-off analysis and, where possible, a small benchmark.

## Initial research status

This is a first-pass map, not an exhaustive survey. The next research passes should deepen each topic, compare alternatives and create reproducible experiments.
