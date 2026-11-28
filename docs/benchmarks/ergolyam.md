# @ergolyam benchmarks

Run by [@ergolyam](https://github.com/ergolyam) on Linux with a Radeon RX 6600 8 GiB, Intel Xeon E5-2643 v3, and 32 GiB DDR4.

[Evidence directory](../../data/benchmarks/ergolyam/) · [Benchmark index](../benchmarks.md)

## 2026-11-29 · VIctory Series S startup on RX 6600

**Build and setup** VIctory [63bcca4](https://github.com/Marvisak/VIctory/commit/63bcca43c6a00a758510398fa43096ce7e4f7df0)
with Xbox title build 1.0.2.1, Fedora 45 rootless Podman, Linux
7.3.4-300.fc45.x86_64, and Mesa RADV 26.2.7. The Windows MSVC target
was built with Rust 1.98.1, clang-cl and lld-link 23.1.6, and the xwin
0.10.0 Windows SDK sysroot. Build commands were
`cargo build --locked --release -p victory --target x86_64-pc-windows-msvc -j 4`
and the same command with `--features diagnostics`.

**Display and runtime** Weston 15.0.1 ran as a headless 1920×1080
Wayland compositor with its GL renderer on the RX 6600. The RADV-only
Vulkan loader completed a 60-frame `vkcube --wsi wayland --c 60 --width 1920 --height 1080`
smoke test. Xvfb lacked DRI3. The title ran under Wine Staging 11.21
with GE-Proton11-14's VKD3D-Proton (`cae8353ed7959c4`) and DXVK DXGI DLLs
beside the executable. The isolated prefix and caches were writable by the
launch UID, which had read-only access to the original title files.

```sh
weston --no-config -B headless --fake-seat --width=1920 --height=1080 \
  --renderer=gl --socket=victory-wayland
# With this socket, the test prefix and the RADV ICD selected:
wine reg add 'HKCU\Software\Wine\Drivers' /v Graphics /d wayland /f
WINEDLLOVERRIDES='d3d12,d3d12core,dxgi=n' \
  VKD3D_FILTER_DEVICE_NAME='AMD Radeon RX 6600' \
  wine ./victory.exe run '<title executable>' --console series-s --execute
```

**Initial startup** The normal release build used a new title cache,
the console upscaler, and no scripted input or shader/pipeline prebuild.
DXVK and VKD3D-Proton selected the RX 6600. The first two frame counters
had no draws. Frame 4 had executed three draws, and by frame 256 the
latest interval reported 1,582 of 1,582 draws executed. One startup
interval reported 30.0 FPS and 33.3 ms mean frame time. The title raised
an unhandled breakpoint (`0x80000003`, RVA `0x4dcbc9d`) and exited with
status 3. Internal resolution was unmeasured. The D3D12 swapchain was
3840×2160 on the 1920×1080 compositor.

**Follow-up setup** The diagnostics build reused the existing prefix and
caches without offline prebuild. It used AMD's signed PC upscaler
from FidelityFX SDK 2.4.0, `VICTORY_WINDOW_MAX=1920x1080`,
`VICTORY_CRASH_BREAKPOINTS=1`, and
`VICTORY_KEYS=14:Enter,16:Enter,18:Enter,20:Enter,22:Enter,24:Enter,27:Enter,30:Enter,35:Enter,45:Enter,60:Enter`.
The upstream Series S path still lacks retail ray tracing. The host
FidelityFX 3.1.6 context requested 1280×720 render and 1920×1080 upscaler
output. This establishes the configured context size. Actual in-world
dynamic resolution has yet to be sampled. The D3D12 swapchain remained
3840×2160.

**Follow-up result** The run reached frame 2,048 and continued rendering
until the 120-second timeout. Frames 1,024 to 2,048 spanned 34.13 seconds,
or about 30 FPS at 20 draws and one dispatch per frame. The game world
was unverified. Per-frame timings were unavailable, so p95 was not
calculated. One-second sampling recorded 2.98 GiB peak VRAM, 21.5 GiB
minimum available host RAM, 35% peak GPU busy, 41 °C peak GPU junction,
and 49 °C peak CPU package temperature. CPU utilization and clocks were
not recorded by the sampler. The container exposed no kernel log.
[Telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-startup.csv)

**Visual check with warm startup caches** A repeat enabled local frame
capture and scheduled Enter every three seconds from 8 through 128
seconds after input started. The captures showed the startup video,
brightness setup and legal notices. The notices required D-pad
navigation to the Next row. The frame-256 cache totals were 13 shader
hits and zero misses, versus zero hits and 13 misses in the diagnostics
run above. Input and capture settings differed, so these runs do not
isolate a cold-versus-warm wall-clock change.

**Descriptor limit** VKD3D-Proton refused a shader-visible view heap that
needed 1,245,184 title slots before the runtime's extra slots. VIctory
fell back to a 1,000,000-slot heap, leaving just 934,464 slots available to
the title. The runtime logged title writes above that range. The visual
or functional effect of individual omitted slots was not measured.
The system exposed 256 MiB of CPU-visible VRAM out of 8 GiB. The local
VKD3D-Proton source gates its larger descriptor heaps on GPU upload-heap
support, making the one-million-slot path relevant on this host.

**Research context** REA identified the original executable as PE32+ AMD64
with 587 imports from 68 DLL groups, including the Xbox graphics runtime
and graphics helper DLLs. The read-only GDKX 10.0.26100.9661 metadata and
archive index locate the DirectStorage overview and Xbox BVH Builder
documentation for subsequent streaming and RT work.
[Wine compatibility investigation](https://github.com/Marvisak/VIctory/issues/844) · [FidelityFX SDK v2.4.0](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/releases/tag/v2.4.0)
