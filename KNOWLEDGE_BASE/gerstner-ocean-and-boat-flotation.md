# Gerstner Ocean — Waves, Surface Shading and Synchronized Boat Flotation

## Status and provenance

- **Classification:** established real-time graphics/physics technique, with a concrete implementation recipe supplied for study.
- **Evidence status:** the underlying methods (Gerstner waves, spectral wave superposition, Fresnel reflection, microfacet/GGX highlights, fixed-step buoyancy sampling) are established techniques. The exact nine-wave parameters, radial mesh dimensions, lighting values and texture sizes below are a **specific recipe**, not universal defaults.
- **Validation status:** this document records the supplied design. It does not claim that this exact implementation has been independently executed, profiled or validated on Pocket Games or on a target mobile device.
- **Primary principle:** the rendered ocean and the boat's buoyancy must evaluate the same time-dependent wave function. This keeps visible water and physical response coherent.

## 1. What the technique does

A convincing real-time ocean can be built by superimposing several directional Gerstner waves. Each wave contributes displacement to the water surface. A GPU vertex shader evaluates the combined spectrum to move the mesh, while a matching CPU function evaluates the same spectrum at selected points for buoyancy.

The result combines:

1. Large-scale swell and smaller wind-driven waves.
2. A deforming water mesh.
3. View-dependent reflection and specular response.
4. Procedural surface detail, foam and wake.
5. A boat whose heave, pitch and roll respond to the same waves displayed on screen.

This is not a prerecorded boat animation. It is a coupled visual/physical approximation.

## 2. Gerstner wave spectrum

A wave entry can store:

`[amplitude, wavelength, direction, phase, steepness]`

For each wave:

- Wavelength determines spatial scale.
- Direction determines travel orientation.
- Phase offsets the wave at the chosen time origin.
- Amplitude controls vertical displacement.
- Steepness controls horizontal displacement and crest sharpness.
- Wave number: `k = 2π / wavelength`.
- Deep-water angular frequency: `ω = sqrt(gk)`, with `g ≈ 9.81 m/s²`.

A directional phase can be expressed conceptually as:

`θ = k · (direction · position) - ωt + phase`

A Gerstner component displaces a point both vertically and horizontally. Summing multiple components produces a richer ocean than a single sine wave. The exact coordinate/sign convention must be kept identical in the GPU and CPU implementations.

### Example nine-wave spectrum supplied for this study

| # | Amplitude | Wavelength (m) | Direction (rad) | Phase | Steepness |
|---:|---:|---:|---:|---:|---:|
| 1 | 0.295 | 35.70 | -0.91 | 1.72 | 0.111 |
| 2 | 0.193 | 23.20 | -0.54 | 4.34 | 0.102 |
| 3 | 0.121 | 14.60 | -1.27 | 0.40 | 0.099 |
| 4 | 0.096 | 11.90 | 0.43 | 5.21 | 0.086 |
| 5 | 0.066 | 7.10 | -0.62 | 2.25 | 0.087 |
| 6 | 0.052 | 5.33 | -1.57 | 4.78 | 0.087 |
| 7 | 0.032 | 3.70 | 0.17 | 1.25 | 0.077 |
| 8 | 0.027 | 2.48 | -1.01 | 3.17 | 0.070 |
| 9 | 0.011 | 1.54 | -0.47 | 4.85 | 0.057 |

A secondary modulation per wave, described by `(mx, mz, mw, mp)`, can vary the component envelope using `0.87 + 0.13 cos(m)`. Treat this as an artistic modulation layer, not a required part of Gerstner theory.

## 3. Radial water mesh

The supplied `patch()` design uses a circular fan-like mesh:

- 160 angular segments × 80 radial rings, plus a center vertex.
- The first 40 rings use 0.10 m spacing near the vessel.
- Outer rings expand exponentially to a maximum radius of approximately 3,400 m.
- Alternating angular bias of 0.21 helps avoid obvious radial alignment.

