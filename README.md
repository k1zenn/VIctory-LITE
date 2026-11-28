# VIctory LITE

A lightweight community fork of [VIctory](https://github.com/Marvisak/VIctory) (built on top of `codec-d/cool_fox`, `avatarmanz/VIctory-7900XTX`, `fxceless/victory-fork`, `Belobug/VIctory-Belobug-AMD`, and `crossducking/RAZDA4A-XEN`) specifically tuned to run on **4 GB VRAM GPUs and 16 GB RAM** (tested on **NVIDIA GTX 1650 4 GB + Ryzen 5 5500 + 16 GB DDR4** with Windows 11 and an SSD pagefile).

**This repository contains no game files, code, or assets.** You need your own legally obtained copy/dump of the title. It is not affiliated with or endorsed by the game's developer or publisher.

## What this 4 GB VRAM fork adds

* **Native 1080p menus & loading screens with scaled 3D rendering:** keeps Plane 1 UI/menus/loading artwork uncapped (`world_targets_active()` threshold at 280 MiB in `resource.rs` + `VICTORY_DISPLAY_MODE=1920x1080`) while scaling the 3D scene (`VICTORY_RENDER_SCALE=0.5`, `960x540`) and avoiding the `1280x720` display-mode trap.
* **Smart BC texture mip capping & dynamic VRAM pressure control:** `VICTORY_TEXTURE_MAX_DIM=512` for BC world textures, `VICTORY_TEXTURE_MAX_DIM_AUX=256` for BC4/BC5 normal/mask maps, and `VICTORY_TEXTURE_PRESSURE_CAP=1` dynamic step-down at `>= 90%` VRAM, skipping non-BC UI/HUD and non-power-of-two banners.
* **Reduced WDDM `SHARED` GPU memory & RAM footprint** (incorporating audited ports from `crossducking/RAZDA4A-XEN`):
  * `CardCpu::Cpu(Box<[u8]>)` host-heap CPU backing for card buffers (`shadow.rs`).
  * Configurable `VICTORY_SEND_SPARE_MB` (`send.rs`, set to `32` MiB) and fast idle window eviction (`VICTORY_WINDOW_IDLE_MS=2500` + 2 s eviction at `SHARED >= 70%`).
  * `shared_twin_scratch()` (upstream `#2162`), `typed_store` descriptor check (upstream `#2462`), and `VirtualAlloc(..., MEM_RESET)` in `XMemFreePhysicalPages`.
  * Async `victory-sweep` and `victory-bury` low-priority background threads (`host.rs`).
* **Low-fragmentation VRAM pool & fast scene streaming (anti pop-in):**
  * `VICTORY_POOL_BLOCK_MB=4` (4 MiB texture pool blocks) to cut trapped free holes in 4 GB VRAM without committed-resource fence stalls.
  * 4 Copy-Queue upload-ahead workers (`texture/ahead.rs`, 64 MiB in-flight, 24 MiB / 128-texture batches), `16,384`-slot scan window per pass, ~1.4 s retry cap on partially-mapped slots (`draw.rs`), `128 MiB / 35 ms` early pre-draw upload pass, and adaptive `VICTORY_MAP_THREADS=auto`.

* **GPU performance & visual clarity (v5 — 6.9 FPS avg / 8 FPS peaks, 144 ms GPU busy on GTX 1650 4 GB, zero shader-cache invalidation):**
  * Non-RT GPU pass skip list in `VICTORY_SKIP_PIPELINES`: skips decal defrag, heat-haze, plus the 41 `bvh_skinning` and 4 RT-only light-probe passes (`CS_Primary_GatherCopy`, `GatherVBuffer_WithFar`, `ShadeCopy`, `RegisterAllocationRequests`, credited to `Dathinel/victory-4gb`), cutting **~40 ms/frame** of wasted GPU work on 4 GB cards with zero visual loss.
  * Safe idle RAM & VRAM trimming (opt-in flags enabled in `Play-4GB-VRAM.cmd`, cutting `SHARED` GPU RAM by **1.0–1.3 GB** and texture pool VRAM by **~180 MB** without touching live geometry/textures): `VICTORY_LIBRARY_IDLE_MS=15000`, `VICTORY_SNAPSHOT_POOL_MB=128`, `VICTORY_EXACT_TRIM=1`, `VICTORY_DSTORAGE_RAM_ACCOUNTING=1`, `VICTORY_SCRATCH_SPARE_MB=32`, `VICTORY_POOL_IDLE_BLOCKS=2`, `VICTORY_STAGING_SPARES=2`, `VICTORY_STAGING_PACK=1`, `VICTORY_TILE_IDLE_RELEASE=1`.
  * `groupshared`-tiled `[numthreads(8, 8, 1)]` indirect-light `ambient::gather` compute shader with `rcp`/`rsqrt` and per-list deduplication (`ambient.rs`).
  * Inline 5-tap Contrast Adaptive Sharpening (`VICTORY_SHARPEN=0.55`, `compose.rs`) on the 3D scene plane only (native 1080p UI/menus stay untouched).
  * Dynamic anisotropic filtering cap (`VICTORY_MAX_ANISO=4`, `sampler.rs`), dead `CopyForBVHUpdate` skip when `VICTORY_BVH_BUILDER=0` (`pipeline/make.rs`), full-scene rendering (`VICTORY_CARD_AWAKE=1`), and top-right F2 overlay (`host/panel.rs`).

## Requirements (IMPORTANT)

* **GPU with hardware Mesh Shaders + Shader Model 6.6 (REQUIRED):**
  * **Supported:** NVIDIA **GTX 16xx** (Turing) / **RTX 20xx / 30xx / 40xx / 50xx**, AMD **RX 6000 / 7000 / 9000** (RDNA 2+), Intel **Arc**.
  * **NOT supported:** NVIDIA **GTX 10xx** (Pascal) or older, AMD **RX 400/500** (Polaris), **RX 5000** (RDNA 1), and **Vega / Intel UHD iGPUs**. Without hardware Mesh Shaders, world geometry and character bodies cannot render (only Lucia's eyes, mouth/teeth, and HUD appear).
* **OS & Drivers:** Windows 10 **2004+** or Windows 11 (x64), up-to-date GPU drivers, CPU with AVX2.
* **RAM & Pagefile:** **16 GB RAM + 32 GB pagefile on an SSD** recommended. On **8 GB RAM**, a manual **32–40 GB SSD pagefile** is mandatory to avoid `0x8007000E` (`E_OUTOFMEMORY`) crashes; run `.\Play-4GB-VRAM.cmd 8gb`.

## Quick start (4 GB VRAM / 8–16 GB RAM)

Install the pinned Rust toolchain and MSVC C++ Build Tools (with Windows SDK), build in release mode, and run **`Play-4GB-VRAM.cmd`** (**do NOT use the upstream `Play-VIctory.cmd`** on 4–6 GB VRAM / 8–16 GB RAM PCs):

```powershell
cargo build --release -p victory
$env:VICTORY_GAME_DIR = 'D:\Games\MyDump'
.\Play-4GB-VRAM.cmd
# Or on 8 GB RAM systems (with a 32-40 GB SSD pagefile):
.\Play-4GB-VRAM.cmd 8gb
```

**First launch (cold shader cache):** On a new PC, `%LOCALAPPDATA%\VIctory\cache-pareto` starts empty. The first launch translates and compiles shaders on the fly, which can show a **black screen (or missing bodies while audio/subtitles play) for several minutes** until Mesh Shaders finish compiling. Subsequent launches reuse the cache immediately. To precompile shaders ahead of time:

```powershell
.\target\release\victory.exe shaders "$env:VICTORY_GAME_DIR"
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Only Lucia's eyes & mouth render** (rest of body/room missing) | Mesh Shaders (`ms_6_6`) are not running — either the GPU lacks Mesh Shaders, Windows picked the integrated GPU, drivers/Windows are outdated, or the cold shader cache is still compiling. | Verify your GPU is **GTX 16xx / RTX / RX 6000+ / Arc**, update GPU drivers & Windows 10 (2004+)/11, on laptops/APUs set `victory.exe` to **High Performance** in Windows Graphics Settings, and wait for/precompile the shader cache. |
| **Crash at subtitles (`0x8007000E`, `no host list for a state prelude`, `command list did not close`)** | Out of OS committed memory (`RAM + pagefile.sys`), common on 8 GB RAM or small/disabled pagefile. | Set a **32–40 GB manual pagefile on an SSD**, close browser/background apps, and run `.\Play-4GB-VRAM.cmd 8gb` (or `.\Play-4GB-VRAM.cmd` on 16 GB RAM). |
| **Black screen on first launch while audio plays** | Cold shader cache (`%LOCALAPPDATA%\VIctory\cache-pareto` empty) translating thousands of shaders on CPU. | Wait several minutes for initial compilation to finish, or precompile first with `.\target\release\victory.exe shaders "$env:VICTORY_GAME_DIR"`. |
| **Crash at startup on Windows 10 22H2 (`0x80070057`, `Unsupported bit-flag set (root signature flags c00)`)** | Windows 10's built-in `System32\D3D12Core.dll` is too old for SM 6.6 directly-indexed heaps. | Download x64 `D3D12Core.dll` from Microsoft's official NuGet package [`Microsoft.Direct3D.D3D12` 1.620.2](https://www.nuget.org/packages/Microsoft.Direct3D.D3D12/1.620.2) (or 1.614+) and place it at `target\release\D3D12\D3D12Core.dll` beside `victory.exe` (`victory.exe` delay-loads `d3d12.dll` and matches the `D3D12Core.dll` version automatically). |

## Credits & Community Thanks

Huge thanks to everyone who tested, reported logs, and shared optimizations that made **VIctory LITE v5** possible:

* **[@Dathinel](https://github.com/Dathinel)** ([`Dathinel/victory-4gb`](https://github.com/Dathinel/victory-4gb)) — for measuring and sharing the 41 `bvh_skinning` + 4 RT light-probe skip hashes (`rt_work_off_hashes.txt`) that cut ~40 ms/frame of GPU busy time on 4 GB VRAM cards.
* **[@dmmchh](https://github.com/dmmchh)** ([#4](https://github.com/vix0e0e/VIctory-LITE/issues/4)) — for detailed 16 GB RAM multi-run logs and OOM diagnostics.
* **[@BattleBruh098](https://github.com/BattleBruh098)** ([#5](https://github.com/vix0e0e/VIctory-LITE/issues/5)) — for testing and feedback on RTX 3050 4 GB VRAM.
* **[@vinicius0309](https://github.com/vinicius0309)** ([#2](https://github.com/vix0e0e/VIctory-LITE/issues/2)) — for the Windows 10 22H2 / RX 6600 report that led to the D3D12 Agility SDK delay-load fix.
* **[@MatiasNoble3](https://github.com/MatiasNoble3)** ([#1](https://github.com/vix0e0e/VIctory-LITE/issues/1)) and **[@sgsyun](https://github.com/sgsyun)** ([#3](https://github.com/vix0e0e/VIctory-LITE/issues/3)) — for early testing on 4 GB VRAM / 8 GB RAM and release feedback.
* Upstream & community forks: [`Marvisak/VIctory`](https://github.com/Marvisak/VIctory), [`codec-d/cool_fox`](https://github.com/codec-d/cool_fox), [`avatarmanz/VIctory-7900XTX`](https://github.com/avatarmanz/VIctory-7900XTX), [`fxceless/victory-fork`](https://github.com/fxceless/victory-fork), [`Belobug/VIctory-Belobug-AMD`](https://github.com/Belobug/VIctory-Belobug-AMD), [`crossducking/RAZDA4A-XEN`](https://github.com/crossducking/RAZDA4A-XEN), [`trustno1-coder/VIctory-NVIDIA`](https://github.com/trustno1-coder/VIctory-NVIDIA), and `RodriON VI`.

---

## Upstream README (`codec-d/cool_fox`)

### Run the codec_d Windows build

Download and extract the Windows x64 ZIP from the [private releases](https://github.com/codec-d/cool_fox/releases/latest). Open PowerShell in the extracted folder and point the launcher at your own complete Xbox dump.

```powershell
$env:VICTORY_GAME_DIR = 'D:\Games\MyDump'
.\Play-VIctory.cmd pareto-residency
```

The launcher selects Series S and the RTX-tested residency settings. It builds its shader cache locally under `%LOCALAPPDATA%\VIctory\cache-pareto`. Set `VICTORY_CACHE_DIR` to reuse an existing cache outside the checkout. Windows x64, an AVX2 CPU, and a Direct3D 12 GPU with shader model 6.6 and mesh shader support are required.

To build from this checkout, install the pinned Rust toolchain and the MSVC C++ build tools with a Windows SDK, then run `cargo build --release --locked -p victory`. The same launcher finds `target\release\victory.exe`.

## Credits

This is a tree of other people's work with more on top. The history is kept, and
commits taken from elsewhere name the commit and its author.

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and its
  contributors: the loader, the runtime services, the Direct3D 12 back end and
  the shader recompiler.
- **[codec-d/cool_fox](https://github.com/codec-d/cool_fox)** (`codec_d`): the
  Windows `pareto-residency` fork this repository directly builds upon.
- **[avatarmanz/VIctory-7900XTX](https://github.com/avatarmanz/VIctory-7900XTX)**:
  upstream AMD RDNA 3 performance fork (`VICTORY_THIN`, async submit, copy-queue
  uploads, relay/land).
- **[crossducking/RAZDA4A-XEN](https://github.com/crossducking/RAZDA4A-XEN)**
  (`RAZDA4A XEN`): `CardCpu::Cpu` host-heap backing, async `victory-sweep` /
  `victory-bury` threads, `VirtualAlloc(MEM_RESET)` physical page discard,
  `VICTORY_SEND_SPARE_MB`, `VICTORY_WINDOW_IDLE_MS`, `shared_twin_scratch`, and
  upstream `#2462` descriptor fix.
- **[fxceless/victory-fork](https://github.com/fxceless/victory-fork)**
  (`Hyphen`): the fork this family started from, and the people whose pull
  requests it carries.
- **[DexNom/VIctory](https://github.com/DexNom/VIctory)**: ray tracing fixes,
  cube gradients, sparse textures.
- **[Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD)**:
  the ambient light idea, pipeline workers, and work by romainhedouin.
- **[FQY55kai/ZJOU-VICTORY](https://github.com/FQY55kai/ZJOU-VICTORY)**.
- **[myokex/victory-amd](https://github.com/myokex/victory-amd)**: the guard over
  every view of a page (with Spexivus, joroyt and tightfall), and Joshua Odom's
  reads into title memory.
- **Geckomacabre** and **cxy0072019-sketch**: the texture read-back.
- **[XCL](https://github.com/ivall/xcl)** (GPL-2.0-only) was read for how the same
  title behaves under another layer; no code of it is here.
- This fork's changes were made with [Claude Code](https://claude.com/claude-code).

## License

GPL-3.0-or-later, as VIctory. See [LICENSE](LICENSE); the one file that is not
covered is named in [docs/asset-policy.md](docs/asset-policy.md).
