# December 1, 2026 · VIctory-xmem on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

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

## Series X startup and opening credits

With GE-Proton11-15, the fork submitted 1920×1080 buffers and DXGI
returned `DXGI_STATUS_OCCLUDED`. A pre-present capture verified the
account screen. The guest exited with status 3 after exception
`0x80000003` at RVA `0x4dcbc9d`, matching the startup breakpoint
in the earlier VIctory audio control. The earlier REA analysis identified
a 1,728-byte append with 80 bytes of remaining destination capacity.
[DXGI status codes](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-status) · [Earlier audio control](2026-11-29-victory-series-s-startup.md#matched-startup-with-a-container-local-audio-sink)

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
[Run telemetry](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-telemetry.csv) · [Opening frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-opening-frames.csv)

## Series X player control in the prologue room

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
[Run telemetry](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-telemetry.csv) · [Control frame intervals](../../../data/benchmarks/ergolyam/2026-12-01-xmem-series-x-control-frames.csv)
