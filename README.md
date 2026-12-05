<p align="center">
  <a href="https://github.com/TeamViceStar/VAGE">
    <img src="assets/vage-banner.png" width="720" alt="VAGE — ViceStar Advanced Game Engine">
  </a>
</p>

<p align="center">
  <strong>ViceStar Advanced Game Engine (VAGE) — High-performance native PC runtime, Direct3D 12 translation layer, and compatibility architecture.</strong>
</p>

<p align="center">
  <a href="#compiling-from-source"><img src="https://img.shields.io/badge/platform-Windows%2011%20x64-000000?style=flat-square&logo=windows" alt="Platform: Windows 11 x64"></a>
  <a href="#core-subsystems"><img src="https://img.shields.io/badge/graphics-Direct3D%2012%20%7C%20DXIL%20SM6.6-107C10?style=flat-square" alt="Graphics: Direct3D 12"></a>
  <a href="#compiling-from-source"><img src="https://img.shields.io/badge/rust-1.88%2B-b7410e?style=flat-square&logo=rust" alt="Rust 1.88+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-TeamViceStar-d4af37?style=flat-square" alt="License"></a>
</p>

---

## About VAGE

**VAGE (ViceStar Advanced Game Engine)** is a cross-platform-inspired, native Windows x64 game runtime and console compatibility engine developed by **TeamViceStar Games**. Designed with the architectural discipline of modern AAA proprietary engines, VAGE bridges ninth-generation console title binaries to native PC hardware without CPU instruction emulation.

Because modern PC processors and target console hardware share the **x86-64** architecture, title machine code executes directly on the host CPU at native speed. VAGE provides the underlying runtime, OS services, virtualized storage, and real-time GPU/shader translation pipeline required to run complex open-world titles on Windows 11.

> **CREDITS:** Vage is party built on ZslayersHQ's Alfred build. All credits for what he has done for us goes to him and his community and the ones he credited in his software
which is a VIctory fork by Marvisak and its contributors, The community forks of Foxhound, And VIctory Nvida. VIctory-ALFRED Builds upon all three.

### What VAGE Provides

- **Native x86-64 Execution** — Zero CPU emulation overhead; title binaries are loaded, relocated, and executed directly in host virtual address space.
- **Console OS & GDK High-Level Emulation (HLE)** — Clean-room implementations of system services, task queues, threading, memory management, audio endpoints, and input devices.
- **Direct3D 12 & DXIL Shader Pipeline** — Real-time translation of console GPU command streams and GFX10 shader microcode into PC Direct3D 12 (Agility SDK) and validated DXIL Shader Model 6.6.
- **Virtual File System & Save Containers** — Transparent mount redirection, package streaming, and atomic, versioned save-container persistence.
- **Integrated Telemetry & Tuning** — Optional diagnostics, hardware profiling, frame-pacing controls, and **Lite Mode** profiles for scalable performance across GPU tiers.

> **Note:** This repository contains engine and runtime source code only. No game assets, executables, keys, or proprietary third-party SDK binaries are stored or distributed here.

---

## Screenshots & Media

<p align="center">
  <img src="assets/screenshot-main.png" width="760" alt="VAGE Runtime Showcase">
</p>

| World & Lighting | Telemetry & Diagnostics |
| :---: | :---: |
| <img src="assets/screenshot-world.png" width="380" alt="Open-World Rendering"> | <img src="assets/screenshot-diagnostics.png" width="380" alt="VAGE Diagnostics & Frame Pacing"> |

---

## Core Subsystems

<p align="center">
  <img src="assets/vage-architecture.png" width="720" alt="VAGE Engine Architecture Diagram">
</p>

- **PE Loader & Memory Subsystem (`vage-pe`, `vage-loader`)** — Parses title PE32+ executables, reserves low virtual address space, and patches Import Address Tables (IAT) to route console system calls into VAGE HLE dispatchers.
- **High-Level Emulation (`vage-hle`)** — Implements thread-local storage, async task queues, XInput/raw input, spatial audio endpoints, and persistent local storage (`%LOCALAPPDATA%\VAGE`).
- **GPU & Command Translation (`vage-gpu`)** — Intercepts console Direct3D 12 command lists, translates hardware-specific descriptor tables and memory layouts into standard PC Root Signatures, Descriptor Heaps, and Resource Barriers, and manages swapchain presentation.
- **Shader Compiler & Pipeline Cache (`vage-shader`, `vage-pipeline`)** — Disassembles console shader ISA bytecode, compiles to DXIL SM6.6, and caches compiled Pipeline State Objects (PSOs) for stutter-free streaming.
- **Formats & Streaming (`vage-formats`)** — Handles console texture swizzling, block-compressed asset layouts, and high-throughput archive streaming.

---

## Getting Started

### Prerequisites

- **OS:** Windows 11 (x64)
- **GPU:** Direct3D 12 Ultimate-capable GPU (Shader Model 6.6+, latest vendor drivers)
- **Toolchain:** [Rust](https://www.rust-lang.org/) `1.88+` (2024 edition) and Visual Studio Build Tools (MSVC x64)
- **Optional Upscaling SDKs:** Place vendor-supplied NVIDIA Streamline (`sl.interposer.dll`) or AMD FidelityFX DLLs in `%LOCALAPPDATA%\VAGE\` when using optional upscaling modes.

### Compiling from Source

```powershell
# Clone the repository
git clone https://github.com/TeamViceStar/VAGE.git
cd VAGE

# Build the release runtime
cargo build --release

# (Optional) Build with internal diagnostics enabled
cargo build --profile diag -p vage --features diagnostics
```

### Running a Title

Point VAGE to your legally dumped title directory:

```powershell
# Precompile shaders ahead of launch (recommended for first run)
.\target\release\vage.exe preload --game "D:\Path\To\Title"

# Launch the title
.\target\release\vage.exe play --game "D:\Path\To\Title"
```

---

## Documentation & Tooling

- **[Architecture Overview](docs/VAGE_ARCHITECTURE.md)** — Module boundaries, runtime lifecycle, and subsystem interfaces.
- **[Build & Release Guide](docs/BUILD_AND_RELEASE.md)** — Reproducible development, diagnostic, and release packaging workflows.
- **[Performance & Lite Mode](docs/PERFORMANCE_PLAN.md)** — Benchmarking methodology, frame-pacing targets, and low-end hardware profiles.
- **[Data & Save Structure](docs/DATA_AND_SAVE_STRUCTURE.md)** — Storage layout, atomic save containers, and migration tools.

---

## Contributing & Engineering Standards

VAGE is engineered with a focus on **correctness, frame-time stability, and clean modular architecture**. Contributions—from shader translation fixes and GPU pacing improvements to tooling and documentation—are welcome.

- Keep changes focused, measured, and free of unverified performance claims.
- Include reproduction steps, hardware/driver details, and frame-time baselines for rendering or pacing PRs.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for code style, lint checks (`cargo clippy`), and review guidelines.

---

<p align="center">
  <sub>Built by <strong>TeamViceStar Games</strong> · Engine Technology & Runtime Engineering</sub>
</p>
