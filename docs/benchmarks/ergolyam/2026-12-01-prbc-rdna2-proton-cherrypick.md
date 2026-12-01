# December 1, 2026 · PRBC RDNA2-proton-cherrypick on RX 6600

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

## Controllable prologue room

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

## Restart and DLL provenance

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

## Source comparison for missing geometry

The fork is 157 commits past the measured xmem revision. It builds
on xmem's existing diagnostics for a launch that loses its prison
walls. That earlier xmem revision also had a local run with severe
missing geometry. Both builds showed clipped 1280×720 main-pass
commands in recorded frames with missing walls. The command excerpts
confirm that some draws reached the layer and cannot establish why
other geometry was absent.
[Existing xmem walls diagnostics](https://github.com/lobomfz/VIctory-xmem/blob/37bb30f96a376d146e3dc5e4cc5c0d8e4c2eee4e/crates/victory-gpu/src/draw.rs) · [Local xmem control entry](2026-12-01-victory-xmem-on-rx-6600.md#series-x-player-control-in-the-prologue-room)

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

[Initial control frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-control-frames.csv) · [Initial control telemetry](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-control-telemetry.csv) · [Longer prologue frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-prologue-frames.csv) · [Longer prologue telemetry](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-prologue-telemetry.csv)

[Restart frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-restart-frames.csv) · [Restart telemetry](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-restart-telemetry.csv) · [Fresh DLL frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-fresh-dll-frames.csv) · [Fresh DLL telemetry](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-fresh-dll-telemetry.csv) · [Legacy scheduling frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-dstorage-frames.csv) · [Legacy scheduling telemetry](../../../data/benchmarks/ergolyam/2026-12-01-prbc-series-x-dstorage-telemetry.csv)

## Repeat on the unchanged xmem build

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
[Repeat frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-repeat-frames.csv) · [Repeat telemetry](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-repeat-telemetry.csv)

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

## Related RX 6600 reports and patches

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
