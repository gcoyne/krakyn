# Request for Proposal (RFP): Krakyn 3D Game Engine & Editor

> **Status:** Draft Ready for Issuing Organization Finalization (placeholders marked `[TBD]`)

---

## Document Control

| Field | Value |
| :--- | :--- |
| **Document ID** | `KRAKYN-RFP-001` |
| **Version** | `1.0` |
| **Project Name** | **Krakyn** — Open-Source Rust 3D Game Engine & Editor |
| **Issuing Organization** | `[TBD: Organization Legal Name]` |
| **RFP Coordinator / Contact** | `[TBD: Name, Title, Email]` |
| **Issue Date** | `[TBD: YYYY-MM-DD]` |
| **Intent to Bid Deadline** | `[TBD: YYYY-MM-DD]` |
| **Vendor Q&A Deadline** | `[TBD: YYYY-MM-DD]` |
| **Proposal Submission Deadline** | `[TBD: YYYY-MM-DD HH:MM TZ]` |
| **Target Contract Award** | `[TBD: YYYY-MM-DD]` |
| **Target Budget Range** | `[TBD: Currency & Total / Phase 1 Budget Ceiling]` |
| **Output License** | Dual-licensed **MIT OR Apache-2.0** (Fully Open-Source) |
| **Companion Documents** | [`VENDOR_RESPONSE_TEMPLATE.md`](./VENDOR_RESPONSE_TEMPLATE.md), [`EVALUATION_RUBRIC.md`](./EVALUATION_RUBRIC.md) |

---

## Table of Contents

