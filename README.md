# Bloodstone

**A pure-Blood (`v0.0.21`) + `blood-ui` transmission Laue X-ray diffraction metrology studio.**

[![Language: Blood v0.0.21](https://img.shields.io/badge/language-Blood%20v0.0.21-b91c1c?style=flat-square)](https://github.com/anomalyco/blood) [![UI: blood-ui GPU](https://img.shields.io/badge/GPU%20UI-blood--ui%20(Vulkan%20%2F%20Metal)-dc2626?style=flat-square)](https://github.com/anomalyco/blood) [![Custom C FFI: Zero](https://img.shields.io/badge/custom%20C%20FFI-0-10b981?style=flat-square)](#architecture) [![Tests: 42 Passing](https://img.shields.io/badge/tests-42%20passing-10b981?style=flat-square)](#quick-start) [![License: MIT](https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square)](LICENSE)

Bloodstone is a native, GPU-accelerated crystallography and beamline metrology suite written from the ground up in [Blood](https://github.com/anomalyco/blood)—with zero external math or physics dependencies and zero custom C FFI. Built for sub-0.1° single-crystal diamond (SCD) miscut and azimuth characterization on a Dectris Pilatus 100K + 5-axis Zaber goniometer, Bloodstone ships with a full physics-backed digital twin so anyone can simulate, calibrate, sweep, and analyze diffraction patterns out of the box without stepping into an X-ray lab.

<p align="center">
  <img src="docs/assets/bloodstone_demo.gif" alt="Bloodstone live azimuth sweep with exact 3D parametric Laue zone-axis conics on a Pilatus 100K detector" width="900" />
  <br />
  <em>Live azimuth rotation of Diamond (1 0 0) across 0° → 90°: Magma photon heatmap, gold forward-model reflections, cyan 2D-Gaussian detections, and exact 3D parametric Laue zone-axis conics updating at ~120 µs p50 GPU submit on Vulkan.</em>
</p>

---

## Feature Tour

### 1. Sample Plate Configuration & Reference Wafer Workflow
Configure arbitrary `rows × cols` 8 mm pinhole grids (or drop into a Custom Single Mount), assign crystal presets or arbitrary `(h k l)` surface cuts per pinhole, and designate a zero-miscut `Si(100)` calibration reference (`REF`) so Bloodstone automatically calibrates detector distance, pitch, and yaw before fitting every sample in a batch.

![Bloodstone Plate Setup](docs/assets/01_plate_setup.png)

### 2. Live Acquisition, Digital Twin & 5-Axis Goniometer Control
Snap exposures or integrate frames live with real-time Magma/Plasma/Bone colormapping, `Log10`/`Linear` scaling, and lag-free 5-axis Zaber stage jogging. Before detector calibration, 8× residual quiver arrows visually reveal detector pitch/yaw misalignment directly over the diffraction image.

![Bloodstone Live Studio](docs/assets/02_live_studio.png)

### 3. Multi-Angle Sweeps, Global Levenberg–Marquardt Fitting & Exact 3D Zone Conics
Run automated 4-point azimuth, tip, or tilt sweeps backed by masked radial-median + MAD background subtraction, rotated 2D Gaussian spot centroids, exact Kuhn–Munkres Hungarian matching, and bounded multi-frame Levenberg–Marquardt optimization with `(J^T J)^+` 1-sigma covariance propagation (`0.420 ± 0.001°` miscut recovery at `0.05 px RMS` across 128 matched reflections). Active crystallographic zone axes `[u v w]` are ray-traced directly in 3D through the lattice basis and detector plane—eliminating discrete polyline zig-zags.

![Bloodstone Sweep Fit and Exact 3D Zone Conics](docs/assets/03_sweep_fit_zones.png)

### 4. Procrustes Fiducials, Unattended Plate Batches & Collapsible Data Browser
Register physical plate skew via 2-/3-point rigid 2D Procrustes fiducials, execute multi-sample batch sweeps with automatic `REF` promotion, export Pilatus 32-bit TIFFs or CSV metrology tables, and browse workspace scans (`.tif`, `.h5`, `.cif`, `.json`) in the collapsible bottom Data Browser.

![Bloodstone Plate Batch and Data Browser](docs/assets/04_plate_batch_browser.png)

### 5. Real Beamline Calibration, ROI Artefact Exclusion & Expert Manual Alignment
Validated directly against real 5-frame Pilatus 100K `Si(100)` HDF5 azimuth scans (`D = 9.462 mm`, `Pitch = +2.84°`, `Yaw = +0.67°`, yaw lever-arm `L = -35.4 mm`, `RMS = 1.24 px` across 148 matched spots). Draw interactive ROI and exclusion boxes to reject stray-light artefacts, prune individual detections, or nudge azimuth/miscut/distance manually and seed `Fit From Manual Guess`.

![Bloodstone Real Si(100) 5-Frame Calibration and ROI Exclusion](docs/assets/05_analyze_si100_calib.png)

### 6. Generalized Triclinic Crystallography (`Diamond`, `Si`, `Ge`, `Sapphire`, `.cif`)
Bloodstone computes the full triclinic metric tensor and reciprocal-lattice matrix (`B^T B G = I`), kinematic structure factors `$|F(hkl)|^2$`, and exact `SO(3)` crystal orientations for any crystal system and arbitrary `(h k l)` surface cut—from cubic Diamond `(1 1 3)` to 30-atom trigonal `R-3c` Sapphire `(0 0 1)` or user-supplied `.cif` files.

![Bloodstone General Crystallography Model Tab](docs/assets/06_model_crystallography.png)

### 7. Effect-Tracked Hardware Drivers & Limit Switch Safety Interlocks
Switch cleanly between the built-in Digital Twin and live beamline hardware: zero-FFI Pilatus 100K `camserver` TCP + NFS watching (enforcing compile-time socket cleanup via Blood's linear `std.os.Fd`) and 5-axis Zaber ASCII serial control featuring per-axis homing guards (locking auto-homing off on faulty limit switches and offering a safe `Zero X Here` `set pos 0` override).

![Bloodstone Hardware Configuration Modal](docs/assets/07_hardware_modal.png)

---

## Architecture

Every package uses Blood's algebraic effect system (`needs { std.sys.Fs, std.sys.Net, std.sys.Clock, std.sys.Process, std.sys.Env }`) so hardware, filesystem, and UI layers are deterministically testable in memory (`std.sys.MemFs`, `MockZaberBus`, `ui.FakeShell`) with zero custom C FFI.

```mermaid
flowchart LR
    CORE["bloodstone_core<br/>Triclinic Lattice · CIF · SO(3)"]
    SIM["bloodstone_sim<br/>Polychromatic Pilatus Twin"]
    ANA["bloodstone_analysis<br/>Radial BG · Spots · Hungarian · LM"]
    HW["bloodstone_hardware<br/>Pilatus TCP/NFS · Zaber · Virtual"]
    AUTO["bloodstone_automation<br/>Plate · Procrustes · Sweeps"]
    STOR["bloodstone_storage<br/>TIFF · Legacy .h5 · Browser"]
    UI["bloodstone_ui<br/>blood-ui Vulkan / Metal Studio"]

    CORE --> SIM
    CORE --> ANA
    CORE --> HW
    SIM --> HW
    CORE --> AUTO
    ANA --> AUTO
    HW --> AUTO
    CORE --> STOR
    ANA --> STOR
    HW --> STOR
    CORE --> UI
    SIM --> UI
    ANA --> UI
    HW --> UI
    AUTO --> UI
    STOR --> UI
```

```text
Bloodstone/
├── workspace.blood                 # 7-package Blood workspace manifest
├── package.lock                    # Verified Blood dependency lockfile
├── scripts/wgpu-cc                 # Linux Clang + wgpu-native v29 wrapper
├── docs/assets/                    # Showcase GIF and verified GPU screenshots
└── packages/
    ├── bloodstone_core/            # General crystallography, CIF parser, SO(3), 6-DOF projection
    ├── bloodstone_sim/             # Polychromatic Poisson photon Pilatus 100K digital twin
    ├── bloodstone_analysis/        # Masking, radial-median BG, 2D Gaussian spots, Hungarian, LM fitter
    ├── bloodstone_hardware/        # Pilatus camserver TCP+NFS, Zaber ASCII, VirtualBeamline, ActiveRig
    ├── bloodstone_automation/      # SamplePlate, 2D Procrustes fiducials, sweep/batch runner, CSV/JSON
    ├── bloodstone_storage/         # Pilatus 32-bit TIFF I/O, legacy .h5 reader, workspace browser
    └── bloodstone_ui/              # Native blood-ui GPU desktop studio + FakeShell headless tests
```

---

## Metrology & Rendering Benchmarks

| Benchmark | Result | Details |
| :--- | :--- | :--- |
| Simulated Diamond `(100)/(110)/(111)/(113)` Blind Sweeps (`0.65°`–`11.4°` miscut) | **`≤ 0.0006°`** error (`0.05–0.08 px` RMS) | Unknown `az`, unknown `D` (`+2.6 mm` off), recovered via 3D Bragg-normal Hough + multi-start LM |
| Harsh Corruption (`2` dead cols, `30` hot px, stray-light blob, `0.25×` SNR) | **`0.00005°`** error (`0.54 px` RMS) | Diamond `(1 1 3)` at `4.35°` miscut, 102 matched spots |
| Blind 8-DOF Under Large Unknown Detector Tilt (`+5.5°` pitch, `-6.0°` yaw) | **`0.0027°`** miscut error (`0.06 px` RMS) | Pitch/yaw recovered to `< 0.007°`, `D` off `+3.3 mm` recovered to `30 nm` |
| DAC / Twin Outlier Contamination (`15` fake bright spots/frame) | **`0.00002°`** error (`0.13 px` RMS) | 60 injected outliers rejected cleanly by Hungarian + IRLS |
| Real 5-Frame Pilatus 100K `Si(100)` Calibration → Diamond Transfer | **`1.24–1.43 px`** RMS, **`±0.027°`** 1σ | `Si(100)` (`148/153`, `D=9.462 mm`) → `Diamond(110)` `3.79°` (`100/109`), `Diamond(113)` `2.83°` (`105/107`), `Diamond(100)` `0.73°` (`90/123`) |
| Independent ESRF BM32 `LaueTools` Cross-Check (83 Si reflections) | **`0.00042 keV`** mean `|ΔE|` | 83/83 `Fd-3m` absences match across `2θ = 54.5°–134.6°` |
| Vulkan GPU Studio Frame Submit (`1360×820@2x`) | **`122–144 µs`** p50 | `v.image` Pilatus heatmap + unbounded `v.tris` GPU zone-conic & overlay mesh |
| Full Workspace Test Suite | **`42 / 42`** passing | Pure Blood native tests across all 7 packages (`MemFs`, `FakeShell`, back-reflection, 16-bit TIFF) |

---

## Quick Start

> [!NOTE]
> **Hardware Commissioning Status:** All physics, crystallography, real 5-frame Pilatus 100K `Si(100)` → `Diamond(100)/(110)/(113)` HDF5 calibration/transfer, adversarial stress tests, digital twin automation, and Pilatus/Zaber protocol mocks are verified (`42/42` passing tests). Live on-beamline commissioning against the physical Pilatus 100K `camserver` and 5-axis Zaber USB chain is pending first lab verification.

### Prerequisites

- **Blood toolchain (`v0.0.21`):** `blood` CLI on `PATH` with `pkg/ui`, `pkg/ui/app`, and `pkg/ui/desktop` available (`anomalyco/blood`).
- **Omarchy Linux (`x86_64` & Apple Silicon `aarch64` / Asahi):** Clang 19+, a Vulkan driver (NVIDIA/AMD/Intel or Apple Silicon Honeykrisp Vulkan), `wgpu-native` v29 (installed in `~/.local/wgpu-native` or `/usr/local`; `scripts/wgpu-cc` auto-detects both), plus Wayland, XCB, `libxkbcommon`, FreeType, HarfBuzz, and Fontconfig dev libraries. Optional for lab hardware: `hdf5` (for `h5dump` legacy `.h5` import), `nfs-utils` (for mounting the Pilatus NFS export), and membership in the `uucp` group for Zaber `/dev/ttyUSB*` access.
- **macOS:** Xcode Command Line Tools 16.3+ (native Metal + CoreText backend builds directly with `blood build bloodstone_ui.main -o build/bloodstone`, no wrapper needed).

### Build, Test & Run

```bash
# 1. Resolve dependencies, load & type-check all 7 packages
blood pkg lock && blood load . && blood check

# 2. Run the full 44-test suite (Omarchy / Linux; omit BLOOD_CC on macOS)
BLOOD_CC="$PWD/scripts/wgpu-cc" blood test --release

# 3. Build and launch the native GPU desktop studio
mkdir -p build
BLOOD_CC="$PWD/scripts/wgpu-cc" blood build bloodstone_ui.main -o build/bloodstone
./build/bloodstone
```

### Agent Install Instructions (Omarchy `x86_64` & Apple Silicon `aarch64` / Linux / macOS)

Paste the block below into any coding agent (Antigravity, Claude Code, Codex, Droid, etc.) to install, verify, and build **Bloodstone** automatically on a fresh Omarchy desktop, Omarchy Apple Silicon MacBook, or macOS machine:

```text
Install and verify Bloodstone from https://github.com/NerdyViking/Bloodstone:

1. Clone the repository and enter it:
   git clone https://github.com/NerdyViking/Bloodstone.git && cd Bloodstone

2. Verify the Blood toolchain (`blood --version`, v0.0.21+) is on PATH. If missing, install `anomalyco/blood` first.

3. On Omarchy / Arch Linux (both `x86_64` and Apple Silicon `aarch64`):
   - Ensure native build + UI packages are installed:
     `sudo pacman -S --needed clang wayland libxcb libxkbcommon freetype2 harfbuzz fontconfig vulkan-icd-loader hdf5`
     (Add `nfs-utils` if connecting to the lab Pilatus NFS share, and `sudo usermod -aG uucp "$USER"` if plugging in the Zaber USB serial chain.)
   - Check if `wgpu-native` v29 headers/lib exist in `~/.local/wgpu-native` or `/usr/local` (`include/webgpu/webgpu.h` and `lib/libwgpu_native.so`).
   - If missing, detect architecture with `uname -m` (`x86_64` -> `wgpu-linux-x86_64-release.zip`, `aarch64` -> `wgpu-linux-aarch64-release.zip`), download the matching `v29.*` release from `https://github.com/gfx-rs/wgpu-native/releases`, and unpack `include/` and `lib/` into `~/.local/wgpu-native` (no sudo required; `scripts/wgpu-cc` auto-detects `~/.local/wgpu-native`, `$WGPU_PREFIX`, and `/usr/local`).
   - Run verification and build:
     `blood pkg lock && blood load . && blood check`
     `BLOOD_CC="$PWD/scripts/wgpu-cc" blood test --release`
     `mkdir -p build && BLOOD_CC="$PWD/scripts/wgpu-cc" blood build bloodstone_ui.main -o build/bloodstone`
   - Smoke-test GPU rendering offscreen:
     `./build/bloodstone --demo-view sweep --headless-render build/smoke.png --frames 4`

4. On macOS (Apple Silicon / Intel):
   - Ensure Xcode Command Line Tools 16.3+ are installed.
   - Run:
     `blood pkg lock && blood load . && blood check && blood test`
     `mkdir -p build && blood build bloodstone_ui.main -o build/bloodstone`
     `./build/bloodstone --demo-view sweep --headless-render build/smoke.png --frames 4`

5. Report the test count (`44/44` expected: 42 hermetic + 2 opt-in env-gated), GPU submit timing from the smoke render, and binary path `build/bloodstone`.
```

### Headless Demo Views & Optional Lab Data

Bloodstone includes built-in demo views for rapid exploration or offscreen GPU rendering:

```bash
# Interactive launch straight into a preset workspace view
./build/bloodstone --demo-view sweep     # setup | live | sweep | plate | model | real-si100 | hardware

# Headless Vulkan/Metal PNG capture
./build/bloodstone --demo-view model --headless-render build/sapphire.png --frames 4

# Optional: validate against a local Pilatus/HDF5 scan directory
BLOODSTONE_LAB_DATA_DIR=/path/to/si100_scan \
  BLOOD_CC="$PWD/scripts/wgpu-cc" blood test packages/bloodstone_storage
```

---

## License

MIT — see [LICENSE](LICENSE).
