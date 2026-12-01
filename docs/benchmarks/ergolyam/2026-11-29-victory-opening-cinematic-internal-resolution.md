# November 29, 2026 · Measured internal size in the opening cinematic

**Run by** [@ergolyam](https://github.com/ergolyam)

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
[Retry telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-measured-internal-size.csv) · [Weston failure telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-measured-internal-size-weston-failure.csv)