This concentrates geometry near the boat, where wave curvature and interaction details matter most, while covering a broad visible horizon with fewer vertices.

**Implementation considerations:**
- Recenter or reposition the patch around the camera/boat as it travels.
- Use consistent world coordinates/time when evaluating waves so recentering does not make the ocean jump.
- Inspect ring transitions, triangle density, horizon silhouette and aliasing.
- The stated dimensions are a starting configuration, not a mobile performance guarantee.

## 4. Water shader pipeline

### Vertex stage

A function such as `spectrumGLSL` evaluates all wave components and outputs:

- Displaced position / water height.
- Surface gradient or equivalent derivative data.
- World-space position for shading.

The gradient supports reconstruction of a surface normal in the fragment stage.

### Fragment stage

The supplied design combines:

- Normal derived from the wave gradient.
- Fine procedural normal detail from a 128×128 texture.
- 42 directional bands / veils suggesting wind patterns.
- Reflected sky.
- Fresnel reflection.
- GGX microfacet specular highlights.
- Crest-sensitive color and foam.
- Distance haze.

The supplied Fresnel approximation is:

`F = 0.02037 + 0.97963 × (1 - μ)^5`

where `μ = clamp(dot(N, V), 0.007, 1)`.

The GGX highlight uses the distribution term `D`, geometry terms `Gv` and `Gl`, and a Fresnel term. The example roughness varies approximately from 0.068 to 0.032, with an additional alpha-dependent adjustment. These values are artistic tuning values; verify energy behavior and visual stability in the actual renderer.

The deep-water color blends dark blue with upward-scattered light (`upwell`), influenced by crest shape and wind direction.

Distance haze:

`haze = min(0.77, 1 - exp(-range × 0.000118))`

The shader's exact normal conventions, color space and tone mapping must agree with the renderer configuration.

## 5. Foam, splashes and wake

The supplied design separates foam into several effects:

- Crest foam generated from wave/crest information in the water shader.
- Foam bands along the hull.
- Propeller-originated wake patches.
- 48 splash particles.
- A 96×96 procedural wake atlas with noise and Voronoi/cellular bubble patterns.

Wake patches are spawned near the hull and propeller, expand over time and fade out. Their vertical placement samples the same wave function so the wake does not appear detached from the ocean.

For performance, use bounded particle counts, pooling or reuse, and lifetime-based fading. Avoid unbounded particle creation.

## 6. Reflected sky and lighting

The supplied setup uses two sky images combined into a 2048×512 equirectangular atlas. The sky supplies both visible atmosphere and the environment reflected by the ocean and used to illuminate the boat.

Example lighting values from the supplied recipe:

- Sun direction: `(0.51, 0.24, -0.826)`.
- Warm directional sun: `0xffe6c7`, intensity 2.58.
- Soft shadow map: 512×512, PCF soft filtering.
- Cool hemisphere light: sky `0xc3ddf8`, ground `0x364e57`.
- Secondary blue directional fill: `0xa0c2e3`, intensity 0.23.
- ACES filmic tone mapping, exposure 1.06.
- sRGB output.
- Environment intensity 0.57.
- Clear color `0x5b819d`.
- Dark vignette strongest near image edges and upper region.

These are scene-specific artistic settings. They should be calibrated against the actual renderer's light units, color management and exposure rather than copied blindly.

## 7. Synchronized boat flotation

This is the most important architectural feature.

The boat samples the same `waveHeight(position, time)` function used by the shader. Four hull sample points are used:

1. Bow, port.
2. Bow, starboard.
3. Stern, port.
4. Stern, starboard.

At each physics step, the four water heights provide an approximation of:

- Heave: vertical movement.
- Pitch: bow-up / bow-down rotation.
- Roll: port / starboard tilt.

A spring-damper response smooths the boat's motion and can model impact response. The supplied fixed physics step is `H = 1/120 s`.

