# Internal Proposal Evaluation Rubric: Krakyn RFP

> **Audience:** Internal Selection Committee (`[TBD: Issuing Organization]`)  
> **Reference Documents:** [`RFP.md`](./RFP.md) (`KRAKYN-RFP-001`), [`VENDOR_RESPONSE_TEMPLATE.md`](./VENDOR_RESPONSE_TEMPLATE.md)  
> **Purpose:** Standardize vendor screening, quantitative scoring, and technical interview validation so all proposals are judged fairly on real Rust and AAA 3D engineering depth rather than marketing polish.

---

## Stage 1: Mandatory Compliance Gates (Pass / Fail)

A proposal **must pass every gate** below to advance to Stage 2 quantitative scoring. Any failure should be documented and reviewed by the RFP Coordinator before disqualification.

| Gate ID | Mandatory Requirement | Pass | Fail | Reviewer Notes |
| :---: | :--- | :---: | :---: | :--- |
| **G1** | **Complete Submission:** Submitted on time using `VENDOR_RESPONSE_TEMPLATE.md` with clear phased pricing and named key personnel. | [ ] | [ ] | |
| **G2** | **Verified Rust & 3D Graphics Capability:** Demonstrates genuine production Rust systems engineering AND real-time 3D rendering experience (Vulkan/DX12/wgpu/custom engine work). | [ ] | [ ] | |
| **G3** | **MIT / Apache-2.0 Open-Source Compliance:** Unconditionally agrees to IP assignment and MIT/Apache-2.0 dual licensing for all core deliverables with zero copyleft (`GPL`/`AGPL`/`LGPL`/`MPL-2.0`) or proprietary SDK binary contamination. | [ ] | [ ] | |
| **G4** | **Linux-First Commitment:** Treats Linux (Wayland/X11 + Vulkan 1.3+) as Priority 1 alongside Windows for both Editor and Runtime—not as an afterthought or Wine/Proton target. | [ ] | [ ] | |
| **G5** | **Console NDA Clean-Room Feasibility:** Presents a viable out-of-tree PAL/RHI isolation plan so proprietary Xbox/PlayStation/Switch SDKs never enter the open-source repo. | [ ] | [ ] | |
| **G6** | **Commercial Realism:** Pricing structure is transparent (no opaque lump sums without effort/rate breakdowns) and within `[TBD: acceptable budget threshold]`. | [ ] | [ ] | |

---

## Stage 2: Weighted Scoring Matrix (100 Points Total)

Each sub-criterion is rated on a **0–5 scale**, and its weighted score is calculated as:

> **Weighted Score = `(Rating / 5) × Max Pts`**

All sub-criterion `Max Pts` values sum to **100 points**.

### Rating Scale Definitions

| Score | Rating | Meaning |
| :---: | :--- | :--- |
| **0** | Missing / Non-Compliant | Omitted, contradicts RFP requirements, or shows fundamental misunderstanding. |
| **1** | Poor | High-level buzzwords without technical substance; high delivery risk. |
| **2** | Below Expectations | Partially addresses requirements but leaves critical architectural gaps or unsound Rust/graphics assumptions. |
| **3** | Meets Expectations | Solid, credible engineering plan covering all requirements with reasonable risk controls. |
| **4** | Strong | Thorough, well-reasoned architecture with clear trade-offs, proven Rust/AAA patterns, and proactive risk mitigation. |
| **5** | Exceptional | Best-in-class engineering depth; anticipates subtle AAA/Rust edge cases (e.g., bindless lifetimes, hot-reload ABI soundness, PSO hitching, world-streaming budgets) with concrete proof. |

---

### Category 1: Technical Architecture & AAA Rendering Depth (30 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **1.1** | **RHI & Render Graph Architecture** | **10** | Rigorous justification for custom RHI (`ash`/DX12/HAL) vs. `wgpu`+extensions; explicit bindless descriptor lifetime safety in Rust; automatic render-graph barrier/memory aliasing; sound shader IR strategy (Slang/WGSL/SPIR-V) and PSO pre-warming plan. |
| **1.2** | **AAA Photorealism (RT, GI, Meshlets, Volumetrics)** | **8** | Realistic, budget-aware designs for BLAS/TLAS updates, real-time GI (RTGI/DDGI/hybrid) + baked/probe mobile fallback, GPU-driven culling & meshlet LODs, Virtual Shadow Maps, HDR/AgX/ACES, in-tree TAAU/FSR, and clean out-of-tree plugin traits for proprietary upscalers (DLSS/XeSS). |
| **1.3** | **Open-World & Full Subsystem Cohesion** | **7** | Coherent integration of 64-bit World Partition streaming, HLOD, terrain/foliage, physics (credible Rapier vs. Jolt + determinism scope analysis), GPU skeletal animation/IK, spatial audio (+ FMOD/Wwise traits), ECS multiplayer replication, streamable NavMesh, Sequencer runtime, input, runtime HUD, and GPU VFX. |
| **1.4** | **Native Rust Hot-Reloading & Build-vs-Adopt Matrix** | **5** | Honest, technically sound ABI boundary design (`dylib`/C-ABI/`abi_stable`) addressing Rust `TypeId`, allocator, and `Drop` hazards plus clean static-linking mode for release/console/mobile; pragmatic crate matrix (including clean-room FBX and isolated OpenUSD C++ builds) avoiding both "rewrite everything" bloat and fragile unmaintained crates. |

