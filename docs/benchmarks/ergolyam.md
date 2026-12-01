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

### Startup breakpoint follow-up

On the same 63bcca4 runtime, two further frame-capture attempts and one
run without capture reproduced the release breakpoint at RVA
`0x4dcbc9d`, before story loading. The latest confirmed captured scene
among those repeats was the first-run subtitle setup at frame 1,000.
The upper stack frames matched the initial run, with one repeat taking
a different caller path below the first three frames.

GE-Proton11-14's Wine 11.0 reproduced the same breakpoint in a separate
prefix. The test installed the GE bundle's three built-in VKD3D
dependencies in the prefix, while using the same VKD3D-Proton D3D12 and
DXVK DXGI overrides beside VIctory. This run reached frame 256 and used
the FidelityFX 4.1.2 provider for the same configured 1280×720 input
and 1920×1080 output. The failure therefore reproduced across Wine
runtimes and PC upscaler providers. Its cause remains unverified.

The detached [Proton compatibility candidate 993dff8](https://github.com/Marvisak/VIctory/pull/994) also ran on Wine Staging 11.21 with the same native D3D12 and DXGI DLLs. It used its own title data and shader cache, the Series S profile, the console upscaler, and scripted Enter and D-pad inputs. The first run presented 2,048 logged frames and was stopped manually during the menu at about 154 seconds. A second run with a warm cache and frame capture raised the same guest breakpoint after frame 256. The sampled GPU junction stayed at or below 42 °C, and peak sampled VRAM in the longer run was 2.67 GiB. Neither run verified story loading or produced an in-world frame-time series.

Read-only GDB inspection through REA located the conditional branch to the
guest breakpoint. The guest append routine compares the requested byte
count with the remaining capacity before copying. In the recorded fault,
the request was 1,728 bytes and the remaining capacity was 80 bytes.
The caller chain initializes a 32 KiB stack-backed buffer before processing
the startup transition. Its ownership and the reason the serialized data
exceeds the available space still need runtime verification. The breakpoint
was preserved. REA evidence for the branch is
`ev_ce4c58d272b16b0bbdbe8c7d595604c93fa74ea3e3f0d3b64f6fc8525d16a50c`.

A follow-up distinguished the two buffers. The 32 KiB buffer stages a
packet on the stack. At the end of the scope, the guest selects a destination
through an indexed table, aligns its write cursor, and appends the packet.
The bounds check subtracts the destination cursor from the destination
capacity. All six recorded breakpoint contexts had a cursor of 98,224
bytes, 80 bytes remaining, and a 1,728-byte packet. This puts the
destination capacity at 96 KiB. Enlarging the stack buffer would therefore
leave the failing destination check in place. The table's consumer and
the condition that should drain or rotate the destination remain unknown.
REA evidence for the arithmetic is
`ev_a3bef51dd3d14fc7f5369c20525087a06a5f6b356dca9c42a30aba455c7442a2`.

### Matched startup with a container-local audio sink

The FXceless control reports associated the same stream failure with the
absence of a working Wine playback endpoint. We repeated the no-input
Series S startup on the RX 6600 at VIctory `63bcca4` using its diagnostics
build, Wine Staging 11.21, the same warm prefix and cache, PC FidelityFX,
and no frame capture. Weston used the same 1920×1080 virtual output. The
configured FSR input remained 1280×720. These startup runs used the
existing baseline RT behavior and did not exercise in-world RT.

The intervention started PipeWire, pipewire-pulse and WirePlumber as
the Wine UID in an isolated D-Bus session. It loaded a stereo 48 kHz
`module-null-sink` named `victory_null` with `pactl` and started the same
launch with `PULSE_SERVER=unix:$XDG_RUNTIME_DIR/pulse/native` and
`PULSE_SINK=victory_null`. The launcher removed the session bus address
and PID from the title environment. A preliminary run that inherited
the D-Bus session ended in a Weston segmentation fault after 3 seconds
and was excluded from the matched comparison.

| Audio endpoint | Outcome | Sampled peak VRAM | Peak GPU junction / CPU package |
| --- | --- | --- | --- |
| No Pulse socket | Guest breakpoint at about 23 s, last logged frame 256 | 2.98 GiB | 37 °C / 54 °C |
| Container-local null sink | 48 kHz Wine playback stream, logged frame 1,024, stopped at the 70 s launch cap | 2.98 GiB | 39 °C / 50 °C |

The audio run logged 512 startup frames in 17.07 seconds between the
frame 512 and 1,024 counters. These are aggregate startup intervals.
The comparison reproduced the audio dependency on a second GPU and
runtime configuration. It leaves the guest stream's internal consumer
unidentified.

[Independent FXceless control](gmankab/fxceless-startup-controls.md) ·
[Control telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-audio-control.csv) ·
[Audio telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-audio-null-sink.csv)

A follow-up reused the same audio route with scripted setup input and local
frame capture. It reached the first-run Rockstar legal terms screen by
frame 2,200. Frame 3,800 still showed the disabled confirmation control
with both boxes unchecked. I stopped the isolated Wine process at about
102 seconds. There was no logged guest breakpoint in this run.

### First Series S 3D submissions after setup

The `63bcca4` diagnostics build reused the container-local 48 kHz audio
route and warm startup cache. After first-run confirmation in the
isolated profile, it entered the loading transition and reached frame
6,033, the first frame where the runtime counted at least 500 draws
(727). Captures around this point remained black. The test therefore
confirms submission of the first 3D workload and leaves visibility
and player control unverified. The run used a 300-second limit and the
baseline's incomplete RT path. FidelityFX again reported a 1280×720
configured render size and a 1920×1080 upscaler target.

Wine's HLSL compiler rejected a raw UAV load in the indirect argument
clamp. One early 3D report averaged 2,050.6 ms per frame. It attributed
875.3 ms to copies and 90.8 ms to GPU time and reported 2,727 dropped
indirect operations. This was an aggregate interval while pipelines
were still being compiled, with 1,100 reported missing and 849 being
made. The one-second telemetry ended before the 3D interval, so its
temperature and memory samples cover startup and loading only.

### Wine indirect clamp retest

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `d6df981` built the argument clamp with structured word buffers
and an explicit root signature, preserving the source buffer and the
ordered work budget. The Windows MSVC diagnostics build and all six
`indirect::tests::` GPU tests passed under Wine Staging 11.21, with VKD3D-Proton
selecting the RX 6600 on RADV 26.2.7.

The run command was `wine victory-indirect.exe run <title> --console series-s --execute`
with a 300-second command cap, the working local audio route, the
approved first-run profile, warm startup caches, windowed headless
Weston, 1080p output and the same 720p configured FSR input. Diagnostics
captured the first 3D frame and offsets of 3 and 10. This build used the
baseline's incomplete RT path.

The first 3D submission was logged at frame 3,653 with 7,269 draws.
Its capture showed the opening title card. Both later captures were
black. The previous argument-clamp compile error was absent. Host
pipeline creation and missing root views continued to cause drops. An
early 3D interval reported 3,170.6 ms/frame, including 1,616.7 ms for
copies and 179.0 ms GPU time. Other intervals varied substantially
while pipelines were still compiling. These figures do not measure
controllable gameplay or a speed-up. The process exited with status
137 after about 252 seconds, before the command cap. The container
reported no OOM kills.

Across 246 telemetry samples, VRAM peaked at 4.44 GiB, available host
RAM stayed above 13.1 GiB, and sampled GPU busy peaked at 78%. GPU
junction reached 42 °C and CPU package reached 56 °C.
[Telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-indirect-clamp.csv)

### 2026-11-29 · Partial shader warm-up and Series S intro profiling

**Run by** [@ergolyam](https://github.com/ergolyam)

**Build and setup** VIctory `d6df981b046130153e572652c28458ac8409f095`
on Fedora 45 rootless Podman with Wine Staging 11.21, VKD3D-Proton
`cae8353ed7959c4` and RADV 26.2.7. DXGI identified the RX 6600
(NAVI23). The Series S test retained the build's incomplete RT path.
Headless Weston and the FSR output ran at 1920×1080. FidelityFX reported
a configured internal render size of 1280×720. Per-frame dynamic scale
and retail RT parity were unverified.

**Cache preparation** Two sequential runs of
`wine victory-indirect.exe translate --cache --pipelines --jobs 4`
used `shaders.rpf`, `game_scarlett_master.exe`, `XboxBvhBuilder.dll`
and `amd_fidelityfx_upscaler_xbox.dll` as input, starting from the
existing Wine profile cache. Each stopped at its 190-second limit.
The last progress report of the second pass had reached entry
24,406 of 26,503 in `shaders.rpf` with 22,430 cache hits, 1,350 new
translations and 14 new refusals in that pass. The entry count includes
duplicates. Both passes were still in shader translation at their
last report, before offline pipeline creation.

**Workload** Reused the same prefix, its approved first-run profile,
and the working 48 kHz null sink. Ran
`wine victory-indirect.exe run <title> --console series-s --execute`
with a 220-second cap, scripted Enter every 10 seconds between
36 and 156 seconds, capture at the first heavy 3D submission and
offsets 3, 10 and 30, and `victory_gpu::copystat=info` in
`VICTORY_LOG`. The offline shader cache was partially warm and the
in-run pipeline cache was retained from earlier testing.

**Result** The first heavy submission had 1,589 draws at frame 3,666.
Captured frames 3,666 and 3,676 were black. Frame 3,669 showed the
opening title card. The command stopped with status 124 at the
scheduled cap. There was no logged device removal or container OOM
kill. The run verified the title-card transition only. The renderer's
aggregated intro counters cannot establish gameplay FPS or p95 frame
time, and the added diagnostics and uncontrolled pipeline cache state
prevent a direct speed comparison with the previous intro run.

| Intro interval | Mean frame time | Preparation | Buffer copies within preparation | GPU | Copy-back |
| --- | ---: | ---: | ---: | ---: | ---: |
| First heavy report | 12,134.9 ms | 10,607.9 ms | 2,974.7 ms | 354.0 ms | 1,053.8 ms |
| Last complete report | 2,371.3 ms | 1,500.3 ms | 1,250.0 ms | 162.0 ms | 675.6 ms |

The last report counted 8,206 requested shadow refreshes per frame and
about 6,009 MB checked by the watch path, with about 5,781 MB unchanged.
Time charged to watch checks was 890.8 ms/frame. The report counted
1,093 operations dropped without a host pipeline or usable binding,
760 host pipelines in progress and 1,062 dropped indirect operations
per frame. The root view offset failures persisted, including compute
shader `3b90165a77d95cdf`. Counters from nested or concurrent work
overlap and requested bytes can count the same range repeatedly.

Whole-run telemetry contained 217 samples. Mean machine-wide CPU busy
was 32.4%, median GPU busy was 2%, and the GPU peaked at 99% busy.
Minimum available RAM was 13.18 GiB and VRAM peaked at 4.46 GiB.
Peak CPU package and GPU junction temperatures were 57 °C and 45 °C.
Median sampled CPU mean clock was 2.98 GHz and the observed peak GPU
core clock was 2.60 GHz.

[Shader warm-up telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-shader-warmup.csv) ·
[Resumed shader warm-up telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-shader-warmup-resume.csv) ·
[Intro telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prewarmed-intro.csv)

### 2026-11-29 · Synthetic BVH intersection check on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

On the same `d6df981` revision and Wine/RADV stack, built
`cargo test --target x86_64-pc-windows-msvc -p victory-shader --features host --no-run -j 4`
and ran the resulting shader test executable with
`emit::bvh_tests:: --nocapture --test-threads=1` under Wine, with the
RX 6600 selected and a 90-second cap. All 14 selected cases passed in
2.99 seconds of harness time. The three GPU tests compared translated
intersection output with the CPU reference, including 64-bit node
addresses and reads through the title-memory page table. Standalone
DXIL validation was skipped because `dxil.dll` was unavailable. DXGI
returned the same hardware adapter for the WARP request, so this was
one tested GPU backend.

REA's import-table inspection of the title's 68 DLL descriptors found
seven imports from the shipped BVH builder, including the batch
build, prebuild information, copy and rehydrate interfaces. GDKX
10.0.26100.9661's BVH builder and extended batch descriptor references
describe a batched path with Xbox-specific build options. The fixture
covers node intersection. Runtime builder dispatch, writes into title
memory, rehydration and final RT output still require title validation.

### 2026-11-29 · Pipeline library creation and reuse under Wine

**Run by** [@ergolyam](https://github.com/ergolyam)

On the same Fedora/Wine/RADV stack, a third offline pass on `d6df981`
used the previous four inputs with `translate --cache --pipelines --jobs 8`
and a 250-second cap. It reached all 25,985 distinct shader containers
in 22.9 seconds with 23,967 prior cache hits, 2,004 new translations
and 14 new refusals. The pipeline pack had 25,471 graphics and 2,693
compute records. The build could not create an empty application
pipeline library. At its last progress report it had compiled 1,052
pipelines and loaded zero from that library.

The generated D3D12 binding supplied a non-null pointer for an empty
blob. The VKD3D-Proton revision used in the run rejects this combination
with `E_INVALIDARG`. VIctory `6c6e1f88d6626affab4a46dedc3d530dc1842868`
passes a null pointer with zero length and logs errors from empty
library creation. The MSVC diagnostics build, asset policy, and 12
selected library tests reported success. The new RX 6600 fixture
created an empty library, serialized it and verified that the same
blob could be opened again.
[VKD3D-Proton source](https://github.com/HansKristian-Work/vkd3d-proton/blob/cae8353ed7959c448ac976342052de1ec2b81715/libs/vkd3d/cache.c#L2534) ·
[D3D12 library contract](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12device1-createpipelinelibrary)

The same prebuild command with `--jobs 4` and a 120-second cap on the
fixed build found all 25,985 shader containers in the cache in 12.8
seconds. The first checkpoint wrote a 440-byte application library
after creating five pipelines. A new title launch of the same build
opened that file, then saved the startup pipeline it created.
Both offline processes ended with exit code 3 and `terminate called
without an active exception` before their time limits, with no
container OOM kill. The reason for termination is unresolved. This
establishes library persistence between commands. The offline passes
used different concurrency and warm-cache states, and no FPS comparison
is based on them.

| Offline pass | Last telemetry second | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Earlier build, 8 workers | 136 | 62.3% | 8% | 23.32 GiB | 118 MiB | 64 / 38 °C |
| Fixed build, 4 workers | 20 | 25.7% | 1% | 24.46 GiB | 197 MiB | 51 / 37 °C |

Median sampled CPU clocks were 3.59 and 2.78 GHz respectively, with a
peak sampled GPU clock of 800 MHz in both passes. Offline PSO creation
has no rendered scene, RT state or render resolution.

[Earlier prebuild telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prebuild-no-library.csv) ·
[Fixed prebuild telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-prebuild-library-fixed.csv)

The `6c6e1f8` title run used the same 220-second command cap, Series S
launch, input schedule, diagnostics and render configuration as the
partial-warm-up run. It began with the fully scanned shader cache and
the small library written by the interrupted offline build.
It reached its first heavy submission at frame 3,499 with 6,688 draws.
The 1,920×1,080 capture at frame 3,502 showed the title card. Frame
3,499 was black and frame 3,509 was nearly black, with no visible
scene geometry. The FSR internal size was configured at 1,280×720.
The incomplete RT path was unchanged.

Before the cap, VIctory saved a 208,376-byte library and an early-use
list of 1,508 title pipeline keys. It counted 1,084 host pipelines
created, 60 loads from its library and 1,327 shader-cache hits with
zero new shader translations. The load counter includes any reuse
within the process. Root view offset failures and dropped indirect
operations persisted. The last complete intro interval reported
2,022.5 ms/frame, with 982.9 ms of preparation and 811.4 ms of copy-back.
These counters do not cover controllable gameplay. The sample starts
from a different shader and pipeline cache state than the earlier
title run.

The command exited at the cap with status 124. The 218 samples showed
28.6% mean system-wide CPU busy, 69% peak GPU busy, 13.59 GiB minimum
available RAM and 4.56 GiB peak VRAM. Peak CPU package and GPU junction
temperatures were 56 °C and 42 °C. Median sampled CPU mean clock
was 3.01 GHz and peak sampled GPU core clock was 1.55 GHz. The run
logged no device removal or container OOM kill.

[Intro telemetry with the library fix](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-pipeline-library-intro.csv)

Two subsequent starts reused the 1,508-key early-use list and library.
The first logged stack overflows in `victory-pipelines` workers and
exited with status 3 after frame 32. A second launch with
`RUST_MIN_STACK=16777216` loaded the library and logged nine loads in
its first checkpoint, then hit the same worker failure around frame
32. Both used the same executable, Series S configuration, and
display/audio setup. The second inherited files saved by the first,
so the cache contents were not held fixed. The test establishes a
failure on warm startup and leaves the faulting call chain and its
relationship to the offline abort unverified.

A follow-up kept the same VIctory `6c6e1f8` executable and GE-Proton
VKD3D-Proton `cae8353ed` libraries. It set `VICTORY_CACHE_DIR` to a
separate copy of the image cache, shader cache and 208,568-byte host
pipeline library, with no early-use list at launch. The run otherwise
kept the Series S settings, 220-second command cap, input schedule
and capture settings above. VIctory reported zero early keys and
loaded the copied library. The host FidelityFX context reported
1280×720 for render and 1920×1080 for output. The incomplete RT path
was unchanged.

The process survived startup and reached its first heavy submission
at frame 3,697 with 807 draws. The capture was black. Worker stack
overflows recurred around this transition and the command ended with
status 3 after about 185 seconds. The last library checkpoint counted
1,141 loads and 125 newly created host pipelines. The 181 telemetry
samples showed 26.7% mean machine-wide CPU busy, 34% peak GPU busy,
14.35 GiB minimum available RAM, 4.15 GiB peak VRAM, 54 °C peak CPU
package and 42 °C peak GPU junction. Median sampled CPU mean clock
was 2.91 GHz and peak sampled GPU core clock was 1.42 GHz. The
container reported no OOM kill. Removing the early-use list delayed
the failure until the intro rendering workload requested more pipelines.
Game-world FPS and frame-time percentiles were unverified.

Wine SEH diagnostics from a separate warm start placed the same
exception in three worker threads at `d3d12core.dll+0x28c2fb`. REA
mapped the site to a register save in the prologue of a function with
recursive calls and control flow matching the pinned DXIL-SPIRV
version's common-dominator traversal. The shipped DLL is stripped,
so the source match is an inference. Upstream VKD3D-Proton subsequently
removed the legacy structurizer.
[Follow-up telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-library-without-early-list.csv) ·
[Pinned DXIL-SPIRV implementation](https://github.com/HansKristian-Work/dxil-spirv/blob/34f0ff845eb7f1ca76ca8df5d1593d6913f19e9c/node.cpp#L389) ·
[Upstream structurizer change](https://github.com/HansKristian-Work/vkd3d-proton/commit/71cae091b06571e51446cf2a937f0b04c237c04d)

### 2026-11-29 · VKD3D-Proton structurizer comparison on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `6c6e1f8` ran with freshly built x64 D3D12 DLLs from upstream
VKD3D-Proton `71cae091`, including DXIL-SPIRV `b540c8a`. The build
used the upstream Meson Windows cross file, release build type and
`ninja -j 4` in Fedora 45. Wine Staging 11.21, DXVK DXGI and RADV
26.2.7 remained the same. All 12 cases of `pipeline::library::tests::`
passed on the RX 6600. The earlier GE-Proton run without the early-use
list provided the application baseline. The new driver used a
separate driver cache, and the new D3D12 runtime rejected the old
application library with `0x887e0002`.
[VKD3D-Proton revision](https://github.com/HansKristian-Work/vkd3d-proton/commit/71cae091b06571e51446cf2a937f0b04c237c04d) ·
[DXIL-SPIRV revision](https://github.com/HansKristian-Work/dxil-spirv/commit/b540c8a2484eecc7c2155994c806bbd8a8706f41)

The runs used the same Series S command, 220-second cap, input and
capture schedule. With the 1,508-key early list, one run reached
frame 128. It created the 1280×720 FidelityFX context for 1920×1080
output, then ended with exit code 3 and the C++ termination message.
A repeat with `WINEDEBUG=-all,+seh,+module` reproduced exit code 3.
Neither run recorded the earlier worker stack overflow. The C++
termination call site remains unresolved.

A third run copied the new-driver caches and library into a separate
directory without its early-use list. It opened the 440-byte
library and reported zero early keys. The first heavy submission
was frame 3,584 with 592 draws. The captures from frames 3,584 and
3,587 showed a black frame and a blank letterboxed frame. The process
ran to the 220-second cap and exited with status 124, without a
logged stack overflow, device removal or container OOM kill. Its last
checkpoint counted 1,390 host pipelines compiled and 93 loaded.
One heavy interval reported 3,567.2 ms per frame, 2,581.6 ms preparing,
355.0 ms on the GPU and 607.2 ms copying back. It reported 1,839
drops without host pipelines and 275 indirect drops per frame.
The game had reached intro rendering, with no confirmed controllable
gameplay or gameplay frame-time percentiles.

The normal FidelityFX context and incomplete RT path were unchanged.
The D3D12 depth converter still failed in Wine's HLSL compiler because
it read an unordered byte-address buffer with `Load`.

| Launch | Samples | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Early list | 15 | 34.9% | 7% | 22.09 GiB | 0.70 GiB | 59 / 39 °C |
| Early list, SEH trace | 8 | 22.9% | 9% | 23.20 GiB | 0.70 GiB | 50 / 38 °C |
| Without early list | 217 | 30.6% | 99% | 11.90 GiB | 6.25 GiB | 58 / 45 °C |

Median sampled CPU mean clocks were 2.73, 2.54 and 2.90 GHz
respectively. Peak GPU core clocks were 0.96, 0.70 and 2.60 GHz.
The runs used changing cache contents and different diagnostics.
They support a stability comparison through the intro and leave
performance improvement unmeasured.

[Early-list telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-story.csv) ·
[SEH telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-seh.csv) ·
[Telemetry without the early list](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-current-no-early.csv)

### 2026-11-29 · Wine depth converter and interrupted title launch

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `6f1fe9b0fb097a7a11f02e11442318db9267b324` uses a structured UAV
for the depth twin converter and serializes the converter's root
signature separately from its shader. The three `twin::tests::`
cases passed with the RX 6600 and VKD3D-Proton `71cae091`. The GPU
roundtrip test verified 16-bit UNORM and float conversion in both
directions across odd-width rows and preserved the padding outside
the written words.

The title run used `wine victory-depth-converter.exe run <title>
--console series-s --execute`, with the same input, capture, Wine,
DXGI and RADV configuration as the previous comparison. It copied the
440-byte application library and warm shader and driver caches into
a separate directory with zero early keys. The host FidelityFX
context reported 1280×720 render and 1920×1080 output. The incomplete
RT path remained the same.

The command ended with status 137 after about 155 seconds,
before its 300-second cap. The last numbered capture was frame 3,200.
The log did not reach the first heavy scene, leaving validation of
the depth fix in the title pending. It reported no device removal
and the container reported no OOM kill. The reason for the external
termination was unresolved. Across 151 samples, mean machine-wide
CPU busy was 24.5%, peak GPU busy 33%, minimum available RAM
14.99 GiB and peak VRAM 3.02 GiB. CPU package peaked at 54 °C and
GPU junction at 43 °C. Median sampled CPU mean clock was 2.89 GHz
and the peak sampled GPU core clock was 1.27 GHz.

[Launch telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-depth-converter-launch.csv)

### 2026-11-29 · Root constant binding and typed image compiler failure

**Run by** [@ergolyam](https://github.com/ergolyam)

VIctory `1641ef075917533707a822a053de677a861c63b8` corrects a command
binding bug. Dword 4 selects the synthetic view offset only on a
root descriptor. The same index in root constants remains a constant.
Its focused regression test passed under Wine.

The title was launched as `wine victory-root-offset.exe run <title>
--console series-s --execute` using VKD3D-Proton `71cae091`, the same
Wine, DXGI and RADV stack, and a 300-second cap. It used the same
input and capture schedule, a copied shader/driver cache and a
440-byte pipeline library with zero early keys. FidelityFX reported
1280×720 for render and 1920×1080 for output. The incomplete RT implementation
remained the same.

The first heavy submission was frame 3,903 with 5,046 draws. The first
capture showed the opening title card and frame 3,906 was nearly
black. The earlier run logged 41 aggregated drop reports for the
root-view offset check. There were zero such reports in this launch,
and there was no reported depth conversion compile error. A heavy
report showed 5,829 ms/frame, 3,948 ms preparing, 235 ms on the GPU
and 1,532 ms copying back. Pipelines still in creation and indirect
commands without a host pipeline accounted for logged drops. Exit
code 3 followed the C++ termination message after about 207 seconds.
Controllable gameplay and gameplay frame-time percentiles remained
unverified.

Two diagnostic repeats used the same title executable and the
1,508-key early-use list. A local VKD3D-Proton build installed a
C++ termination handler that recorded module-relative return
addresses. A second diagnostic build also logged the active DXIL
shader hash and typed-load operand metadata, with shader dumps
retained privately. Both runs reached startup presentation and
exited with status 3. REA resolved the driver stack through
`emit_texture_load_instruction` and `fixup_load_type_typed` to
`LLVMBC::Type::getIntegerBitWidth`. The latter received a float
type while the UAV component metadata was U64. The driver logged
an invalid type cast after starting shader `6f949fa69504e169`.
[Compiler type fixup](https://github.com/HansKristian-Work/dxil-spirv/blob/b540c8a2484eecc7c2155994c806bbd8a8706f41/dxil_converter.cpp#L6272)

| Launch | Samples | Mean CPU busy | Peak GPU busy | Minimum available RAM | Peak VRAM | Peak CPU / GPU junction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| No early keys | 202 | 27.3% | 92% | 12.29 GiB | 4.30 GiB | 57 / 44 °C |
| Early list with stack trace | 12 | 49.7% | 12% | 21.30 GiB | 0.98 GiB | 56 / 40 °C |
| Early list with shader trace | 18 | 34.9% | 6% | 20.56 GiB | 1.49 GiB | 53 / 39 °C |

Median sampled CPU mean clocks were 2.90, 3.46 and 3.19 GHz
respectively. Peak sampled GPU clocks were 1.85, 0.70 and 0.80 GHz.
No container OOM kill was reported. These runs used different
diagnostics and cache states and do not establish an FPS gain.

[Root binding launch](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-root-offset-story.csv) ·
[Stack trace launch](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-termination-story.csv) ·
[Shader trace launch](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-vkd3d-termination-hash-story.csv)

VIctory `7d18981fdd91a0c860efec899a8c01507c2f5a6a` now keys cached
DXIL handles by both resource annotation words. A float texture load
and a 64-bit image atomic could otherwise share a handle carrying
the integer annotation. The focused mixed-annotation lowering
test passed under Wine. The separate 64-bit image atomic fixture
passed on the RX 6600, as did the MSVC diagnostics build and asset
policy checks.

The first launch of `wine victory-typed-handle.exe run <title>
--console series-s --execute` stopped when headless Weston faulted,
before the first presented frame. The retry changed the Wayland
socket name, reused the 1,508 early keys and copied driver cache,
and started with an empty VIctory translation cache for this build.
The RX 6600 run reached frame 256 without the typed-load termination
seen on the previous build. Its last recorded library checkpoint
reported 346 newly made pipelines, 8 loads, 1,222 early starts and
363 shader translations. The preceding checkpoint showed both
lane-mask shader refusals. FidelityFX still reported 1280×720 render
and 1920×1080 output with the incomplete RT path.

The command ended with status 137 after about 28 seconds, before its
300-second cap. The container reported no OOM kill. The cause of the
early stop remains unresolved. This sample covers startup only.
The 28 samples showed 46.2% mean machine-wide CPU busy, 61% peak GPU
busy, 20.39 GiB minimum available RAM and 2.98 GiB peak VRAM.
Peak CPU package and GPU junction were 56 and 38 °C. Median sampled CPU
mean clock was 3.43 GHz and peak GPU core clock was 2.55 GHz.

[Compositor failure telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-story.csv) ·
[Startup retry telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-retry.csv)

The next launch used the same `7d18981` executable and command,
with a separate copy of the shader and driver caches and the
66,488-byte pipeline library from the retry. It started with
zero early keys. The input and capture schedule, output and
internal render size, and incomplete RT path were unchanged.
It reached the first heavy presentation at frame 3,612 with
2,677 draws. The capture showed the opening title card.
Frames 3,615 and 3,622 were black.

The previous application build terminated during intro rendering
with a typed-load compiler error. This launch ran to the
300-second cap and exited with status 124. It logged no compiler
termination, device removal or container OOM kill. A late
intro report showed 5,908.9 ms/frame, including 3,378.3 ms
preparing, 297.2 ms on the GPU and 1,894.6 ms copying back.
It logged 87 dropped operations without a host pipeline and
250 indirect drops per frame, with 44 pipelines still being
made. Earlier reports also logged exhausted dynamic table slots.
The final library checkpoint reported 1,047 newly created
pipelines and 413 loads. No scene geometry or player control
was confirmed. These samples do not measure gameplay FPS or
a gameplay frame-time percentile.

Across 295 samples, mean system-wide CPU busy was 34.8% and peak GPU
busy was 95%. Minimum available RAM was 12.37 GiB and peak VRAM
was 5.38 GiB. CPU package and GPU junction peaked at 58 °C and
42 °C. Median sampled CPU mean clock was 3.08 GHz and peak sampled
GPU core clock was 2.60 GHz.

[Five-minute intro launch telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-typed-handle-no-early.csv)

### 2026-11-29 · Offline shader and pipeline warm-up

The diagnostics build `7d18981fdd91a0c860efec899a8c01507c2f5a6a`
ran on Wine Staging 11.21 and VKD3D-Proton `71cae091b06571e`
with the same Radeon RX 6600 and RADV 26.2.7 as the five-minute
Series S launch. The offline tool reused that run's shader cache,
267,512-byte host pipeline library, driver cache and 1,544 early keys.
The launch account had read-only access to the original files.

```sh
wine ./victory-typed-handle.exe translate --cache --pipelines --jobs 8 \
  '<dump>\shaders.rpf' '<dump>\game_scarlett_master.exe' \
  '<dump>\XboxBvhBuilder.dll' '<dump>\amd_fidelityfx_upscaler_xbox.dll'
```

The translation pass finished in 287.5 seconds. Of 25,985 distinct
containers, 1,781 hit the cache, 23,977 translated, and 227 were
refused. The shader cache occupied 1,332 MiB when that pass finished.
The tool then began preparing the shader pack's pipeline records,
prioritizing keys observed in the previous title launch. At the last
progress report, it had processed 2,640 of 27,160 remaining records.
The last persisted library checkpoint was 499,832 bytes and reported
1,210 pipelines made and 1,428 found in the library. The 420-second
command cap ended the process with status 124 during pipeline warm-up.
There was no device removal or container OOM kill in the recorded run.

Across 409 one-second samples, mean system CPU busy was 65.5%, peak GPU
busy was 0%, minimum available RAM was 22.74 GiB, and peak VRAM was
0.29 GiB. Peak CPU package and GPU junction were 67 °C and 39 °C.
Median CPU mean clock was 3.59 GHz and peak GPU clock was 0.80 GHz.
The offline tool did not present frames. RT, render resolution and
frame-time metrics do not apply to this workload.

[Offline warm-up telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-shader-pipeline-warm.csv)

### 2026-11-29 · Opening street with the prewarmed cache

The same `7d18981` diagnostics executable, Wine prefix and VKD3D-Proton
build ran on the RX 6600 with a copy of the offline warm-up caches.
It loaded a 499,832-byte pipeline library and 1,544 early keys.
The five-minute launch without early keys is the reference. Both runs
used `wine ./victory-typed-handle.exe run '<title executable>' --console series-s --execute`,
headless Weston GL at 1920×1080, `VICTORY_WINDOW_MAX=1920x1080`,
`VICTORY_CRASH_BREAKPOINTS=1`, Enter at 36 through 156 seconds in
10-second steps, and world-relative captures at 0, 3, 10 and 30.
FidelityFX initialized a 1280×720 maximum render size and a 1920×1080
upscaler output. The PNGs are 1920×1080. The initial D3D12 swapchain was
3840×2160, and per-dispatch internal sizes were unmeasured. The title
still used VIctory's incomplete Series S ray tracing path.

Approximately three minutes after the device initialized, frame 3,866
had 6,814 draws with zero drops and zero pending pipeline builds. That
capture was black. Frame 3,869 showed a dark vehicle close-up, and
frame 3,876 showed an outdoor street with a character, a vehicle and
buildings. The run used no movement or camera input, so the captures
establish visible in-engine rendering. Player control and Series S
visual parity remain unverified. Captures are retained locally.

The last cache checkpoint recorded 48 pipelines made, 1,590 loaded
and zero in-run shader translations. Fifteen reported intervals with
at least 1,000 draws per frame ranged from 2,238.3 to 12,526.8 ms/frame.
Later intervals still dropped work because dynamic descriptor slots
were exhausted, even with zero pending builds. One such interval
reported 3,256.4 ms preparation, 375.8 ms GPU time and 578.5 ms copy-back,
with 136 draw/dispatch drops and 374 indirect drops per frame. Both runs
reached the 300-second cap and returned status 124. The sampled scenes
and work counts differ, so these intervals do not establish a matched
FPS gain or a gameplay p95. No device removal or container OOM kill
was recorded in the warm run.

Across 294 samples, mean system CPU busy was 23.1%, peak GPU busy was
99%, minimum available RAM was 12.93 GiB, and peak VRAM was 6.15 GiB.
Peak CPU package and GPU junction were 60 °C and 48 °C. Median CPU mean
clock was 2.87 GHz and peak GPU clock was 2.60 GHz.
[Warm launch telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-opening-street-warm.csv)

A separate headless synthetic D3D12 probe ran with the same Wine and
VKD3D-Proton build on the RX 6600. `D3D12_FEATURE_D3D12_OPTIONS19` returned
1,000,000 shader-visible view slots. Creating a CBV/SRV/UAV heap of
exactly 1,000,000 succeeded. Requests for 1,310,720 and 2,097,152 failed
with `E_INVALIDARG`. VKD3D-Proton selected its small-BAR memory path.
At that cap, VIctory's fallback reserves 65,536 slots for transient
views and leaves 934,464 slots addressable directly by the title.
The probe establishes the host constraint. The effect of increasing
capacity in the street scene remains unmeasured.
[VKD3D-Proton descriptor limits](https://github.com/HansKristian-Work/vkd3d-proton/blob/71cae091b06571e51446cf2a937f0b04c237c04d/libs/vkd3d/device.c#L9220)

### 2026-11-29 · Opening cinematic input probe and descriptor capacity

The `7d18981` Series S build repeated the preceding launch with a copy
of its final cache, the same RX 6600 driver stack, and a 420-second cap.
The launch used `wine ./victory-typed-handle.exe run '<title executable>'
--console series-s --execute`. In addition to the original Enter inputs,
`VICTORY_KEYS` held `L` at 220–240 s, `J` at 248–268 s, `W` at 278–300 s,
and `S` at 315–335 s relative to input initialization. Pulses repeated
every 0.1 s to overlap the 0.2 s hold. These keys map to opposing camera
and movement stick directions. World-relative captures were scheduled at
0, 3, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 70, 80, 90 and 100.

Frame 3,902 showed the character from behind outdoors. Frame 3,907
showed a scripted close-up during the opening cinematic. The process
stopped with status 137 after 237 seconds, before the opposite camera
and movement phases. The wrapper reported a killed process. There was
no logged container OOM kill or device removal, and the cause remains
unresolved. Player control remains unverified.

Seven heavy interval reports ranged from 2,286.8 to 7,199.5 ms/frame.
The last averaged 5,002.0 ms/frame with 3,084.7 ms preparing, 346.8 ms
on the GPU and 1,410.6 ms copying back. The report included 200 drops
without a host pipeline and 598 indirect drops per frame, with zero
pipelines still being made. Detailed drop reports included exhausted
dynamic tables and root views. The FidelityFX context remained at
1280×720 maximum render size and 1920×1080 output. Actual per-dispatch
sizes were unmeasured. Retail ray tracing was still incomplete.

Across 231 samples, system CPU averaged 25.4% busy, peak GPU busy was
96%, minimum available RAM was 12.39 GiB and peak VRAM was 6.66 GiB.
CPU package and GPU junction peaked at 55 °C and 45 °C. Median CPU mean
clock was 2.88 GHz, and peak GPU clock was 2.60 GHz.
[Input probe telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-cinematic-input-probe.csv)

A separate VKD3D-Proton test build based on `71cae091b06571e` added
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`. The opt-in raises the small-BAR
shader-visible CBV/SRV/UAV cap to at most 2,097,152 slots when the Vulkan
`VK_EXT_descriptor_heap` resource heap supports it. Upload memory
selection stays the same. RADV reported the extension active on the
RX 6600. This was a local driver experiment with no host changes.

The headless `descriptor-index-fixture.exe` took the requested slot
count as its only argument. It created two live shader-visible heaps,
placed one raw UAV in the last slot of each, dispatched a synthetic
Shader Model 6.6 compute shader once per heap and verified the two
readbacks. The fixture used DXC `v1.9.2609`, the RADV-only ICD, and
`VKD3D_SHADER_CACHE_PATH=0`. Frame timing, RT and resolution do not
apply to this fixture.

| Driver mode | Reported limit | Last slot tested in both heaps | Readback |
| --- | ---: | ---: | --- |
| Original driver | 1,000,000 | 999,999 | Both values matched |
| Test driver, opt-in disabled | 1,000,000 | 999,999 | Both values matched |
| Test driver, opt-in enabled | 2,097,152 | 2,097,151 | Both values matched |

These results establish that the higher resource-heap index works on
this RX 6600. The title's output and frame time with the opt-in are
separate measurements.
[VKD3D-Proton cap implementation](https://github.com/HansKristian-Work/vkd3d-proton/blob/71cae091b06571e51446cf2a937f0b04c237c04d/libs/vkd3d/device.c#L9220) · [DXC v1.9.2609](https://github.com/microsoft/DirectXShaderCompiler/releases/tag/v1.9.2609)

### 2026-11-29 · Opening cinematic with the larger resource heap

The same `7d18981` title executable ran with the experimental
`71cae091b06571e` VKD3D-Proton build and
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`. It started from another copy of
the input probe's starting cache, including its 509,048-byte pipeline
library and 1,622 early keys. It used the same command, Series S
profile, scripted keys, capture offsets, Weston output and 420-second
cap as the input probe. The test driver also included local compiler
diagnostics. The FidelityFX maximum render size was 1280×720 and
captures were 1920×1080. The actual per-dispatch internal size was
unmeasured, and the Series S RT path remained incomplete.

The original input run logged 240 per-cause lines reporting exhausted
dynamic views or tables. The larger heap run logged zero such lines
through the entire 420 seconds. Both runs still reported two compute
shader translation refusals when a shader read a lane mask as data.
The experimental run reached later shots of the opening cinematic,
including the scene around the car and the dawn transition in frame
3,733. Camera and character control were unverified. The run ended
at the cap with status 124. No device removal or container OOM kill
was recorded.

Across 26 interval reports with at least 1,000 draws per frame, mean
frame times per interval ranged from 1,333.7 to 9,333.9 ms. The
1,333.7 ms interval included 825.9 ms of CPU preparation, 275.6 ms on
the GPU and 225.8 ms of copy-back, with one pipeline-related drop and
zero indirect drops per frame. The final cache checkpoint recorded 180
pipelines made, 1,711 loaded and zero shader translations. The differing
scenes, draw counts and launch durations limit this comparison to the
observed descriptor failures and rendering milestones. Gameplay FPS
and frame-time percentiles remain unmeasured.

Across 411 samples, mean system CPU busy was 23.9%, peak GPU busy was
99%, minimum available RAM was 11.66 GiB and peak VRAM was 6.85 GiB.
CPU package and GPU junction reached 56 °C and 48 °C. The median CPU
mean clock was 2.83 GHz, and the peak GPU clock was 2.60 GHz.
[Large heap launch telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-large-heap-cinematic.csv)

### 2026-11-29 · Measured internal size in the opening cinematic

VIctory `aa54e042c4abc5b2847a11aea1b6fe3c40b1103b` added a debug event
after each successful host FidelityFX dispatch. The Windows diagnostics
build, three FidelityFX unit tests and the host upscaler readback test on
the RX 6600 passed. The title used the prior larger-heap run's cache, the
same experimental VKD3D-Proton build and Series S profile, and
`VICTORY_LOG` with `victory_hle::modules::fidelityfx=debug`. The launch
command was `wine ./victory-typed-handle.exe run '<title executable>'
--console series-s --execute`, with a 540-second cap and
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`.

The first attempt ended with a headless Weston GL segmentation fault
before presentation. A repeat with a new Wayland socket captured the
opening cinematic and recorded 60 successful FidelityFX dispatches.
All 60 reported 1280×720 actual render input and 1920×1080 requested
upscale output. The PNG captures were 1920×1080. This measures internal
size for the sampled cinematic. Retail Series S ray tracing remained
incomplete.

Enter was scheduled at the same startup times. The movement probe
scheduled `L` at 380–405 s, `J` at 415–440 s, `W` at 450–475 s and `S`
at 485–510 s relative to input initialization. As before, pulses were
0.1 s apart to overlap the 0.2 s holds. The last captured frame, 3,888,
showed a scripted close-up. The launch stopped before the movement
phases with status 137 at about 397 seconds. The container OOM kill
counter remained zero and the exit source was unverified.

There were 23 heavy interval reports, with at least 1,000 draws per
frame, at 1,565.3–10,036.4 ms/frame. No dynamic-descriptor slot
failures were logged. The final cache checkpoint reported 10 pipelines
made, 1,911 loaded and zero in-run translations. Both mask-related
compute refusals still occurred. These intervals do not establish
controllable-frame performance.

Across 387 samples the retry averaged 24.6% system CPU busy, with 99%
peak GPU busy, a minimum of 11.05 GiB available RAM and peak VRAM of
6.82 GiB. Peak CPU package and GPU junction were 56 °C and 47 °C.
Median CPU mean clock was 2.89 GHz and peak GPU clock was 2.60 GHz.
[Retry telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-measured-internal-size.csv) · [Weston failure telemetry](../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-measured-internal-size-weston-failure.csv)

### 2026-11-29 · SCC on the exit from a waterfall loop

The two compute programs refused in the preceding launches have
container hashes `90a0692af4320129` and `82a2ad6d07417d36`. Their
local metadata identifies pedestrian skinning for the BVH path.
Both programs consume a waterfall step's SCC after an EXEC branch
and a subsequent EXEC restore. The predecessor tests the same SSA
EXEC value written by the instruction that set SCC. The restore
changes EXEC and leaves SCC intact. In the original translation,
the mask select depended on an unresolved scalar condition.
[AMD RDNA 2 instruction set architecture](https://www.amd.com/content/dam/amd/en/documents/radeon-tech-docs/instruction-set-architectures/rdna2-shader-instruction-set-architecture.pdf)

VIctory `d37e2cc28ef29035c8b620a548d1371147974a44` preserves the
branch's proven SCC value at a single-predecessor successor. The
synthetic regression checks both outcomes with an EXEC restore.
The Linux shader suite ran 173 active tests successfully, with two
ignored. The Windows diagnostics build and the asset policy also passed.

```sh
wine ./victory-typed-handle.exe translate --validate --pipelines --list --jobs 2 \
  '<local-work>\90a0692af4320129.dxbc' '<local-work>\82a2ad6d07417d36.dxbc'
```

The two original containers were selected locally by hash and kept
outside Git. This headless test used Wine Staging 11.21, the experimental
VKD3D-Proton `71cae091b06571e`, RADV 26.2.7, RX 6600,
`VKD3D_TEST_LARGE_RESOURCE_HEAP=1`, `VKD3D_SHADER_CACHE_PATH=0` and
Microsoft's DXIL validator from DXC `v1.9.2609`. Both compute shaders
translated, validated and created host pipelines. This exercised
pipeline compilation. In-title execution, visual parity and retail RT
remain unverified. The test presented no frames.
[DXC v1.9.2609](https://github.com/microsoft/DirectXShaderCompiler/releases/tag/v1.9.2609)

## 2026-12-01 · VIctory-xmem on RX 6600

The fork was built from `37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e`.
The title input was Xbox build 1.0.2.1. Tests ran on the Xeon E5-2643 v3
and RX 6600 in Fedora 45 rootless Podman with a headless 1920×1080
Weston display. The adapter exposes a 256 MiB CPU-visible VRAM aperture.
The runtime used GE-Proton11-15, DXVK 3.1.1 and the fork's patches on
Mesa RADV 26.3.1 and VKD3D-Proton `71cae091b06571e`, including the
dxil-spirv submodule patch. Wine and the title ran under an unprivileged
UID in a user and network namespace. A telemetry supervisor replaced
the launcher's systemd scope. Game files were read-only to the launch UID.
[Fork revision](https://github.com/lobomfz/VIctory-xmem/tree/37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e)

The initial build used
`cargo build --locked --target x86_64-pc-windows-msvc --profile diag -p victory --features diagnostics -j 6`
with `-C target-cpu=x86-64-v3`. This profile inherits release optimization
and uses 16 codegen units with LTO disabled. Run settings included
`RADV_PERFTEST=nosam`, `VICTORY_BVH_BUILDER=0`,
`VICTORY_BVH_IN_PLACE=1` and `VICTORY_OUTPUT=1920x1080`. The fork used
the title's upscaler with its default render scale.

```sh
wine victory.exe shaders '<dump>\shaders.rpf' --jobs 6
wine victory.exe run '<dump>\game_scarlett_master.exe' --execute --console series-x
```

The D3D12 capability probe confirmed the RX 6600 and reported a
16,000,000-view limit. It allocated its largest requested heap of
2,097,152 views successfully. The cold shader step reported 25,694 cache
entries and 195 containers without a supported stage in 189 seconds.
The game had presented zero frames at this stage. A launcher edit made
during the cold run caused a wrapper error after the shader command
finished. The warm repeat reported the same counts in 17 seconds and
exited successfully.

The first play attempt discovered 2,743 pipeline recipes and finished
1,448 by the next run's cache inventory. A 240-second harness timeout
ended this attempt during preparation with status 124 and zero presented
frames. The patched RADV shared-memory check passed and reported
`card_mb_for_title=0`. The available BAR directs the shared title
allocations to system RAM. GPU drawing still uses the RX 6600. The fork
prints the title build as unknown because its build-label table is
empty. The executable hash matched the VIctory Series 1.0.2.1 baseline.

### Series X startup and opening credits

With GE-Proton11-15, the fork submitted 1920×1080 buffers and DXGI
returned `DXGI_STATUS_OCCLUDED`. A pre-present capture verified the
account screen. The guest exited with status 3 after exception
`0x80000003` at RVA `0x4dcbc9d`, matching the startup breakpoint
in the earlier VIctory audio control. The earlier REA analysis identified
a 1,728-byte append with 80 bytes of remaining destination capacity.
[DXGI status codes](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-status) · [Earlier audio control](#matched-startup-with-a-container-local-audio-sink)

The repeat used Wine Staging 11.21 and a container-local PipeWire Pulse
server with its 48 kHz stereo null sink. The same custom GPU DLLs,
RADV and caches were retained. This run logged successful swapchain
presents and continuous Wine audio writes and passed the earlier
breakpoint. The expanding catalogue eventually held 60,681 native PSOs.
The 180-second setup run paused after creating 48,000 more PSOs. The
next attempt used the 50,762 cached PSOs and prepared the remaining
9,919, with zero skipped or refused in that catalogue. Pipeline
preparation took about 42 seconds in that last attempt. The title
continued to create some pipelines at first use.

The diagnostics build had scripted Enter pulses at 36, 46, …, 156
seconds after input initialization, local capture, GPU timestamp
instrumentation and Wine Pulse audio tracing. The console profile was
Series X, with RT off. Swapchain output was 1920×1080. The captured
opening scene recorded 1280×720 G-buffer and depth targets with a
1280×720 viewport. Other passes used viewports including 2560×1440
and 1280×736. The final captured stage was still the opening credits.

| Sample | Present intervals | Elapsed | Mean FPS | Median frame interval | p95 frame interval |
| --- | ---: | ---: | ---: | ---: | ---: |
| Opening after the first frame with at least 500 draws | 3,968 | 299.675 s | 13.24 | 47.77 ms | 165.02 ms |
| Faster part of that opening | 663 | 31.083 s | 21.33 | 42.88 ms | 114.51 ms |

The timing is the difference between adjacent timestamps logged when
the swapchain accepted a present. FPS divides the interval count by
elapsed wall time. The 31-second window spans tracking events from
21:05:37.135753 UTC to 21:06:08.240300 UTC. During this window,
intervals logged about 43–68 dropped draws per frame. The first heavy
3D intervals logged several hundred more. Player control was unverified.

Across 304 samples spanning the opening, system CPU busy averaged 54.5%
and GPU busy averaged 70.3%, peaking at 99%. The median sampled mean CPU
clock was 3.49 GHz and the highest GPU core clock was 2.60 GHz. CPU
package and GPU junction peaked at 77 °C and 61 °C. VRAM use peaked at
7.16 GiB and available system RAM stayed above 9.23 GiB. The process
exited with status 137 after the 440-second timeout and its 5-second
kill grace period. Logged GPU device removals and cgroup OOM kills
were both zero. The container could read clock and temperature
sensors. Kernel logs and thermal throttle counters were unavailable.
[Run telemetry](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-telemetry.csv) · [Opening frame intervals](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-opening-frames.csv)

### Series X player control in the prologue room

A warm follow-up on the same xmem revision retained the 1920×1080
Series X configuration with RT off. It used the same Wine Staging
and patched GPU stack. This follow-up used on-demand screenshots and
disabled GPU timestamp instrumentation and Wine Pulse tracing. The runtime restored all
94,207 native PSOs listed at launch. A local XInput test fixture exposed
one controller in slot 0. The fork received keyboard-driven left and
right stick states through its ordinary XInput path. The fork
revision, renderer settings and game files matched the preceding run.

In an earlier attempt, the prologue pause menu reacted to input and
Retry Checkpoint was available. The scene behind it showed sky and a
few props at a fixed camera angle, with most geometry absent. After retrying,
two captures taken 153 seconds apart showed the same missing geometry.
Texture slot uploads increased from 349,310 to 366,826 while the queue
held 17,326 and 17,329 waiting slots at the two sample points, respectively.

The successful attempt skipped the opening credits with their on-screen
skip prompt. The prologue room rendered at sunset and displayed the
movement and camera tutorial. Holding the right stick panned from the
window toward the bunks. Holding the left stick backward moved the
character away from the window and into the room. Three sampled 3D
frames show 1280×720 viewports on passes with depth targets. The
swapchain was 1920×1080. The successful attempt combined an input
device change with a fresh process, so the cause of the earlier
rendering failure remains open. The local screenshots show the initial
position, the camera turn and the movement. The built-in capture writes
960×540 PNGs.

From 21:42:27.050 UTC to 21:43:27.050 UTC, the controllable room yielded
832 intervals over 59.978 seconds at **13.87 FPS**. The median interval
was 71.61 ms, p95 was **113.27 ms**, and the longest interval was
294.16 ms. The interval series includes the input and on-demand frame
captures. Present intervals use the same timestamp method as the
earlier opening measurement.

System CPU busy averaged 49.3% and GPU busy averaged 93.5%, peaking
at 99%. The median sampled mean CPU clock was 3.49 GHz and the highest
GPU core clock was 2.60 GHz. CPU package and GPU junction peaked at
68 °C and 61 °C. VRAM peaked at 6.53 GiB and available system RAM
stayed above 10.56 GiB in the sample. The harness stopped the run
after sampling. Logged device removals and cgroup OOM kills were both
zero. This test exercised the controllable indoor prologue.
[Run telemetry](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-telemetry.csv) · [Control frame intervals](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-frames.csv)

## 2026-12-01 · PRBC RDNA2-proton-cherrypick on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

The tested revision was `ed1393dffd705737c30e3a1a908b9678deb72f20`.
Its merge base with the previous xmem test was
`37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e`. Tests ran on the same
Xeon E5-2643 v3, RX 6600 and Fedora 45 rootless Podman host with a
1920×1080 headless Weston compositor. They used Xbox title build 1.0.2.1
and the Windows MSVC diagnostics build with `-C target-cpu=x86-64-v3`.
[Fork revision](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/ed1393dffd705737c30e3a1a908b9678deb72f20)

PRBC uses a separate 4K interface plane composited into the 1080p
output. The RX 6600 exposed a 256 MiB CPU-visible aperture, so the
shared title allocations remained in system RAM. The GPU still handled
rendering.

I built RADV 26.3.1 from `fec8830e9c94b1d67f3d8469467d5529fb2978cd`
with this fork's patch for page-pool accounting and descriptor-heap
image barriers. I reused the identical patched VKD3D-Proton
`71cae091b06571e` and DXVK 3.1.1 libraries. The fork raised its
translator version from 10 to 11 and added shader cache-key inputs.
Translations, native pipelines and driver caches started empty in
the fork's isolated runtime. The title dump was read-only to the
launch UID. Wine Staging 11.21 ran in a private user and network
namespace with a local PipeWire null sink and an XInput test controller.
The harness kept the patch and launcher settings in the container.

```sh
cargo build --locked --target x86_64-pc-windows-msvc --profile diag -p victory --features diagnostics -j 6
wine victory.exe shaders '<dump>\shaders.rpf' --jobs 6
wine victory.exe run '<dump>\game_scarlett_master.exe' --execute --console series-x
```

The D3D12 capability probe identified the RX 6600 and allocated
2,097,152 view descriptors. The cold shader step cached 25,694
translations in 203 seconds and reported 195 containers without a
supported stage. The first play issued 2,743 startup pipeline recipes and
made all of them in 501 seconds with no host refusals. It stopped before
the title ran because the launch UID could not write to the newly
created temporary path. The next play used the existing cache after
fixing test-directory ownership. RT and frame generation were off.
RT settings were `VICTORY_BVH_BUILDER=0` and `VICTORY_BVH_IN_PLACE=0`.

### Controllable prologue room

The opening skip led to the prison prologue. The camera turned visibly
from the window toward the bunks. Backward and forward stick holds
moved Lucia away from the window and triggered the prompt to approach
a cellmate. Diagnostics verified 1280×720 G-buffer and depth targets
with a 1280×720 viewport in the room. VKD3D created a 1920×1080
swapchain. The local on-demand PNG captures are 960×540.

The comparison follows the preceding xmem Series X, RT-off route.
It includes a right-stick camera turn, a forward hold, a wait and a
backward hold. FPS divides the count of adjacent accepted swapchain
present intervals by their elapsed wall time. It includes capture
and input overhead. The frame token can repeat across accepted
presents in both builds. Counts describe swapchain presents.

| Build | Intervals | Elapsed | Mean FPS | Median frame interval | p95 frame interval | Longest interval |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| xmem `37bb30f` | 832 | 59.978 s | 13.87 | 71.61 ms | 113.27 ms | 294.16 ms |
| PRBC `ed1393d` | 673 | 60.744 s | 11.08 | 77.50 ms | 153.30 ms | 723.32 ms |

PRBC was about 20% slower on this run. The whole-fork comparison
includes a different Mesa patch, the default 4K interface plane,
and different cache coverage. xmem restored 94,207 native PSOs. PRBC
prebuilt its startup list and logged 70 first-use cache misses in the
sample window. The diagnostics attributed 277–383 dropped dispatches per frame to
intentionally disabling the RT structure builder. One five-second
summary additionally attributed 91.7 dropped operations per frame to
pipelines still compiling. Later samples with comparable missing
geometry logged only the known RT drop reason. These
measurements leave the separate performance cost of each change open.

In the same window, system CPU busy averaged 50.8% and GPU busy averaged
89.7%, peaking at 99%. The median sampled mean CPU clock was 3.35 GHz,
and GPU core peaked at 2.60 GHz. CPU package and GPU junction reached
72 °C and 60 °C. VRAM peaked at 7.29 GiB and available system RAM stayed
above 9.76 GiB. Parts of Lucia, other characters and walls were absent
across multiple camera angles despite many visible textured surfaces.

Between the start of the room test and the restart, the run recorded
6,063 intervals over 476.401 seconds at 12.73 FPS (median 74.91 ms,
p95 147.73 ms). This window includes attempts at cellmate interaction,
waiting and moving into the area by the barred gate. It combines
several stages and does not qualify as a matched-scene benchmark or
as ten minutes of continuous player control. CPU busy averaged 51.9%
and GPU busy averaged 93.9%, peaking at 99%. The median sampled mean CPU
clock was 3.48 GHz and GPU core peaked at 2.60 GHz. CPU package and GPU
junction peaked at 78 °C and 63 °C. VRAM peaked at 7.33 GiB, and at least
9.56 GiB of RAM and 362.78 GiB of working disk remained available.
The run had no logged device loss or cgroup OOM kill. The container could
read clocks and temperatures, but lacked kernel logs and throttle counters.

During 122 seconds without input, the game advanced toward a group of
inmates by the gate. The accumulated texture `after_memory` count rose
from 104,013 to 106,587, and the five-second `texture_uploads_left`
reading fell from 320.14 to 302.52. Missing surfaces and character parts
were still visible. The view and scene changed during the wait, so these
captures cannot isolate the cause. The local study stopped at the early
prologue at the tester's request before reaching the boat mission.

### Restart and DLL provenance

A normal restart found 89,992 pending pipeline preparations in the
catalog grown by the first session. It reached 5,418 processed entries
at 75 seconds before I stopped it to get back into play sooner.
I archived only `known-pipelines.bin` from the test cache and retained
translated shaders, native pipeline artifacts, driver caches and the
local title profile. The next launch restored all 2,743 startup PSOs
without a host refusal. This launch used the same DLLs and settings
and continued from local title state.

The D3D12 DLLs initially came from the xmem build of the exact VKD3D
commit pinned by PRBC. Both VKD3D patches were byte-for-byte unchanged
from the merge base. The applied patches reverse-checked against the
xmem build source, and the loaded copies matched that build's output.
The DXGI and DXC DLLs matched the files extracted from the upstream
archives pinned by PRBC. Wine mapped the private PRBC RADV library and
app-local D3D12 and DXGI files. Wine Staging 11.21 and the 8 GiB RX 6600
differ from the fork author's reported Proton-CachyOS and 12 GiB RX 6700 XT.
[PRBC setup pins](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/src/commit/ed1393dffd705737c30e3a1a908b9678deb72f20/setup.sh) · [Author's benchmark](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/src/commit/ed1393dffd705737c30e3a1a908b9678deb72f20/README.md#how-it-runs-here)

| Follow-up | Accepted present intervals | Mean FPS | Median frame interval | p95 frame interval | Rendering |
| --- | ---: | ---: | ---: | ---: | --- |
| Restart with the same DLLs | 981 in 61.194 s | 16.03 | 56.65 ms | 101.31 ms | Almost all room geometry was absent. |
| Restart with newly built VKD3D | 1,094 in 60.253 s | 18.16 | 52.94 ms | 78.74 ms | The same mostly empty room recurred. |

Both runs reached the prologue camera and responded to input. The first
restart had 18 first-use misses during its minute. The rebuilt-DLL run
used `meson` release mode and both pinned PRBC VKD3D patches. I extracted
DXGI and the compiler DLLs from the verified release archives and copied
the input fixture unchanged. The native shader and pipeline caches kept
the same fingerprint, and Wine mapped the new app-local D3D12 DLLs. The
faster presents came from incomplete rendering, so I excluded both runs
from the performance comparison. The reproduction no longer depends on
DLLs built for the earlier xmem test.

### Source comparison for missing geometry

The fork is 157 commits past the measured xmem revision. It builds
on xmem's existing diagnostics for a launch that loses its prison
walls. That earlier xmem revision also had a local run with severe
missing geometry. Both builds showed clipped 1280×720 main-pass
commands in recorded frames with missing walls. The command excerpts
confirm that some draws reached the layer and cannot establish why
other geometry was absent.
[Existing xmem walls diagnostics](https://github.com/lobomfz/VIctory-xmem/blob/37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e/crates/victory-gpu/src/draw.rs) · [Local xmem control entry](#series-x-player-control-in-the-prologue-room)

- `49aacaa` starts the oldest DirectStorage batch first and wakes one
  worker per read. xmem shared work between queues and woke all idle
  workers. PRBC exposes both old policies as runtime switches.
  [DirectStorage change](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/49aacaa08bbb4928272d4fa96f0ecb89a4dfef80)
- `17c46cc` changes texture-block placement and excludes ranges waiting
  for reuse from available room. Its 86% and 92% thresholds are unchanged.
  `63793fe` counts page-pool pages in RADV's budget, and `842c164` makes
  heap-backed image accesses observe NIR memory barriers.
  [Pool change](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/17c46cc9a9e58b839044d71d5ab1a2ed8ab42aec) · [Budget change](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/63793fea3aeeab1ce54ded21ab863bb99a9fe455) · [Barrier change](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/842c164a5925074cdcbf68503f791295e075a0b8)
- `1fbd812` doubles the launcher limit from 256 to 512 in-flight lists.
  The lists hold dynamic descriptors and upload memory until completion.
  The log did not report exhausted dynamic descriptor slots. The
  launcher also requests 4 GiB of title VRAM, while the actual title
  page residency on this system stayed at 0 MiB of card memory.
  [Launcher change](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/commit/1fbd812aff3276e6f9079813a444d21b1bdb58ab)
- `62e209d` preserves texture subresources written by GPU copies. Its
  source repro targets colored texels on character decals. That symptom
  differs from the missing walls and actors in these launches.
  [Texture-copy fix](https://github.com/lobomfz/VIctory-xmem/pull/47)

The first playable PRBC launch sent the opening skip 43.0 seconds
past its first five-second frame summary with at least 500 draws per
frame. The two emptier restarts sent it after 19.4 and 15.5 seconds.
These timings, startup state and cache coverage differ between runs.

With newly built VKD3D, I restored only the old DirectStorage policies
using `VICTORY_DSTORAGE_ORDER=fair VICTORY_DSTORAGE_WAKE=all`. The first
attempt also ran `VICTORY_WALLS_TRACE=1` and `VICTORY_DSTORAGE_LOG`.
It stayed on a black startup screen. All 8,687 recorded reads returned
success before read activity stopped. I repeated with tracing off.
The prologue loaded with Lucia's head and the window glass visible.
The walls and parts of her body were still missing after moving and
waiting. Its room sample recorded 963 intervals in 61.115 seconds
(15.76 FPS, median 61.02 ms, p95 114.30 ms). These presents came from
an incomplete scene. Restoring both scheduling switches did not restore
rendering in the observed run, and the traced startup did not reach
this scene for a per-request comparison.

In another launch I disabled the scripted Enter pulses, started the
title manually and left the opening running until 73.3 seconds after
its first heavy 3D summary. The playable tutorial still appeared with
most of the room and Lucia absent. Turning the camera and walking
changed the view, with the same missing geometry. Waiting longer
before the skip did not restore the scene in this test.

The observed defect recurs with the original and the freshly built
VKD3D DLLs, with both DirectStorage scheduling policies, and after the
later skip. The unchanged xmem build also has a documented earlier
failure with missing walls. The current evidence leaves the exact
cause open across the shared paths for streaming, resource visibility
and GPU readback. The best observed PRBC prologue sample with more of
the room visible was 11.08 FPS. The bad frames from the follow-ups do
not establish a performance improvement over the xmem result.

[Initial control frame intervals](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-control-frames.csv) · [Initial control telemetry](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-control-telemetry.csv) · [Longer prologue frame intervals](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-prologue-frames.csv) · [Longer prologue telemetry](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-prologue-telemetry.csv)

[Restart frame intervals](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-restart-frames.csv) · [Restart telemetry](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-restart-telemetry.csv) · [Fresh DLL frame intervals](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-fresh-dll-frames.csv) · [Fresh DLL telemetry](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-fresh-dll-telemetry.csv) · [Legacy scheduling frame intervals](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-dstorage-frames.csv) · [Legacy scheduling telemetry](../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-dstorage-telemetry.csv)

### Repeat on the unchanged xmem build

I relaunched `37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e` with its original
Wine prefix, renderer and XInput fixture. The launcher reused all 94,207
cached native PSOs and reported zero refused recipes. It ran
`wine victory.exe run '<dump>\game_scarlett_master.exe' --execute --console series-x`
with `VICTORY_BVH_BUILDER=0`, `VICTORY_BVH_IN_PLACE=1`,
`VICTORY_OUTPUT=1920x1080` and frame generation off. G-buffer and depth
captures recorded a 1280×720 viewport in the room and corridor.

The matched room route produced 807 accepted present intervals over
61.117 seconds at **13.20 FPS** (median 72.83 ms, **p95 116.68 ms**,
maximum 263.35 ms). Lucia, the bunks and walls remained visible while
turning and walking. The first xmem run with working controls measured
13.87 FPS at p95 113.27 ms. The two results have similar framing,
performance and visible geometry.

The repeat's room sample averaged 52.0% system CPU busy and 92.9% GPU
busy, peaking at 99%. The median sampled mean CPU clock was 3.49 GHz
and the GPU core peaked at 2.60 GHz. CPU package and GPU junction
peaked at 74 °C and 62 °C. VRAM peaked at 6.57 GiB and available system
RAM stayed above 10.55 GiB.
[Repeat frame intervals](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-repeat-frames.csv) · [Repeat telemetry](../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-repeat-telemetry.csv)

After the room sample I approached the guard and followed him through
the corridor, the common room and another checkpoint to an office.
The title then loaded the playable robbery tutorial and displayed
“Hold LT to aim.” The fixture used for the matched benchmark provided
both sticks, A, B, Start and D-pad but omitted the triggers. The keyboard
trigger key left the prompt active. The subsequent attempt used a separate
app directory with a complete synthetic XInput controller. It kept the
same title build, rendering settings and caches.

With the complete controller, xmem reached the room again with walls,
hair and body parts missing. The defect persisted after both **Retry
Checkpoint** and **Restart Mission**. A full Wine process restart with
the same controller and warm cache reproduced the missing room at the
window and after movement. This matches the class of failure seen in the
earlier xmem attempt and in PRBC. The robbery tutorial was the furthest
verified stage on xmem. The boat mission was outside the observed route,
so there is no boat performance sample.

### Related RX 6600 reports and patches

The xmem README's published setup uses an RX 9070 XT. I found no
verified xmem preset for the RX 6600 that restores the missing room.
PRBC's Codeberg tracker exposed no issues or pull requests in either
state at the time of this check.
[xmem README](https://github.com/lobomfz/VIctory-xmem/blob/37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e/README.md) · [PRBC tracker](https://codeberg.org/PRBC/RDNA2-proton-cherrypick/issues)

- xmem #86 used an RX 6600 with RADV 26.3.1 and a 256 MiB aperture.
  Switching to Proton got its reporter past a rejected 2,097,152-entry
  descriptor heap. The RX 5500 XT test in PR #49 exercised an alternative
  1,000,000-entry heap. Both stacks in this study allocated the full
  2,097,152 entries and repeatedly entered gameplay.
  [Issue #86](https://github.com/lobomfz/VIctory-xmem/issues/86) · [PR #49](https://github.com/lobomfz/VIctory-xmem/pull/49)
- On Windows 11 with the RX 6600, a Marvisak VIctory retest showed the
  prison sky and jumpsuits while faces and lighting were missing. The
  older descriptor heap fault had cleared by then. The WARP branch of
  that report had explicit DirectStorage page write failures. This
  study's traced startup recorded zero failed reads and had no gameplay
  trace to compare with the WARP result.
  [Upstream RX 6600 report](https://github.com/Marvisak/VIctory/issues/2181)
- A Windows RX 6600 test of fxceless PR #51 fixed a refused mesh PSO in
  two patched runs. The reporter still had black skin. The xmem source
  already disables blending on integer render targets. Another tester
  on RTX 3050 saw the walls in only two of eight launches with PR #51
  included. The initial explanation in PR #81 blaming two pixel programs
  was withdrawn after walls vanished even when both were skipped.
  [PR #51 retest](https://git.gtahub.st/github/fxceless--victory-fork/pulls/51) · [Eight-launch test](https://github.com/fxceless/victory-fork/issues/616) · [PR #81 follow-up](https://git.gtahub.st/github/fxceless--victory-fork/pulls/81)
- xmem #33 reported that `VICTORY_BVH_HARDWARE=0` restored rendering on
  RX 7600 XT and RX 7900 XTX with RT on. That changes xmem's shader-cache
  fingerprint. PRBC already defaults to the inline node test and still
  lost walls with RT off. PR #47's five unit tests and one GPU replay
  verify protection of GPU-written texture levels for baked decals.
  They cover the colored-texture defect reported in that PR.
  [Hardware node test](https://github.com/lobomfz/VIctory-xmem/issues/33) · [Texture-copy tests](https://github.com/lobomfz/VIctory-xmem/pull/47)

I cross-compiled xmem's existing `victory-gpu` unit tests with the
same diagnostics profile. In Wine, `integer_targets_do_not_blend`
and `blend_states_without_integer_blending_are_kept` both passed.
These tests check blend-state translation. The room reproductions
above exercise the title's rendering and streaming paths.