### Synchronization requirements

- Keep wave parameters, phase, time scale, coordinate space and direction conventions identical in GLSL and JavaScript.
- Do not implement a visually similar but mathematically different CPU wave function.
- Use a fixed-step accumulator for physics when frame rate varies.
- Interpolate rendered boat transforms between physics states if needed.
- Ensure hull sample positions are transformed into the same world coordinate system used by the wave function.
- Test stability at low and variable frame rates.

A mismatch between CPU and GPU time or coordinates causes visible floating/penetration, even if each implementation looks correct in isolation.

## 8. Suggested implementation architecture

- `waves[]`: shared canonical wave parameter data.
- `spectrumGLSL`: GPU implementation generated from or kept strictly synchronized with canonical parameters.
- `waveHeight`: CPU implementation of the same spectrum.
- `patch()`: radial mesh construction.
- `makeTexture()`: procedural fine water detail.
- `wakeAtlas()`: procedural foam/bubble texture.
- `createWake()`: hull wake and splash lifecycle.
- `createSky()` / `loadSkyAtlas()`: sky and environment setup.
- `flotation()`: four-point buoyancy sampling.
- `createMotion()`: fixed-step vessel dynamics.

Prefer one source of truth for wave parameters. If shader source must be generated separately, add tests comparing CPU and GPU sample values at known positions/times where readback is practical.

## 9. Performance and mobile adaptation

This technique can be visually expensive if every feature is enabled at full quality. Prioritize the core coherence first, then add detail selectively.

Recommended validation order:

1. CPU/GPU wave agreement with a small wave count.
2. Water mesh density and horizon stability.
3. Boat four-point flotation.
4. Surface normals and Fresnel.
5. Sky reflection and tone mapping.
6. Foam and wake.
7. Procedural micro-detail.
8. Shadows, haze and optional visual extras.

Potential quality controls:
- Reduce wave components for distant/low-quality modes.
- Reduce radial mesh segments and update frequency where acceptable.
- Use lower-resolution procedural textures.
- Limit splash count and wake patch lifetime.
- Disable or simplify dynamic shadows on weaker devices.
- Use cheaper reflection approximations if full environment reflection is too costly.
- Keep physics fixed-step but avoid unnecessary CPU evaluation of the full spectrum for many objects.

Measure frame time, memory, GPU load where available, and thermal behavior on the actual target device. Do not assume desktop performance translates to mobile.

## 10. Common pitfalls

- GPU and CPU wave functions use different parameters or phase conventions.
- Boat samples local coordinates while shader evaluates world coordinates.
- Physics time and shader time drift apart.
- Excessive steepness creates loops or self-intersections.
- Too many short waves create noisy, unstable highlights.
- A coarse radial mesh causes faceted silhouettes or insufficient local deformation.
- Reflection and tone mapping produce washed-out or overly metallic water.
- Wake particles accumulate or allocate continuously.
- Large world coordinates reduce floating-point precision; consider camera-relative or origin-rebased coordinates while preserving stable wave phase.

## 11. Reuse across projects

This is a reusable graphics/simulation technique, not a feature exclusive to a single game.

Potential applications:
- Boat and ship simulators.
- Open-world oceans.
- Coastal environments.
- Water exploration scenes.
- Stylized or realistic lakes and seas, with spectrum parameters adjusted to scale.

Pocket-specific compatibility, shader support, performance and implementation details must be documented separately in `POCKET_KNOWLEDGE/` after actual testing.

## 12. Summary

The defining idea is a multi-scale Gerstner wave spectrum rendered on the GPU and sampled by the CPU for physically coherent buoyancy. Sky reflection, Fresnel, GGX, foam, wake and atmospheric haze turn the geometric water surface into a convincing ocean.

**Do not treat the example's exact numbers as universal defaults. Preserve them as a reproducible reference preset and profile before adopting them in production.**
