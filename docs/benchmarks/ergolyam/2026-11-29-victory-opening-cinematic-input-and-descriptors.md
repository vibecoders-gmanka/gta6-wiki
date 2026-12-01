# November 29, 2026 · Opening cinematic input probe and descriptor capacity

**Run by** [@ergolyam](https://github.com/ergolyam)

The `7d18981` Series S build repeated the preceding launch with a copy
of its final cache, the same RX 6600 driver stack, and a 420-second cap.
The launch used `wine ./victory-typed-handle.exe run '<title executable>'
--console series-s --execute`. In addition to the original Enter inputs,
`VICTORY_KEYS` held `L` at 220–240 s, `J` at 248–268 s, `W` at 278–300 s,
and `S` at 315–335 s relative to input initialization. Pulses repeated
every 0.1 s to overlap the 0.2 s hold. These keys map to opposing camera
and movement stick directions. World-relative captures were scheduled at
0, 3, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 70, 80, 90 and 100.
[Previous title run](2026-11-29-victory-opening-street-with-prewarmed-cache.md)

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
[Input probe telemetry](../../../data/benchmarks/ergolyam/2026-11-29-victory-series-s-cinematic-input-probe.csv)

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
