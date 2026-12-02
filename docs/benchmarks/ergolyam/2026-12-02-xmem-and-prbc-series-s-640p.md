# December 2, 2026 · xmem and PRBC at 640p on Series S

**Run by** [@ergolyam](https://github.com/ergolyam)

Both Windows diagnostics builds used Xbox title 1.0.2.1, the RX 6600,
Xeon E5-2643 v3, and Fedora Linux 45 (rootless Podman). Wine Staging
11.21 ran in a private network and mount namespace, with a 1920×1080
headless Weston output and a local PipeWire null sink. Both builds
used their respective RADV 26.3.1 patches, VKD3D-Proton `71cae091b06571e`
with the fork patches, DXVK 3.1.1 and the same XInput fixture. The
builds and driver setup are recorded in the previous reports.
[xmem `37bb30f`](2026-12-01-victory-xmem-on-rx-6600.md) ·
[PRBC `ed1393d`](2026-12-01-prbc-rdna2-proton-cherrypick.md)

Both launchers used these title settings. Frame generation and the
BVH builder were disabled. The host logged xmem's hardware node test
as enabled and PRBC's as disabled. PRBC also used its 4K UI plane,
`VICTORY_LATE_MOST=512` and `VICTORY_TITLE_VRAM_MB=4096`.

```sh
export VICTORY_OUTPUT=1920x1080 VICTORY_RENDER_SCALE=0.5925926 VICTORY_UPSCALER=6
export VICTORY_BVH_BUILDER=0 VICTORY_BVH_IN_PLACE=1 DISABLE_LSFGVK=1
wine victory.exe run '<dump>\game_scarlett_master.exe' --execute --console series-s
```

Both loaders applied the title's built-in upscaler and reported Series S.
The captured scene render targets, depth and viewport were **1137×640**.
Both swapchains were **1920×1080** on the RX 6600. The optional local PNG
captures were 960×540 thumbnails.

xmem found all **94,208** catalogued native PSOs on disk. For PRBC I
archived the prior run's recipe catalogue and retained its shader,
native pipeline and driver caches. PRBC found all **2,743** rediscovered
startup PSOs on disk. Both startups reported zero prewarm refusals.

## Controllable prison room

The xmem baseline and PRBC comparison used the same sequence at the
window. I turned the right stick, held forward, waited, and held
backward. Frame times are adjacent accepted swapchain presents, including
capture and input overhead. The FPS count includes repeated frame tokens.

| Build | Intervals | Elapsed | Mean FPS | Median frame time | p95 frame time | Max frame time |
|---|---:|---:|---:|---:|---:|---:|
| xmem | 650 | 60.902 s | 10.67 | 85.50 ms | 164.88 ms | 322.77 ms |
| PRBC | 855 | 61.408 s | 13.92 | 69.78 ms | 134.90 ms | 318.52 ms |

| Build | CPU busy | Median CPU clock | GPU busy (mean / max) | Peak GPU clock | Peak CPU / GPU junction | Available RAM min | Peak VRAM |
|---|---:|---:|---:|---:|---:|---:|---:|
| xmem | 44.7% | 3.35 GHz | 96.3% / 99% | 2.59 GHz | 61 °C / 59 °C | 13.59 GiB | 6.33 GiB |
| PRBC | 55.3% | 3.49 GHz | 97.3% / 99% | 2.59 GHz | 71 °C / 59 °C | 13.38 GiB | 6.58 GiB |

With xmem the camera turned, Lucia moved away from the window and
walls, bunks and characters were visible. PRBC responded to the input
sequence, but the sky and fences showed through the room and most of
its surfaces and characters were missing. Its FPS describes this
incomplete scene. There were zero first-use native pipeline misses in
the xmem window and three in the PRBC window. The supervisor ran the
builds sequentially and ended both after sampling. Neither sample
logged a crash or device loss. Kernel logs and throttle counters were
inaccessible from the container.

[Frame intervals, xmem](../../../data/benchmarks/ergolyam/2026-12-02-xmem-series-s-640p-room-frames.csv) ·
[Frame intervals, PRBC](../../../data/benchmarks/ergolyam/2026-12-02-prbc-series-s-640p-room-frames.csv)

## Controlled boat drive

I relaunched xmem with the same settings and warm cache. I walked
through the prison, finished the robbery tutorial and reached the
Chapter 1 mission **Gone Fishing**. Prison rooms, characters and props
were visible. Some highlights in the robbery scene were overexposed.

Once Jason had the helm, I held the accelerator for 60 seconds,
steered left and right and turned the camera. The captured G-buffer,
depth and viewport still measured **1137×640**. The boat, its wake,
other boats and the shore were visible in the captured views.

| Intervals | Elapsed | Mean FPS | Median frame time | p95 frame time | Max frame time |
|---:|---:|---:|---:|---:|---:|
| 807 | 59.918 s | 13.47 | 71.06 ms | 109.58 ms | 219.78 ms |

CPU busy averaged 61.0% at a median sampled 3.49 GHz. GPU busy
averaged 94.6% and peaked at 99% and 2.59 GHz. Peak CPU package and
GPU junction temperatures were 79 °C and 65 °C. VRAM peaked at
6.66 GiB, and available RAM stayed above 12.55 GiB. One first-use
native pipeline miss appeared during the sampled drive. The route
ended by supervisor-requested termination with zero logged device
losses or game crashes. The boat sample covers one minute of control
with the BVH builder disabled.

Save Game was disabled during the boat mission. The load menu listed
one **Prologue (2%)** autosave from the counselor scene. I backed it up
outside the repository.

[Boat frame intervals](../../../data/benchmarks/ergolyam/2026-12-02-xmem-series-s-640p-boat-frames.csv)