1. [Executive Summary & Project Vision](#1-executive-summary--project-vision)
2. [Issuing Organization & Procurement Schedule](#2-issuing-organization--procurement-schedule)
3. [Architectural Principles & Non-Negotiable Constraints](#3-architectural-principles--non-negotiable-constraints)
4. [Target Platforms, Priority Order & Scalability Tiers](#4-target-platforms-priority-order--scalability-tiers)
5. [Engine Core — Functional & Technical Requirements](#5-engine-core--functional--technical-requirements)
6. [Krakyn 3D Editor — Functional & Technical Requirements](#6-krakyn-3d-editor--functional--technical-requirements)
7. [Non-Functional Requirements, Performance Budgets & QA](#7-non-functional-requirements-performance-budgets--qa)
8. [Phased Delivery Roadmap & Acceptance Criteria](#8-phased-delivery-roadmap--acceptance-criteria)
9. [Commercial, IP, Open-Source Licensing & Governance](#9-commercial-ip-open-source-licensing--governance)
10. [Proposal Instructions & Evaluation Overview](#10-proposal-instructions--evaluation-overview)

---

## 1. Executive Summary & Project Vision

### 1.1 Purpose
`[TBD: Issuing Organization]` invites qualified software engineering agencies and specialized game-technology consultancies to submit proposals for the architecture, engineering, testing, and delivery of **Krakyn**—a next-generation, open-source **3D Game Engine and Visual Editor** written in **Rust**.

### 1.2 Vision & Strategic Objectives
Krakyn is conceived to bridge the gap between modern, memory-safe systems programming and high-end AAA real-time 3D production. Today, studios building photorealistic, large-scale 3D games must choose between legacy C++ engines burdened by decades of technical debt and restrictive licensing, or nascent Rust engines that lack AAA rendering capabilities, world-streaming infrastructure, and production-ready editor tooling.

Krakyn will deliver:
- **AAA Photorealistic Rendering:** Hardware-accelerated ray tracing, real-time global illumination (GI), GPU-driven virtualized meshlet geometry, physically based materials, and scalable render paths spanning high-end desktop/console hardware down to portable and mobile devices.
- **Hybrid Rust-Native Architecture:** Built in Rust using a pragmatic hybrid model that pairs proven, permissively licensed Rust ecosystem crates with purpose-built custom systems where AAA performance, determinism, or graphics control demand it.
- **Linux-First, Multi-Platform Reach:** First-class Linux and Windows desktop development and runtime support, with clean-room platform abstractions engineered from day one for PlayStation, Xbox, Nintendo Switch, and Mobile targets.
- **Fast Native Rust Iteration:** Gameplay modules written directly in Rust with rapid incremental compilation and live hot-reloading (`dylib` / stable ABI boundary) inside a responsive **Play-in-Editor (PIE)** workflow.
- **True Open-Source Freedom:** Dual-licensed under **MIT / Apache-2.0** with strict license hygiene and clean architectural isolation for NDA-restricted console SDKs.

### 1.3 Engagement Model
This RFP seeks a development partner to execute a **phased roadmap** (Discovery → Phase 1 MVP → Phase 2 Beta → Phase 3 v1.0 Production). Vendors must propose a complete technical architecture, milestone-driven execution plan, staffing profile, and phased pricing structure.

---

## 2. Issuing Organization & Procurement Schedule

### 2.1 About the Issuing Organization
`[TBD: Provide 1–2 paragraphs describing the issuing organization, strategic goals for Krakyn, internal engineering/product stakeholders who will collaborate with the vendor, and long-term maintenance plans.]`

### 2.2 Procurement Timeline

| Milestone | Target Date | Notes |
| :--- | :--- | :--- |
| RFP Release | `[TBD: Date]` | Public or invited agency distribution |
| Notice of Intent to Bid | `[TBD: Date]` | Email confirmation to RFP Coordinator |
| Written Questions Deadline | `[TBD: Date]` | All vendor questions submitted in writing |
| Consolidated Q&A Addendum Issued | `[TBD: Date]` | Anonymized answers shared with all bidders |
| **Proposal Submission Deadline** | `[TBD: Date & Time]` | Completed response package due |
| Shortlist Notification | `[TBD: Date]` | Top 2–4 agencies invited to technical deep-dive |
| Technical Deep-Dive & Architecture Reviews | `[TBD: Date Range]` | Live sessions with proposed lead architects |
| Vendor Selection & Contract Negotiation | `[TBD: Date Range]` | Final SOW, MSA, and Phase 0/1 kickoff |
| **Project Kickoff (Phase 0)** | `[TBD: Date]` | Architecture RFCs and spike launch |

### 2.3 Communications & Confidentiality
- All communications regarding this RFP must be directed exclusively to `[TBD: RFP Coordinator Email]`.
- Any proprietary vendor methodologies included in proposals should be clearly marked *"Confidential"*. Note that all resulting Krakyn deliverables will be published as open-source software under MIT / Apache-2.0 unless explicitly designated as private NDA platform adapters.

---

## 3. Architectural Principles & Non-Negotiable Constraints

Vendors must design and commit to the following foundational principles:

1. **Hybrid Custom Rust Architecture:**
   - Core engine and editor must be implemented in idiomatic, modern **Rust** (stable toolchain preferred; any nightly feature usage must be explicitly justified and isolated behind feature flags).
   - **Pragmatic Build-vs-Adopt:** Leverage battle-tested, permissively licensed Rust crates where appropriate (e.g., standalone ECS/reflection foundations such as `bevy_ecs` or custom equivalents, physics, math, windowing, asset parsing, profiling, UI widgets) while writing custom subsystems where AAA performance, memory control, or feature depth requires it. Adopting standalone ecosystem crates is welcomed provided Krakyn retains clean architectural ownership and is not coupled to another monolithic engine's release cycle or opinionated runtime. Proposals must include an explicit **Crate & Dependency Selection Matrix**.
2. **Safety, Concurrency & Data-Oriented Design:**
   - Safe Rust by default. Every `unsafe` block must be minimized, encapsulated inside safe abstractions, documented with `// SAFETY:` invariants, and verified via Miri/sanitizers where applicable.
   - Lock-free / wait-free job parallelism and cache-coherent memory layouts (ECS archetypes/SoA, arena/slab allocators, GPU ring buffers) designed to saturate 8–32+ core CPUs.
3. **Strict Open-Source License Hygiene (MIT OR Apache-2.0):**
   - All core engine, editor, shader, tooling, and sample source code produced under this contract must be dual-licensed `MIT OR Apache-2.0`. Non-code sample/showcase art and audio assets should be licensed under **CC0-1.0** or **CC-BY-4.0**.
   - Third-party code dependencies must be compatible with `MIT OR Apache-2.0` (e.g., `MIT`, `Apache-2.0`, `BSD-2/3-Clause`, `Zlib`, `ISC`, `Unicode-3.0`, `BSL-1.0`). All copyleft licenses (`GPL`, `AGPL`, `LGPL`, and file-level copyleft `MPL-2.0`) and proprietary SDK binaries are prohibited in the core workspace. Automated enforcement via a strict `cargo-deny` allowlist and SBOM generation is mandatory.
4. **Console NDA & Proprietary SDK Clean-Room Isolation:**
   - Because Krakyn is open-source, proprietary console SDKs (Xbox GDK, PlayStation SDK, Nintendo SDK) and closed-source commercial SDKs (e.g., NVIDIA DLSS, Intel XeSS, FMOD, Wwise) **must never** contaminate the open-source repository.
   - The engine must define clean, trait-based Platform Abstraction Layers (PAL), Rendering Hardware Interfaces (RHI), and plugin boundaries so private, NDA-protected, or proprietary backend crates can be developed, linked, and distributed separately out-of-tree without modifying core open-source crates.
5. **Fast Iteration, Dual Build Modes & Modular Compilation:**
   - Workspace crates must be cleanly layered to minimize rebuild cascades and enable parallel compilation.
   - Gameplay development must use native Rust with fast incremental rebuilds and live **hot-reloading** (`dylib` / sound ABI boundary) inside desktop Editor/PIE sessions without losing scene state, while cleanly compiling to **statically linked** binaries for shipping desktop, console, and mobile builds.
6. **VCS-Friendly & Deterministic Data Formats:**
   - Source scenes, prefabs, materials, and project manifests must use deterministic, diff-friendly, human-readable serialization formats (e.g., RON, TOML, or structured YAML/JSON) suitable for Git/Perforce workflows, while runtime builds consume cooked binary formats optimized for zero-copy deserialization and async streaming.

---

## 4. Target Platforms, Priority Order & Scalability Tiers

Krakyn targets broad cross-platform reach with a **strict engineering priority order**:

> **Platform Priority:** `Linux` > `Windows` > `Xbox Series X|S & PlayStation 5` > `Nintendo Switch (and successor)` > `Mobile (Android / iOS)`

### 4.1 Platform Matrix

| Priority | Tier | Platform | Role | Graphics / OS Requirements |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Tier 1 (Primary)** | **Linux** (`x86_64`, `aarch64`) | Primary Editor Host & Game Runtime | Vulkan 1.3+ (RT extensions), native **Wayland** & X11 support, `io_uring`/async I/O, PipeWire/ALSA audio |
| **2** | **Tier 1 (Primary)** | **Windows 10/11** (`x86_64`) | Editor Host & Game Runtime | Vulkan 1.3+ mandatory baseline for Linux/Windows parity; DirectX 12 (DXR, SM 6.6+, DirectStorage-ready I/O) explicitly recommended or staged for Xbox alignment (vendors must specify & price DX12 timing), WASAPI audio |
| **3** | **Tier 2 (Current-Gen Consoles)** | **Xbox Series X\|S & PlayStation 5** | Game Runtime (Private NDA HALs) | Clean-room RHI/PAL interfaces ready for DX12/GDK (Xbox) & GNM/AGC (PS5), console memory budgets, certification-ready save/user/gamepad abstractions |
| **4** | **Tier 3 (Portable Console)** | **Nintendo Switch** (and next-gen Nintendo hardware) | Game Runtime (Private NDA HAL) | Low-overhead Vulkan/NVN-compatible scalable render tier, strict RAM/VRAM budgeting, ARM64 optimization |
| **5** | **Tier 3 (Mobile)** | **Android & iOS** | Game Runtime | Vulkan 1.1+/1.3 (Android) & Metal (iOS) scalable mobile render path, touch/gamepad input, thermal & battery throttling awareness |
| **Optional** | **Secondary Desktop** | **macOS** (Apple Silicon) | Optional Editor / Dev Portability | Metal / MoltenVK / `wgpu` compatibility if cleanly supported by vendor's RHI proposal without compromising Tier 1 AAA features |

### 4.2 Rendering Scalability Tiers
Vendors must architect the renderer around explicit, data-driven **Quality & Scalability Profiles**:
- **AAA / Ultra Tier (Linux, Windows, PS5, Xbox Series X):** Hardware Ray Tracing (GI, reflections, shadows), GPU-driven meshlets, virtual shadow maps, full volumetrics, temporal upscaling.
- **High / Performance Tier (Mid-range PC, Xbox Series S, Steam Deck / Linux handhelds):** Hybrid/software GI (probes/SDF/screen-space), traditional + meshlet LODs, shadow cascades, reduced volumetric steps.
- **Portable / Mobile Tier (Nintendo Switch, Android, iOS):** Clustered forward+ or lightweight deferred path, baked/probe lighting fallback, ASTC texture streaming, aggressively bounded shader complexity and draw-call budgets.

---

## 5. Engine Core — Functional & Technical Requirements

Vendors must address every subsystem below in their proposal, clearly indicating which components are built custom vs. integrated via Rust crates or clean bindings, and mapping deliverables across Phases 1–3.

### 5.1 Core Runtime, ECS & Task Scheduler
- **Entity Component System (ECS):** High-throughput, data-oriented ECS supporting parallel query iteration, change detection, entity hierarchies, sparse & dense storage, archetype/table efficiency, and deterministic system ordering.
- **Job System:** Multi-threaded work-stealing task graph supporting priority lanes (render, physics, audio, background streaming/IO) with low synchronization overhead and zero main-thread stalls during asset streaming.
- **Reflection & Serialization:** Runtime type reflection system supporting Editor inspection, Undo/Redo deltas, Prefab overrides, network replication metadata, and schema versioning/migration.
- **Memory Management:** Custom arena/pool/frame allocators with per-subsystem memory tagging, budget enforcement, and leak detection.

### 5.2 Rendering Hardware Interface (RHI) & AAA Renderer
> **Open Architectural Decision:** The Issuing Organization intentionally leaves the low-level RHI choice **open to vendor proposal** (e.g., a custom Rust RHI built on `ash`/Vulkan + `windows-rs`/DX12 + clean console HALs, OR `wgpu` extended with native RT/mesh-shader/console backends). Vendors **must** provide a rigorous trade-off analysis justifying how their chosen RHI satisfies **Linux-first Vulkan 1.3+, AAA Hardware Ray Tracing, Mesh Shaders, Bindless Resources, and Console NDA Isolation** without hitting abstraction ceilings.

Required rendering capabilities:
- **Render Graph (Frame Graph):** Declarative pass graph with automatic resource lifetime aliasing, transient VRAM allocation, async compute queue scheduling, and automatic pipeline barrier/layout transitions.
- **GPU-Driven Pipeline & Virtualized Geometry:** Bindless resource descriptors, GPU frustum/Hi-Z occlusion culling, indirect multi-draw, and **meshlet / virtualized geometry streaming** (Nanite-class geometric scalability or progressive meshlet LOD clusters).
- **Physically Based Rendering (PBR):** Energy-conserving metallic-roughness workflow, clearcoat, subsurface scattering, sheen, anisotropy, transmission/refraction, decals, and unified shader compilation pipeline (e.g., Slang / WGSL / SPIR-V with cross-compilation).
- **Real-Time Global Illumination (GI) & Baked Fallback:** Real-time multi-bounce diffuse & specular GI solution (e.g., hardware RTGI, DDGI probe cascades, or hybrid voxel/SDF + RTGI) scalable across hardware tiers, plus a baked probe / lightmap generation path (including UV2 unwrapping or offline irradiance probe baking) to support the Portable/Mobile tier fallback in Section 4.2.
- **Hardware Ray Tracing:** BVH (BLAS/TLAS) management integrated with ECS/streaming; support for ray-traced shadows, reflections, ambient occlusion, GI, and a ground-truth path-traced reference viewport mode.
- **Shadows, Lighting & Atmosphere:** Virtual Shadow Maps (VSM) or high-res CSM with PCSS, clustered/tiled deferred + forward+ transparency, physically based sky/atmosphere, volumetric fog, and volumetric clouds.
- **Post-Processing & Upscaling:** HDR pipeline with ACES/AgX tone mapping, physically based camera exposure, bloom, depth of field, motion blur, screen-space effects, in-tree **TAAU** and **AMD FSR** (MIT), and clean out-of-tree plugin trait hooks for proprietary temporal upscalers (**NVIDIA DLSS**, **Intel XeSS**) keeping closed-source SDKs/binaries strictly outside the core repository.

### 5.3 Open-World Streaming, Terrain & Foliage
- **Large World Precision:** 64-bit world coordinates (`f64`) with camera-relative `f32` rendering transforms to eliminate floating-point jitter across multi-kilometer worlds.
- **World Partition & Async Streaming:** Spatial grid / cell-based streaming driven by streaming sources (player cameras, cinematics, server regions) with non-blocking background deserialization and GPU upload budgets.
- **Hierarchical LOD (HLOD):** Automated HLOD proxy mesh/impostor generation and seamless distance transitions.
- **Terrain & Procedural Foliage:** GPU-accelerated heightmap/voxel-extensible terrain with multi-layer splatting/virtual texturing, hole cutting (caves/tunnels), and massive GPU-instanced foliage with wind vertex animation and LOD/impostor billboards.

### 5.4 Asset Pipeline & Content Cooking
- **Standard Format Importers:** Production-grade import support for **glTF 2.0**, **OpenUSD**, and **FBX** (meshes, hierarchies, PBR materials, skeletons, animations, lights, cameras), plus image formats (PNG, EXR, HDR, TGA, KTX2) and audio formats (WAV, OGG, FLAC).
  - *License & Build Isolation:* FBX import must use an MIT/Apache-2.0-compatible clean-room parser (e.g., `ufbx`) rather than the proprietary Autodesk FBX SDK. OpenUSD integration (Apache-2.0, C++) must be isolated behind an optional Cargo feature flag or out-of-process importer/cooker binary so day-to-day Rust contributors are not forced to build the full C++ USD stack.
- **Asset Database & Dependency Graph:** Stable UUID-based asset references (resilient to file moves/renames), content-addressed incremental build cache, and automated re-import on source file modification.
- **Optimization & Cooking:** Automated meshlet building, vertex cache optimization, LOD generation, GPU texture block compression (**BC1–BC7**, **ASTC**, **KTX2/BasisU**), shader pre-compilation/PSO caching, and platform-specific pak/archive bundling.

### 5.5 Native Rust Gameplay Modules & Hot-Reloading
- **Rust-First Gameplay Architecture:** Game projects compile as modular Rust crates interacting with Krakyn via clean, idiomatic engine APIs, supporting **dual build targets**: dynamic library (`dylib`) hot-reloading for desktop Editor/PIE iteration and **static linking** for shipping desktop, console, and mobile builds.
- **Fast Hot-Reloading:** Support live reloading of compiled gameplay dynamic libraries (`dylib`) via a sound, production-ready ABI boundary (e.g., explicit `#[repr(C)]` C-ABI / `abi_stable` + reflection-backed state serialization) so gameplay systems, component logic, and parameters update inside a running Editor/PIE session without restarting.
- **State Preservation & Safety:** Graceful teardown/rehydration of gameplay resources, clear error reporting on failed rebuilds (reverting to last known good module), and compile-time architecture keeping incremental gameplay rebuilds fast (target `< 3 seconds` on reference hardware).

### 5.6 Physics & Destruction
- **Core Simulation:** Rigid-body dynamics, continuous collision detection (CCD), broadphase/narrowphase spatial queries (raycasts, shape casts, overlaps), constraints/joints, ragdolls, and vehicle primitives.
- **Advanced Dynamics:** Swept kinematic character controllers (slopes, steps, moving platforms), soft bodies / cloth simulation, and real-time fracture / destruction support (pre-fractured or runtime Voronoi/convex chunking with sleeping/pooling).
- **Determinism & Crate Strategy:** Support fixed-timestep deterministic stepping (**same-platform/same-build determinism** required as baseline for local replays, QA, and single-platform rollback; vendors should explicitly note the cost/architecture trade-offs if **cross-platform/cross-architecture determinism** across x86_64 and ARM64 is desired). Vendors should evaluate and recommend a Rust-native solution (e.g., **Rapier** extended for AAA scale) vs. high-performance bindings (e.g., **Jolt Physics** via clean MIT-compatible Rust bindings).

### 5.7 Skeletal Animation System
- **Skinning & Morphing:** GPU compute dual-quaternion / linear-blend skinning and blend-shape / morph-target evaluation.
- **Animation Graphs:** Hierarchical state machines, 1D/2D blend spaces, additive/layered blending, bone masks, root motion extraction, and animation events/notifies.
- **Inverse Kinematics & Retargeting:** Analytical two-bone IK, FABRIK/CCDIK chains, look-at constraints, foot-locking on uneven terrain, and cross-skeleton animation retargeting.
- **Compression:** Runtime curve/quaternion compression (e.g., ACL-class or custom curve quantization) to keep memory footprint low across large crowds.

### 5.8 Spatial 3D Audio & Acoustics
- **Native Rust Spatial Audio Engine:** Low-latency lock-free audio mixer thread, 3D panning & HRTF spatialization, distance attenuation curves, Doppler, real-time DSP bus graph, dynamic occlusion/obstruction raycasts, and acoustic reverb zones.
- **Middleware Readiness:** Clean audio backend trait allowing studios to swap in or integrate **FMOD** or **Wwise** via optional external plugin crates without altering gameplay APIs.

### 5.9 Multiplayer Networking & State Replication
- **Topology & Transport:** Authoritative client-server architecture (supporting dedicated headless Linux servers and listen-servers) over reliable/unreliable UDP and/or QUIC transport abstractions.
- **ECS State Replication:** Reflection-driven component serialization, delta compression, bit-packing, bandwidth throttling, and spatial interest management / relevancy graphs scaled for large open worlds.
- **Latency Mitigation:** Client-side prediction, server reconciliation/rollback hooks, entity snapshot interpolation, and server-side lag compensation for hit detection.

### 5.10 AI & Navigation
- **NavMesh Pipeline:** Automated NavMesh generation from world geometry with **tiled/chunked streaming** compatible with World Partition, plus dynamic runtime NavMesh carving/rebuilding for destructibles and moving obstacles.
- **Pathfinding & Crowds:** Fast A* / hierarchical pathfinding, off-mesh links (jumps, ladders, doors), and local crowd avoidance (RVO/ORCA-class steering).
- **Decision Architecture:** Modular, data-driven AI execution hooks (Behavior Trees and/or State Trees / Utility AI) integrated cleanly with the ECS and debug visualizers.

### 5.11 Cinematics & Real-Time Sequencer
- **Sequencer Runtime & Data Model:** Multi-track keyframed timelines controlling cameras, entity transforms, skeletal animations, blend shapes, material parameters, lighting, audio cues, and gameplay events.
- **Physical Camera System:** Real-world lens presets, focal length, sensor size, aperture/DoF, camera rails/cranes, and smooth blend transitions between gameplay and cinematic cameras.
- **Offline Capture:** Deterministic fixed-delta high-resolution frame-by-frame export (EXR/PNG sequence) for trailers and marketing renders.

### 5.12 Input System, Runtime In-Game UI (HUD) & GPU VFX
- **Unified Input Abstraction:** Action/axis mapping, runtime rebinding, multi-device hot-plugging (keyboard, mouse, modern gamepads, touch on mobile), and trait hooks for platform haptics/rumble.
- **Runtime In-Game UI / HUD:** Lightweight, GPU-rendered runtime UI layer decoupled from the Editor UI framework, supporting responsive layout, DPI scaling, internationalized text shaping/font rendering (UTF-8/CJK/RTL-ready), and gamepad/keyboard focus navigation.
- **GPU VFX & Particle Foundation:** Compute-driven GPU particle system supporting emitter graphs/parameters, sprites/ribbons/mesh particles, basic depth-buffer or physics collision, and LOD culling suitable for AAA environmental effects, destruction debris, and weather.

---

## 6. Krakyn 3D Editor — Functional & Technical Requirements

The Krakyn Editor must be a native, responsive, high-DPI desktop application running natively on **Linux (Wayland/X11)** and **Windows**, built on the same core Rust rendering engine to ensure **WYSIWYG visual fidelity**.

### 6.1 Core Editor Workspace, Viewport & Play-in-Editor (PIE)
- **Dockable Workspace & UX:** Flexible multi-panel docking layout, multi-monitor tear-off windows, dark/light theme support, keyboard shortcut customization, and saved layout presets.
- **3D Interactive Viewport:** Real-time AAA viewport with PBR lit, unlit, wireframe, clay, normal, roughness, GI probe, meshlet cluster, and collision visualization modes; 3D transform gizmos (translate/rotate/scale in local/world space), grid/vertex/surface snapping, marquee/pixel-exact picking, and fly/orbit camera controls.
- **Scene Hierarchy, Inspector & Prefabs:** Performant hierarchy tree supporting 100k+ entities (virtualized scrolling, search/filtering, layers/folders); reflection-driven Property Inspector with custom widgets; **Nested Prefabs** with non-destructive property overrides, revert, and apply-to-base workflows.
- **Transactional Undo/Redo:** Full command-history stack covering scene edits, asset properties, material graph changes, and terrain strokes.
- **Asset Browser & Build/Export Pipeline:** Integrated searchable Asset Browser (thumbnails, drag-and-drop into viewport/inspector, dependency inspection, re-import triggers) and a Project Build & Export workflow packaging cooked assets and runtime binaries for target platforms.
- **Play-in-Editor (PIE) & Live Hot-Reload:** Instantaneous Play/Pause/Step/Eject simulation directly inside the editor viewport (or detached window), with live Rust gameplay module hot-reloading and real-time property tweaking.

### 6.2 Node-Based Material & Shader Graph Editor
- Visual directed-acyclic node graph editor for authoring PBR surfaces, post-process effects, decals, and custom shaders.
- Support for sub-graphs/material functions, parameter promotion (material instances), live preview viewport (sphere, cube, custom mesh, HDRI lighting swap), real-time compilation feedback/diagnostics, and raw shader code expression nodes.
- Clean compilation to the engine's unified shader IR with automatic permutation deduplication and disk caching.

### 6.3 Real-Time Profiler & Render-Graph Debugger
- **CPU & GPU Frame Profiler:** Live frame-time timeline, per-system ECS execution breakdown, GPU pass timings (timestamp queries), draw-call / triangle / meshlet / ray-dispatch counters, and seamless integration with **Tracy** (or equivalent external capture) alongside built-in editor panels.
- **Memory & Asset Budgets:** Real-time RAM and VRAM allocator breakdown by subsystem, streaming pool residency gauges, and texture/mesh memory hotspot sorting.
- **Render-Graph Debugger:** Interactive visual graph of the current frame's render passes, resource dependencies, barriers, transient allocations, and live inspection of intermediate G-buffer / shadow / GI / depth render targets.

### 6.4 World Partition, Terrain & Foliage Authoring Tools
- **World Partition Grid View:** 2D minimap / 3D cell visualizer allowing designers to load/unload regions, inspect streaming budgets, configure streaming layers, and trigger background HLOD bakes.
- **Terrain Sculpting & Painting:** Interactive brush suite (raise, lower, smooth, flatten, noise, erosion stamps, material layer weight painting, hole painting) with real-time GPU feedback and undo support.
- **Foliage & Environment Scattering:** Density-based foliage brush painting, slope/altitude/layer mask filtering, procedural scatter volumes, and live instanced performance previews.

### 6.5 Editor Extensibility & Ecosystem Foundations
- Clean **Rust Editor Plugin API** allowing studios and open-source contributors to register custom viewport overlays, gizmos, inspector drawers, dockable panels, asset importers, and menu actions.
- Architectural readiness for auxiliary/Phase-2+ editor modules (dedicated Animation State Machine Graph UI, Sequencer Timeline UI, and Git/Perforce VCS locking integrations). Vendors must explicitly state which auxiliary authoring views are included in their Phase 2/3 proposal vs. scoped as optional add-ons—and if visual UIs for Animation Graphs or Sequencer are deferred, specify the data-driven authoring workflow used to build them for the Phase 3 showcase demo.

---

## 7. Non-Functional Requirements, Performance Budgets & QA

### 7.1 Target Performance Benchmarks (Reference Hardware)
Vendors must design toward verifiable benchmark targets. Exact reference hardware and benchmark scene parameters will be finalized in Phase 0, using the following indicative planning baseline for proposal sizing: **RTX 4070 / RX 7800 XT class GPU, 8-core desktop CPU, 32 GB RAM, NVMe SSD (Linux & Windows)**, running a **4×4 km open-world test scene** with `>= 20M` source triangles (meshlet-streamed), `>= 50` active skinned characters, `100k+` world entities, dynamic time-of-day GI/shadows, and a bounded `<= 8 GB` VRAM residency budget:

| Metric | Target Benchmark |
| :--- | :--- |
| **AAA Runtime Frame Rate** | `>= 60 FPS` (16.6 ms frame budget) at `1440p` native / `4K` upscaled in an open-world reference scene with PBR, real-time GI, shadows, and skeletal characters |
| **Frame Pacing / Streaming Hitching** | `99th percentile` frame time within `<= 22 ms` during active world-partition cell streaming (zero multi-frame pipeline compilation stalls via PSO pre-warming) |
| **Editor Responsiveness** | Editor UI rendered at `>= 60 FPS` continuously; scene load for medium test level `< 3 seconds` |
| **Incremental Gameplay Rebuild + Hot-Reload** | `< 3 seconds` rebuild + `< 500 ms` live reload in PIE on reference Linux workstation |
| **Automated Visual Regression** | Deterministic headless GPU golden-image comparison suite in CI catching rendering regressions across PRs |
| **Memory & Stability** | Zero detectable memory/VRAM leaks over 4-hour soak test; deterministic crash dump & backtrace capture |

### 7.2 Code Quality, Tooling & CI/CD
- **Continuous Integration:** Automated GitHub Actions (or self-hosted Linux/Windows GPU runner) pipelines running `cargo check`, `cargo test`, `cargo clippy --deny warnings`, `cargo fmt --check`, `cargo-deny` (license & security advisories), doc-tests, and headless rendering benchmarks.
- **Documentation:** Comprehensive `rustdoc` API documentation for all public crates, Architecture Decision Records (ADRs / RFCs), an **mdBook** User & Developer Manual, Contributor Guide (`CONTRIBUTING.md`), and Console HAL Porting Guide.
- **Security & Supply Chain:** Reproducible builds (`Cargo.lock`), automated SBOM generation (CycloneDX/SPDX), and zero vendored opaque binaries in the core repo.

---

## 8. Phased Delivery Roadmap & Acceptance Criteria

Proposals must be structured around the following phased roadmap. Durations below are indicative planning baselines; vendors should confirm or refine durations with rationale.

### Phase 0: Discovery, Architecture RFCs & Technical Spikes *(Indicative: 4–6 Weeks)*
- **Key Deliverables:**
  - Formal **Architecture RFC Pack**: RHI trade-off & selection (`ash`/DX12 vs `wgpu`+extensions), ECS & Job System design, Shader IR pipeline, Asset/Cooking pipeline, Console NDA clean-room HAL specification, Native Rust Hot-Reload ABI design, and Crate/License Dependency Matrix.
  - Reference hardware & automated benchmark harness specification.
  - Working technical proof-of-concept spikes validating (a) Linux Wayland/Vulkan + Windows viewport rendering and (b) Rust `dylib` hot-reload prototype.
- **Exit Gate (Go / No-Go & Re-Baseline):** Architecture sign-off by `[TBD: Issuing Organization]` technical stakeholders. Phase 0 is structured as a standalone fixed-fee engagement with an explicit **unilateral Go / No-Go off-ramp** (no obligation to proceed to Phase 1) and an opportunity to confirm final Phases 1–3 pricing and acceptance benchmarks against the approved RFCs.

### Phase 1: MVP / Vertical Slice *(Indicative: 4–6 Months)*
- **Key Deliverables:**
  - Core Engine: Workspace structure, ECS, multi-threaded job scheduler, reflection/serialization, RHI (Linux Vulkan 1.3+ & Windows Vulkan/DX12), Render Graph, PBR renderer with shadows & HDR post-processing, basic asset pipeline (`glTF 2.0` + texture/mesh cooking), rigid-body physics integration, basic skeletal animation, and native Rust hot-reloadable gameplay modules.
  - Core Editor: Dockable Linux/Windows editor, interactive 3D viewport with gizmos, Scene Hierarchy, Inspector, Prefabs, Undo/Redo, and Play-in-Editor (PIE).
  - Basic CPU/GPU frame stats overlay and CI/CD pipeline (`clippy`, `cargo-deny`, automated builds).
- **Exit Gate:** Live interactive vertical slice running natively on both Linux and Windows demonstrating hot-reloaded Rust gameplay, PBR scene authoring in the Editor, and passing CI gates.

### Phase 2: Beta / AAA Rendering, Open-World & Full Subsystems *(Indicative: 6–9 Months)*
- **Key Deliverables:**
  - AAA Rendering: Hardware Ray Tracing (BVH, RT shadows/reflections/AO), real-time Global Illumination, GPU-driven meshlets/virtualized geometry, Virtual Shadow Maps, volumetric atmosphere/fog, and upscaling hooks (FSR/XeSS/DLSS/TAAU).
  - Open World: 64-bit coordinates, World Partition async streaming, HLOD pipeline, terrain & foliage systems.
  - Full Engine Subsystems: OpenUSD & FBX importers, advanced physics (soft bodies/cloth, character controllers, destruction), full animation system (blend trees, IK, retargeting), spatial 3D audio (+ FMOD/Wwise trait hooks), multiplayer networking & ECS replication, AI NavMesh/crowds/behavior hooks, and Cinematics/Sequencer runtime.
  - Advanced Editor Tools: Node-based Material & Shader Graph editor, full Real-Time Profiler & Render-Graph Debugger, World Partition/Terrain/Foliage sculpting tools, and documented Editor Plugin API.
  - Console Readiness: Complete clean-room PAL/RHI HAL interfaces verified via mock/stub out-of-tree console backend crate and console memory-budget simulation mode.
- **Exit Gate:** Feature-complete Beta open-world test scene meeting preliminary 60 FPS desktop benchmark targets, verified headless multiplayer server soak test, and full subsystem integration test pass.

### Phase 3: v1.0 Production Hardening, Scalability & Public Open-Source Release *(Indicative: 4–6 Months)*
- **Key Deliverables:**
  - Scalability & Tier 3 Readiness: Optimized Portable/Mobile render tier (Nintendo Switch / Android / iOS render paths and memory budgets validated on reference ARM64/mobile hardware).
  - Performance Hardening: Full optimization pass hitting all Section 7.1 KPIs, PSO pre-warming, zero-leak 4-hour soak validation, and automated visual regression suite.
  - Showcase Demo Project: Open-source AAA reference 3D game/scene built entirely with Krakyn (demonstrating open-world streaming, RT/GI, physics, animation, audio, networking, AI, VFX, HUD, and cinematics). `[TBD: Specify whether Issuing Organization supplies/funds third-party CC0/CC-BY-4.0 AAA art & audio assets, or whether art production is included in vendor scope as a separate line item.]`
  - Documentation & Community Launch: Complete `rustdoc`, mdBook manuals, tutorials, Console HAL Porting Guide, governance templates (`LICENSE-MIT`, `LICENSE-APACHE`, asset license notice, `CONTRIBUTING.md`, DCO/CLA setup for external community contributors), and maintainer handoff workshops.
- **Exit Gate:** Production v1.0 release tag, all acceptance tests passing on Linux & Windows CI, full license/SBOM audit passed, and knowledge transfer completed.

---

## 9. Commercial, IP, Open-Source Licensing & Governance

1. **Intellectual Property, Background IP & Open-Source Licensing:**
   - All custom source code, shaders, documentation, and tests authored under this contract shall be delivered on a **work-made-for-hire / full IP assignment** basis to `[TBD: Issuing Organization]` and released publicly under a **dual MIT OR Apache-2.0 license** (with non-code sample/showcase art and audio assets licensed under **CC0-1.0** or **CC-BY-4.0**). CLA/DCO processes apply to post-launch external community contributions, not as a substitute for vendor IP assignment.
   - **Vendor Background IP:** Any pre-existing vendor libraries, tools, or code proposed for inclusion in Krakyn must be explicitly disclosed in the proposal and granted under **MIT OR Apache-2.0** with zero proprietary encumbrances.
   - Vendors must warrant that deliverables are original works or permissively licensed third-party dependencies compliant with Section 3.3, free of undisclosed proprietary encumbrances or patent claims.
2. **Commercial Engagement Models & Hardware/Infrastructure Ownership:**
   - Proposals must present clear pricing per phase: **Phase 0 contracted as a standalone fixed-fee engagement** with a buyer Go/No-Go off-ramp prior to Phase 1; Phases 1–3 structured as milestone-based fixed price or Time & Materials with a hard Not-to-Exceed (NTE) cap, with final confirmation against the approved Phase 0 RFCs.
   - Vendors must disclose all assumptions, hourly/monthly blended role rates, change-order governance, and pass-through infrastructure/hardware responsibilities (explicitly distinguishing buyer-supplied vs. vendor-supplied **Linux/Windows GPU CI runners, reference desktop GPUs, Android/iOS test devices, console dev kits/NDA enrollment, and showcase art assets**).
3. **Warranty & Defect Remediation:**
   - Include proposed post-delivery warranty terms (recommended minimum `60–90 days` after each major phase acceptance for P0/P1 defects) and optional post-v1.0 maintenance/co-development retainer rates.
4. **Transparency & Collaboration:**
   - Development must happen transparently in Git repositories owned by `[TBD: Issuing Organization]` with weekly sprint demos, bi-weekly milestone tracking, shared issue tracking, and continuous code reviews.
5. **Key Personnel Lock-In & Subcontracting:**
   - The Principal Engineers and technical leads named in the vendor's proposal (`Section A.3`) are deemed **Key Personnel** and may not be reassigned or replaced without prior written approval of `[TBD: Issuing Organization]` (and replacement by equally qualified personnel with structured handover at vendor expense).
   - Any planned use of subcontractors or third-party studios (e.g., for art assets, QA, or specialist subsystems) must be disclosed in the proposal and approved in writing prior to engagement.

---

## 10. Proposal Instructions & Evaluation Overview

### 10.1 Required Submission Package
To be considered, vendors must submit:
1. A completed copy of [`VENDOR_RESPONSE_TEMPLATE.md`](./VENDOR_RESPONSE_TEMPLATE.md) (submitted as Markdown or PDF).
2. A **Preliminary Architecture Brief** (included within Section B of the template) detailing the proposed RHI strategy, crate matrix, hot-reload ABI design, and console NDA isolation architecture.
3. Detailed **Phased Pricing & Staffing Tables** (Section D & E of the template).
4. **Portfolio & Code Evidence:** Links to public Rust/graphics repositories, shipped 3D games/engines, technical blog posts, or anonymized architecture samples demonstrating AAA rendering and systems-level Rust competence.

**Proposal Validity & Confidentiality:** All submitted pricing, staffing commitments, and technical terms must remain valid for **`[TBD: 90]` calendar days** from the Proposal Submission Deadline. Mutual NDAs will be executed prior to Stage 3 technical deep-dives if either party shares confidential architectural or commercial details.

### 10.2 Evaluation Process & Scoring Summary
Proposals will be evaluated in three stages as detailed in [`EVALUATION_RUBRIC.md`](./EVALUATION_RUBRIC.md):
- **Stage 1 — Mandatory Compliance Gates (Pass/Fail):** Rust production track record, MIT/Apache-2.0 license compliance, Linux-first commitment, console NDA isolation feasibility, and complete commercial submission.
- **Stage 2 — Weighted Proposal Evaluation (100 Points):**

| Evaluation Category | Weight |
| :--- | :---: |
| Technical Architecture & AAA Rendering Depth | **30%** |
| Rust Systems Engineering & Game-Tech Track Record | **20%** |
| 3D Editor UX, Tooling & Developer Workflow | **15%** |
| Phased Delivery Plan, QA, CI/CD & Risk Management | **15%** |
| Open-Source Stewardship & Cross-Platform / Console Strategy | **10%** |
| Commercial Value, Pricing Transparency & Team Structure | **10%** |
| **Total** | **100%** |

- **Stage 3 — Shortlist Technical Deep-Dive:** Live architectural review and Q&A with the vendor's actual proposed Principal Engineers (not sales representatives only).

---

*End of Request for Proposal (`KRAKYN-RFP-001`).*
