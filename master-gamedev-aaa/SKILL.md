---
name: master-gamedev-aaa
description: Mandatory master AAA game engineering and graphics skill for ANY game request regardless of prompt length or phrasing (casual, short, minimal, 2D, 3D, browser, HTML5, Canvas, WebGL2, WebGPU, Three.js, Babylon.js, Phaser, PixiJS, React Three Fiber, or any-language/full-stack like Godot, Unity, Unreal, Bevy/Rust, Ebitengine/Go, Defold, LÖVE, pygame, Roblox, C++, C#, Python, Java, Lua). Always trigger whenever the user asks to create, build, make, design, code, upgrade, fix, or optimize any game, playable prototype, interactive world, simulation, or demo (even simple prompts like "make a car game" or "banao ek shooter"). Strictly enforces the Core 20 Priority Effects, all 10 AAA pillars, 1 to 2 working features per pillar, and 12+ total real techniques with zero skips and mandatory code-usage verification, plus bundles 490 unique specialist game-dev skills from 6 curated libraries across 12+ engines, disciplines, genres, studio workflows, and QA auditing.
---
# Master Gamedev AAA

A strict, non-negotiable game engineering skill that enforces AAA visual fidelity, physically based rendering, simulation depth, stable frame pacing, and **verified system usage** on **every single game prompt**, whether the prompt is detailed or just one short sentence.

It bundles **490 unique, deduplicated specialist game-development skills** merged from 6 repositories (`awesome-gamedev-agent-skills`, `Game-Dev-Agentic-Skills`, `GameStudio`, `agentic-gamedev-skills`, `awesome-agent-gamedev`, and `gamedev-skills`) into 12 indexed reference packs under `references/` for on-demand loading via `get_skill_resources`.

## When to Use

Always activate this skill whenever the user asks to:

- Create, make, build, code, or prototype ANY game (2D, 2.5D, or 3D) in any language or engine.
- Build an open-browser game (HTML5, Canvas, WebGL2, WebGPU, Three.js, Babylon.js, Phaser, PixiJS, React Three Fiber).
- Build a full-stack, desktop, mobile, or native game (Rust/Bevy, C++/Unreal, C#/Unity, Godot, Go/Ebitengine, Defold, LÖVE, Python/pygame, Roblox, Java, Lua).
- Upgrade, polish, refactor, audit, QA, or optimize an existing game, scene, shader, or interactive demo.
- Follow even short, minimal, or casual prompts (such as "make a racing game", "ek simple survival game banao", "shooter game code", "platformer").

## Unified Bundled Library (490 Unique Skills in 12 Packs)

Before implementing an engine-, genre-, discipline-, or QA-specific system, load the matching reference pack(s) with `get_skill_resources`:

| Reference Pack | Skills | Contents & Best For |
|---|---:|---|
| `references/00-router-and-resources.md` | 2 + docs | Master `router`, engine detection table, full routing table, custom-engine guide, and curated `awesome-agent-gamedev` resources |
| `references/01-disciplines-core.md` | 10 | AI behavior trees/utility AI, audio design, camera systems, dialogue, game AI, game feel, UI/UX, input, level design, save systems |
| `references/02-disciplines-graphics-tech.md` | 8 | Game visuals, asset creation, Blender assets (`blender-game-assets`), `game-designer`, shader programming, procedural gen, physics tuning, performance optimization |
| `references/03-genres-and-workflows.md` | 15 | 9 genres (`card-game`, `fps-shooter`, `platformer`, `puzzle`, `roguelike`, `rpg`, `survival-crafting`, `tower-defense`, `visual-novel`) + 6 workflows (`game-loop`, `prototype-fast`, `game-jam`, `game-docs`, `itch-publish`, `steam-publish`) |
| `references/04-web-engines-phaser-pixi.md` | 57 | Full Phaser & PixiJS skills (core, arcade physics, rendering, optimization, UI, VFX, patterns) |
| `references/05-web-engines-threejs-r3f.md` | 31 | Three.js, React Three Fiber (`r3f-*`), GLTF loading, materials/lighting, shaders, post-processing, and `web-game-playtest` |
| `references/06-engine-godot.md` | 117 | Complete Godot 4 skills (`godot-gdscript`, `godot-3d-essentials`, `godot-shaders`, `godot-gamedev`, `godot-physics`, animation, audio, multiplayer, testing, exports) |
| `references/07-engine-bevy.md` | 84 | Complete Bevy / Rust ECS skills (3D lighting/materials, world building, animation graphs, physics, combat, genres, profiling) |
| `references/08-engine-unity-unreal.md` | 15 | Unity (9: C#, physics, navmesh, animation, input, tilemap, ScriptableObjects, builds) & Unreal (6: C++, Blueprints, Niagara, Enhanced Input, BT, packaging) |
| `references/09-engines-other.md` | 12 | Ebitengine (Go), Defold, LÖVE, pygame, and Roblox (8: Luau, characters, DataStores, networking, physics, UI, simulator economy, Studio workflow) |
| `references/10-agentic-qa-and-design.md` | 37 | Adversarial validation, gameplay coverage audits, readability audits, invariants, semantic mutant testing, procedural audio, mini-game design & tuning |
| `references/11-gamestudio-studio-workflows.md` | 102 | Architecture decisions, ECS patterns, art bible, balance checks, battery/mobile optimization, bug triage, design/code review, sprint & team workflows, TypeScript game patterns |

**Precedence Rule**: Follow the specialist pack's engine APIs, best practices, and QA workflows while **strictly enforcing** every AAA pillar, Core 20 Priority Effect, and mandatory usage-verification gate below.

## Strict Non-Negotiable Enforcement Policy

Treat every rule and keyword in this skill as **mandatory** for every game prompt without exception:

1. **Zero-Skip Rule**: Even if the user writes a minimal or casual prompt without mentioning graphics or "AAA", NEVER skip any of the 10 pillars below and NEVER fall back to a flat, unlit, basic prototype.
2. **Per-Pillar Minimum**: Implement **at least 1 to 2 distinct, genuinely working features from EACH of the 10 pillars** (maximum unlimited as performance allows).
3. **Total Minimum Quota**: Implement **at least 12 distinct AAA features in total** across the game, counted strictly from the exact named keywords in the 10 pillars and Core 20 Priority Effects below.
4. **User Prompt Keyword Lock**: Extract EVERY explicit requirement and keyword from the user's prompt (genre, mechanics, theme, language, engine, controls, features) and implement **100% of them** alongside the 10 AAA pillars. Never drop, simplify, or quietly ignore a user keyword.
5. **No Fake Features**: Every claimed keyword must exist as real, executed code (active shaders, render passes, buffers, instanced draw calls, physics solvers, or uniforms). Zero dead comments, zero stubbed toggles, zero fake claims.
6. **Mandatory Usage Verification**: Do NOT just write helper functions or unused shader definitions. You MUST verify that every claimed system is **actively called and executed** inside the scene initialization, render pass, or game update loop and visibly/physically affects output at runtime.
7. **Honest Runtime Equivalents**: When a hardware-exclusive keyword (for example, hardware path tracing, native 16K photogrammetry scans, or full Unreal Nanite) cannot run directly in a lightweight browser tab, implement its genuine real-time graphics equivalent (for example, high-resolution procedural PBR maps with mipmapping, parallax occlusion mapping, live PMREM reflections, chunked LOD streaming, or half-res volumetric ray marching) and label it clearly in the final audit table.

## Core 20 Priority Effects (Always Prioritize First)

When selecting features for every game, prioritize and include as many of these 20 signature effects as the runtime frame budget allows (target all 20 for full 3D builds):

1. Photoscanned Assets (Photogrammetry Scanned Assets / high-detail scanned-style procedural PBR sets)
2. Clearcoat Flake Shader (automotive/metallic clearcoat with micro-flake normal perturbation)
3. Dynamic Reflections (live cubemap / PMREM / environment probe updates)
4. Parallax Occlusion Mapping (ray-marched height-offset UV shader)
5. Leaf Translucency (back-lit view-dependent subsurface leaf transmission)
6. Cascaded Shadow Maps (multi-frustum split directional shadows)
7. Ripple Simulation (dynamic interactive ring/heightfield ripples)
8. Volumetric Smoke (ray-marched / layered soft-depth animated smoke)
9. God Rays (crepuscular screen-space or volumetric light shafts)
10. Per-Object Motion Blur (velocity-buffer / object-motion streak blur)
11. Procedural Noise (FBM, Simplex/Perlin, Voronoi, Worley noise for textures/terrain/motion)
12. Normal Mapping (tangent-space normal perturbation)
13. Roughness Map (physically based micro-roughness variation)
14. Ambient Occlusion (baked AO maps + SSAO/GTAO crevice darkening)
15. Soft Directional Shadows (PCF / PCSS filtered soft edges)
16. Planar Reflection (mirrored camera / clipped render-target reflection plane)
17. Water Caustics (animated projected Voronoi/normal light patterns)
18. Fresnel Rim Light (view-angle Schlick rim glow on edges and silhouettes)
19. Emissive Bloom (thresholded HDR glow pass on emissive elements)
20. ACES Filmic Tone Mapping (HDR to display-referred filmic curve)

## The 10 AAA Pillars (Exact Keywords)

### 1. Assets and Textures
- Photogrammetry Scanned Assets, Nanite Virtualized Geometry, PBR Materials, 8K-16K Textures, High Poly Meshes, Normal Mapping, Roughness Maps, Metallic Maps, Height Maps, Parallax Occlusion Mapping, Tessellation Displacement, Clearcoat Flake Shader, Subsurface Scattering, Ambient Occlusion, Anisotropic Reflections, Micro Surface Imperfections, Procedural Textures

### 2. Lighting and Shadows
- Lumen Global Illumination, Hardware Ray Tracing, Path Tracing, Cascaded Shadow Maps, Virtual Shadow Maps, Soft Directional Shadows, Contact Shadows, Contact Hardening Shadows, Dynamic Light Propagation, Volumetric Lighting, God Rays, HDR Lighting, Indirect Lighting, Bounce Lighting, Emissive Lighting, Light Scattering

### 3. Reflections and Water
- Dynamic Reflections, Planar Reflections, Screen Space Reflections, Ray Traced Reflections, Water Caustics, FFT Ocean Simulation, Gerstner Waves, Dynamic Ripple Simulation, Water Refraction, Fresnel Water Shader, Shoreline Foam Simulation, Underwater Light Scattering, Wet Surface Shaders, Rain Puddle Reflections

### 4. Vegetation and Nature
- Leaf Translucency, Subsurface Leaf Scattering, Procedural Vegetation, Wind Driven Foliage, GPU Foliage Instancing, Dynamic Tree Bending, Interactive Grass Simulation, Procedural Forest Generation, Nanite Foliage, Realistic Bark Materials, Moss Shaders, Biome Generation

### 5. Volumetric and Particle Effects
- Volumetric Smoke, Volumetric Fog, Volumetric Clouds, GPU Particle Systems, Ray Marched Clouds, Atmospheric Scattering, Realistic Fire Simulation, Heat Distortion, Dust Particles, Ash Particles, Dynamic Weather, Lightning Simulation, Fluid Dynamics, Volumetric Light Shafts

### 6. Animation and Physics
- Per Object Motion, Procedural Noise Animation, Motion Matching, Inverse Kinematics, Full Body IK, Procedural Locomotion, Advanced Ragdoll Physics, Soft Body Simulation, Cloth Simulation, Hair Strand Simulation, Muscle Deformation, Destruction Physics, Dynamic Collision Response, Physically Based Animation

### 7. Advanced Rendering
- GPU Driven Rendering, Mesh Shaders, Virtual Texturing, Geometry Instancing, Level of Detail Optimization, Displacement Mapping, Procedural Terrain Generation, Signed Distance Fields, GPU Occlusion Culling, Real Time Mesh Deformation, Multi Resolution Rendering

### 8. Environment Simulation
- Dynamic Day Night Cycle, Realistic Rain Simulation, Dynamic Snow Accumulation, Mud Deformation, Footprint Interaction, Global Wind Simulation, Destructible Environments, Terrain Erosion, Environmental Physics, Real Time World Streaming, Interactive Environmental Objects

### 9. Post-Processing and Cinematic Effects
- ACES Filmic Tone Mapping, Emissive Bloom, HDR10 Rendering, Cinematic Depth of Field, Motion Blur, Lens Flare, Chromatic Aberration, Temporal Anti Aliasing, Adaptive Exposure, Cinematic Color Grading, Film Grain, Fresnel Rim Light, Realistic Exposure, High Dynamic Range Rendering

### 10. AAA Graphical Quality
- Photorealistic Rendering, Ultra Detailed Environments, Cinematic Visual Fidelity, Physically Accurate Materials, Realistic Light Transport, Advanced Global Illumination, Next Generation Graphics, Ultra Realistic Textures, Real Time Ray Tracing, High Fidelity Environmental Details, Stable Frame Pacing, GPU Optimized Rendering

## Mandatory Execution Workflow

1. **Parse User Prompt Keywords & Route**: List every explicit requirement, mechanic, theme, control, and tech keyword from the user's prompt. Load the matching bundled reference pack(s) from `references/` via `get_skill_resources`.
2. **Lock the 10-Pillar + Core 20 Matrix Before Coding**: Choose 1 to 2 exact named keywords from every single pillar (strictly >= 12 total), pulling first from the **Core 20 Priority Effects** above.
3. **Select Target Stack**: For open-browser games with no specified engine, build a self-contained HTML/Three.js (WebGL2/WebGPU) or React Three Fiber app using procedural textures, canvas-baked PBR maps, and custom GLSL/WGSL shaders so it works offline without broken external asset URLs.
4. **Architect Cleanly**: Separate fixed-timestep physics/simulation, procedural PBR material/asset generation, lighting/shadow/reflection pipeline, environment systems, post-processing stack, procedural audio feedback, and minimal clean HUD.
5. **Write Real Code Only**: Implement actual shaders, PBR maps, instanced meshes, dynamic uniforms, physics constraints, and post-processing passes actively wired into the render or update loop.
6. **Add Quality Scaling & Stability**: Include DPR capping (`Math.min(window.devicePixelRatio, 2)`), `deltaTime` clamping (`Math.min(dt, 0.05)`), fixed physics timestep, and a lightweight quality preset (`Low / Medium / High / Ultra`).
7. **Run Strict System-Usage Verification Gate (Hard Block)**: Audit every claimed feature in the actual source code (Defined, Wired/Called, Active by Default, All 10 Pillars + >= 12 Total, 100% Prompt Keywords & Zero Errors). Apply QA/audit techniques from `references/10-agentic-qa-and-design.md` when fixing or verifying mechanics.
8. **Present Proof**: Include a compact **Strict Compliance & Usage Audit** table (`Pillar | Exact Skill Keyword | Code Location / Call Site | Status (VERIFIED USED) | Runtime Note`) plus a short checklist confirming user keywords, Core 20 effects, and any bundled reference packs used.

## Gotchas

- Writing a shader/helper without calling or binding it to an active mesh/pass counts as `UNUSED` and FAILS the gate. Always trace from `init()` / `animate()` / `render()` to confirm execution.
- Never downgrade quality for a short prompt: "make a simple snake game" or "banao ek car game" still MUST hit all 10 pillars and 12+ exact AAA keywords with `VERIFIED USED` proof.
- Never lie about unavailable browser hardware APIs: implement real WebGL2/WebGPU equivalents and name both the exact keyword and its real-time technique honestly.
- Always keep post-processing tasteful so gameplay clarity and controls stay sharp.
- Keep procedural assets fully self-contained to avoid CORS failures or missing external textures.