### Category 2: Rust Systems Engineering & Game-Tech Track Record (20 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **2.1** | **Proven Rust Systems Expertise** | **8** | Verifiable production Rust codebases, open-source crate contributions, strong discipline around `unsafe` invariants, custom allocators, lock-free parallelism, and Cargo compile-time optimization. |
| **2.2** | **AAA / Real-Time 3D Engine Experience** | **7** | Shipped 3D games, custom engines, or commercial graphics middleware; familiarity with GPU profiling (RenderDoc/Nsight/RGP), frame pacing, and memory-constrained hardware. |
| **2.3** | **Named Team Strength & Seniority** | **5** | Senior Principal Engineers actually allocated at high commitment (not junior staff hidden behind a senior pitch lead); strong timezone overlap and continuity across phases. |

### Category 3: 3D Editor UX, Tooling & Developer Workflow (15 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **3.1** | **Core Editor Architecture, Asset Workflow & PIE** | **6** | Responsive, native Linux/Windows high-DPI UX; solid UI framework justification; fast hierarchy for 100k+ entities; clean reflection-driven inspector, nested prefabs, transactional undo/redo, integrated Asset Browser & Build/Export pipeline, and seamless PIE hot-reload loop. |
| **3.2** | **Material/Shader Graph & World Authoring Tools** | **5** | Well-architected visual shader graph compiling cleanly to engine IR; practical terrain sculpting, foliage painting, and World Partition grid/HLOD baking UX. |
| **3.3** | **Profiler, Render-Graph Debugger & Plugin API** | **4** | Actionable CPU/GPU/VRAM profiling UX, visual render-pass/target inspection, and an ergonomic Rust Editor Plugin API designed for community extensibility. |

### Category 4: Phased Delivery Plan, QA, CI/CD & Risk Management (15 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **4.1** | **Realistic Phasing & Acceptance Criteria** | **6** | Achievable Phase 0→1→2→3 scoping without cramming impossible AAA milestones into Phase 1; measurable exit gates tied to live demos and KPIs. |
| **4.2** | **Automated QA, GPU CI & Visual Regression** | **5** | Concrete plan for Linux + Windows CI runners with real/headless GPU testing, golden-image rendering diffs, 4-hour soak tests, and benchmark regression tracking. |
| **4.3** | **Risk Identification & Mitigation Maturity** | **4** | Candid identification of genuine engine risks (e.g., Rust compile times, console SDK divergence, ray-tracing driver bugs on Linux/Windows, OpenUSD C++ interop friction) paired with actionable mitigations. |

### Category 5: Open-Source Stewardship & Cross-Platform Strategy (10 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **5.1** | **Platform Scalability & Console NDA Isolation** | **6** | Clear prioritization (`Linux > Windows > Xbox/PS > Switch > Mobile`), concrete mobile/Switch render-tier degradation strategy, and airtight clean-room separation of private console HAL crates. |
| **5.2** | **Open-Source Hygiene, Docs & Handoff** | **4** | Automated `cargo-deny`/SBOM workflows, high-quality `rustdoc`/mdBook documentation, ADR/RFC discipline, and a structured maintainer handoff plan. |

### Category 6: Commercial Value, Pricing Transparency & Governance (10 Points)

| ID | Criterion | Max Pts | What to Look For (High-Score Indicators) |
| :---: | :--- | :---: | :--- |
| **6.1** | **Total Value & Cost Realism** | **5** | Realistic effort estimates matching AAA scope (beware suspiciously cheap bids that under-scope rendering/editor complexity as much as inflated bids). |
| **6.2** | **Pricing Structure, Assumptions & Governance** | **5** | Transparent phase/milestone pricing (standalone fixed-fee Phase 0 with Go/No-Go off-ramp; fixed or capped T&M for Phases 1–3), clear hardware/CI/art-asset ownership, explicit assumptions/exclusions, key-personnel lock-in acceptance, fair change-order rules, and solid 60–90+ day defect warranty. |

---

## Stage 3: Shortlist Technical Deep-Dive Question Bank

Ask these targeted technical questions directly to the vendor's proposed **Principal Engine Architect** and **Principal Graphics Lead** during shortlist interviews. Strong teams will answer with concrete trade-offs and war stories; weak teams will give vague generalities.

