# November 30, 2026 · Flo Kyty GPU indirect mesh draws in Prologue

**Run by** [@gmankab](https://github.com/gmankab)

I ran local Flo Kyty revision `4f1b7fc8e765` on Fedora Linux 45, Xeon E5-2670 v3, Radeon RX 6800 16 GiB, and RADV 26.2.7. The local revision contains Flo's `gta6-bringup` at `98dc4e47`. The Linux native run used the read-only package, the previous run's copied save and cache, and the 1080p guest output option. Mesh prepass batching stayed off. [Flo snapshot](https://git.disroot.org/flo/kyty/commit/98dc4e472642aa67f385ecf8b6b445c9cc8ab7b0) · [GPU mesh option](https://git.disroot.org/flo/kyty/commit/0aab9749ba3d3ff987a16adfe559f867607ceb41)

The title loaded **7,346 shader modules** and **7,071 pipeline records**. Its first completed flip was at **37.98 s** and the Continue prompt matched at **65.41 s**. The illustrated loading screen ran at **30.00 FPS** during title seconds **100–130** with zero draws through the GPU mesh prepass.

During the transition into 3D at seconds **270–310**, the run averaged **0.85 FPS** and the renderer reported **161 new pipelines**. It later averaged **3.68 FPS** over a 40-second scripted courtyard sample, with **300.15 ms** p95 spacing. In complete reporting intervals in that sample, **22,836 draws** used the GPU mesh prepass and the renderer reported zero new pipelines.

## Stationary bunkroom comparison

I used one process and 25 seconds of settling after each change. The measurements count completed guest flips and sum only complete renderer reports. The screenshot check used a mean absolute RGB difference below 10 against the archived stationary view. Each phase matched at least three of four samples, with two samples slightly outside that threshold.

| GPU mesh prepass | Title seconds | Completed flips | FPS | P95 spacing | Radeon graphics activity | Indirect-argument readback waits | Shader-data readback wait |
|---|---:|---:|---:|---:|---:|---:|---:|
| On | 661.43–701.43 | 38 | 0.95 | 1,183.45 ms | 60.02% | 0 | 12.24 s |
| Off | 726.45–766.45 | 42 | 1.05 | 1,067.46 ms | 56.65% | 664 | 11.30 s |
| On again | 791.46–831.46 | 37 | 0.93 | 1,166.94 ms | 58.91% | 0 | 12.45 s |

Both enabled phases recorded over **135,000** GPU mesh prepass draws, with one pass per draw. With the prepass off, indirect-argument readbacks took **0.343 s** in the 38 seconds covered by complete renderer reports. The mesh prepass eliminated this wait category. Frame rate did not improve in this sample. Draw and dispatch counts differed across the phases, and each phase reported zero new pipelines.

## Input and video presentation

The initial stick-input probe averaged **0.93 FPS** with **1,183.15 ms** p95 spacing across **36.55 s**. The window edge moved under the first look input. The opposite input did not reverse that shift in its captured frame. I then opened and resumed the Prologue pause menu through the controller. These checks cover the bunkroom and menu.

REA identified two places where the title calls the video-out flip status API. The display transition sends special flips and polls the pending flip count with a one-millisecond sleep until the queue empties or the status call returns an error. The separate status caller waits on a kernel event queue before sampling presentation timing. The benchmark used completed flip telemetry. The static analysis did not measure how often either path ran.

## End of the run

The title returned to the bunkroom after the pause menu. The last completed flip was #9,147 at title second **996.01**. AMDGPU reported a graphics-ring timeout **4.12 s** later and recovered the ring. The renderer reported `ErrorDeviceLost` from `vkQueueSubmit` and a device-loss diagnostic from `vkGetSemaphoreCounterValue`. REA matched the last completed and two in-flight draw signatures to the prior RADV 26.2.6 and 26.2.7 Prologue stops, where the GPU mesh prepass was off. The diagnostics establish a shared stopping point. The cause remains unverified. The package was healthy in its last recorded read check and the read-only view detached. Niri remained active. Open-world movement and frame rate remain unverified. [Earlier Prologue runs](2026-11-28-kyty-3d-street-capture-and-shader-cache-verification.md#november-29-matched-radv-2627-prologue-run)
