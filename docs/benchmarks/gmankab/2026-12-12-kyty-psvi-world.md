# December 12, 2026 · Kyty PSVI on the RX 6800 with two Mesa cache seeds

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, kernel `7.3.3-300.fc45.x86_64`, Xeon E5-2670 v3, 48 GiB DDR4, Radeon RX 6800 16 GiB and Mesa RADV 26.2.8 in Toolbox.

**Result** Both runs displayed the opening 3D cinematic. The last roughly 50 seconds of the eight-minute samples delivered **0.64 and 0.46 window images per second**, including partial images. The shots differed. Neither run established control of the player or an open-world frame rate.

## What changed

I built [Kyty and PSVI at 7608d0a8](https://git.disroot.org/flo/kyty/src/commit/7608d0a8964d4dc8aa6ac66ea346eab04fd989a2) in Linux native Release mode and verified identical executable and renderer checksums across the runs. Both read the same read-only PPSA38500 version 01.002.001 package. I made a fresh copy of the save, PSVI shader store and driver cache for each run. A began with a previously used Mesa cache. For B I replaced only `mesa_shader_cache` with the cache left by A. Nothing here measures a cold start.

PSVI loaded 3,499 modules, 3,603 program plans and 2,241 cached walks in each run. The translator expected the `-sw40` variant. The explicit store file was the plain variant, so the translator did not append new translations. In both runs the Vulkan pipeline cache started empty. The old cache header matched the AMD vendor and GPU device IDs but had a different pipeline cache UUID. Both fresh headers matched each other. The pipeline list still queued 2,200 entries for prewarming. I used a private 1280 × 720 Weston window, a virtual controller, `--amd-cpu`, `--shader-cache` and the following settings.

```text
KYTY_PSVI_MODE=drive
KYTY_PSVI_WINDOW=1
PSVI_ALLOW_REAL_GPU=1
PSVI_RENDER=1
PSVI_PROFILE=world
PSVI_RENDER_SUBMIT_WAIT=3
KYTY_VK_GUEST_BACKING=0
GLIBC_TUNABLES=glibc.rtld.optional_static_tls=4096
```

I stopped a preliminary launch when glibc could not allocate static TLS for the renderer. The process-local reservation above let the plugin load. I verified the PSVI drive mode, RADV device and presenter in both logs. Both runs used the same memory mode. The [separate memfd transfer test](2026-12-12-kyty-memfd-export.md) exercises shared pages in isolation. This pair measures cache reuse and cannot establish an xmem FPS gain.

## First 480 seconds from process start

The controller selected Continue once per run, after a matching screen appeared. The last cumulative clock-hold entry covers time when Kyty paused the guest clock while queues waited for compiles. Other work can overlap these pauses.

| Measurement | A, original seed | B, reused Mesa cache |
| --- | ---: | ---: |
| Continue after launch | 60 s | 74 s |
| Last cumulative clock hold | 227.9 s | 155.5 s |
| Renderer interval after the loading art, seconds | 187.2–455.7 | 215.0–450.8 |
| Guest flip requests | 78 | 128 |
| Stale / incomplete / complete buffers | 13 / 56 / 9 | 14 / 74 / 40 |
| New images presented by the window | 64 | 113 |
| Operations lowered / released | 60,064 / 164,882 | 127,193 / 262,638 |
| Refused operations | 98,688 | 134,205 |
| Skipped while compiling or reading a skipped result | 6,130 | 1,240 |

I started the transition interval at the report preceding the first heavy 3D batch with refusals. This excludes the illustrated loading sequence, which often presented 30 images per second. The transition includes black frames. The first 3D batch in A had 6,420 operations. PSVI lowered 57, skipped 289 waiting on pipelines and refused 6,074. Across the transition, 65,215 of A's refusals and 92,056 of B's were attributed to missing upstream results. A larger count alone cannot rank the runs because B processed more operations.

## Cinematic samples

| Sample | PSVI report endpoints | Guest flips | Complete buffers | New window images | Images/s |
| --- | --- | ---: | ---: | ---: | ---: |
| A | 405.8–455.7 s | 33 | 5 | 32 | 0.64 |
| B | 400.6–450.8 s | 23 | 22 | 23 | 0.46 |

Each row uses the last ten reports by the eight-minute cutoff. I divided the change in the window's cumulative `images_presented` by elapsed time between report endpoints. I counted complete buffers by subtracting stale, incomplete, unrendered and unknown-buffer outcomes from flip requests. A complete display buffer can still have missing geometry. A showed a starry sky followed by characters with missing facial geometry. B showed characters and a car with much of the environment missing. One run per configuration and different scene timing limit the comparison.

[The timing fix in #719](https://git.disroot.org/flo/kyty/pulls/719) uses the preceding report's timestamp. Reproduce the two rows from local logs with [this script revision](https://git.disroot.org/gmanka/kyty/src/commit/a1b44f9165cf5ebe49f09dccf296e438e189d778/scripts/fps_window.py).

```sh
python3 -B scripts/fps_window.py "$log_a" 405.9 455.8
python3 -B scripts/fps_window.py "$log_b" 400.7 450.9
```

## Beyond eight minutes

I let B continue to the 660-second limit. The extra 179.3 seconds covered by the renderer reports produced 92 flip requests, 55 stale buffers, 29 incomplete buffers and eight complete buffers. The window presented 38 images. The last complete-buffer interval ended at renderer time 477.4 s. The window stayed on the scene by the car and the surrounding environment was still missing. Kyty logged 255.1 seconds of cumulative clock holds by the end.

Both trials stopped at their time limits. The kernel journal showed no GPU reset or storage error and the SSD error counters were unchanged. During A the outer monitoring command ended early. I restarted the host checks, reviewed the kernel journal back to launch and compared the initial and final disk counters. B checked that both host monitors continued updating.

**Evidence** [Renderer intervals for both runs](../../../data/benchmarks/gmankab/2026-12-12-kyty-psvi-world.csv). The CSV uses PSVI time, which begins after process startup. Each row ends at `t`. Reports rounded to the same tenth of a second stay separate. `presented` counts renderer handoffs and `window_delta` counts new images presented. `partial_shown` can include diagnostic readbacks. Only `window_delta` enters the image rate.