### RHI, Rendering & Linux/Console Reality
1. **RHI Trade-Offs:** *"Walk us through a concrete case where `wgpu` helps vs. hurts an AAA hardware ray-tracing and mesh-shader renderer targeting Linux Vulkan 1.3+, Windows DX12, and PS5/Xbox. How does your proposed RHI avoid lowest-common-denominator bottlenecks?"*
2. **Linux Graphics & Windowing:** *"What specific Wayland + Vulkan swapchain, fractional DPI scaling, multi-window editor, or HDR presentation pitfalls have you hit on Linux, and how will Krakyn handle them cleanly?"*
3. **Shader Stutter & PSOs:** *"How will your Render Graph and Material Graph prevent frame-time hitches from runtime Vulkan/DX12 pipeline compilation during open-world streaming?"*
4. **Ray Tracing & Memory Budgets:** *"In a streaming open world, how do you budget BLAS builds/compaction and TLAS rebuilds per frame without blowing the 16.6 ms budget—and what gracefully degrades on Xbox Series S, Nintendo Switch, and Mobile?"*

### Rust Systems Engineering & Hot-Reloading
5. **Hot-Reload Soundness & Dual Builds:** *"Rust has no stable ABI, `TypeId` can change across compilation units, and freeing memory across allocator boundaries causes UB. Walk us through the exact memory, reflection, and lifecycle boundary that makes your Rust gameplay `dylib` hot-reload sound on desktop—and how the exact same gameplay crate compiles cleanly as a static build for consoles and mobile."*
6. **Compile-Time Discipline:** *"Large Rust workspaces with heavy generics and proc-macros easily regress into 30–60 second incremental builds. What concrete architectural rules will keep gameplay incremental rebuilds under 3 seconds?"*
7. **`unsafe` Governance:** *"Where in Krakyn is `unsafe` truly unavoidable (e.g., ECS storage, custom allocators, FFI/graphics APIs), and what testing/tooling (Miri, sanitizers, fuzzing) will validate those boundaries?"*

### Subsystems, Open World & Open-Source Governance
8. **Physics, Asset Importers & C++ Interop:** *"Compare Rapier (pure Rust) vs. Jolt Physics (C++ via bindings) for AAA destruction, cloth, and same-platform vs. cross-platform determinism. For any C/C++ library you propose (e.g., OpenUSD, `ufbx`, Jolt, Recast), how do you prevent heavy C++ build chains from slowing down Rust contributors while maintaining cross-compilation safety and MIT/Apache-2.0 hygiene?"*
9. **Console NDA Isolation:** *"Suppose a studio wants to build a PS5 backend crate privately while tracking Krakyn `main` weekly. Show us the exact trait boundaries and Cargo feature/workspace patterns that keep their code out-of-tree with zero patches to Krakyn core."*
10. **Scope Realism:** *"Looking at the full Krakyn v1.0 feature set, which 2–3 features carry the highest schedule risk, and how would you sequence Phase 1 vs. Phase 2 so we have an undeniably great engine early rather than 10 half-finished subsystems?"*

---

## Committee Comparison Scorecard

Use this summary table to aggregate independent scores from all selection committee members before final vendor selection.

| Category | Max Pts | Vendor A | Vendor B | Vendor C | Vendor D |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Stage 1 Mandatory Gates** | Pass/Fail | | | | |
| 1. Technical Architecture & AAA Rendering | 30 | | | | |
| 2. Rust Systems & Game-Tech Track Record | 20 | | | | |
| 3. 3D Editor UX, Tooling & Workflow | 15 | | | | |
| 4. Phased Delivery, QA, CI/CD & Risks | 15 | | | | |
| 5. Open-Source Stewardship & Platforms | 10 | | | | |
| 6. Commercial Value & Pricing Realism | 10 | | | | |
| **Total Weighted Score** | **100** | | | | |
| **Stage 3 Technical Interview Assessment** | Strong / Pass / Fail | | | | |
| **Phase 0 + Phase 1 Quoted Cost** | — | | | | |
| **Total Quoted Cost (Phases 0–3)** | — | | | | |
| **Final Recommendation & Rank** | — | | | | |

---

### Red Flags Watchlist (Automatic Scrutiny Triggers)
- Proposing to build every subsystem 100% from scratch on an unrealistically short timeline or low budget.
- Glossing over Rust `dylib` ABI/soundness issues with *"we'll just use `libloading`."*
- Ignoring console NDA separation (e.g., suggesting `#ifdef PS5` inside public engine crates or hand-waving console SDK licensing).
- Relying on copyleft (`GPL`/`LGPL`/`AGPL`/`MPL-2.0`) libraries or bundling proprietary SDK binaries (e.g., Autodesk FBX SDK, DLSS/XeSS binaries, FMOD/Wwise) into the core open-source workspace.
- Treating Linux as a secondary port or proposing Windows-only editor dependencies (e.g., Win32/Direct2D-coupled UI).
- Pitching senior architects on slides who are not contractually committed to hands-on engineering on the project.
