# December 2, 2026 · xmem Flatpak pipeline cache on RX 6600

**Run by** [@ergolyam](https://github.com/ergolyam)

The package used VIctory-xmem `241c79e303e197dc0184323fbf0cd8dc82a3eb6e`,
Wine Staging 11.21 with the xmem wineserver patch, DXVK 3.1.1, patched
RADV 26.3.1, and VKD3D-Proton `71cae091b06571e51446cf2a937f0b04c237c04d`
with xmem's VKD3D and dxil-spirv patches. Tests used the Flatpak build
files in a headless sandbox on Fedora 45 rootless Podman with a Xeon
E5-2643 v3, Radeon RX 6600 and 32 GB RAM. VKD3D identified the RX 6600
and enabled `VK_EXT_descriptor_heap`. Fedora supplied the native runtime
libraries. The Flatpak recipe fix is `bc05530b2008368226d5b4c2132f4598d6b8fcd6`.
This offline test presented no frames and had no gameplay scene or render
resolution.

The harness used a fresh Wine prefix and `RADV_PERFTEST=nosam`. The
read-only game input was Xbox build 1.0.2.1. The isolated test cases
began with an empty native pipeline cache and selected the same four
recipes from the title catalogue.

```sh
/app/bin/victory-launch warm /dump --limit 4 --jobs 1
```

| VKD3D pair | Time reported | Native pipelines written | Recipes ending their worker |
| --- | ---: | ---: | ---: |
| Original Flatpak pair | 12 s | 0 of 4 | 4 |
| Pair from the earlier RX 6600 benchmark | 3 s | 4 of 4 | 0 |
| Current xmem source, MinGW GCC with `_FORTIFY_SOURCE=3` | 9 s | 0 of 4 | 4 |
| Current xmem source with the padding fix and `_FORTIFY_SOURCE=3` | 3 s | 4 of 4 | 0 |

The user-provided cache snapshot listed 1,355 distinct failed pipeline
keys with `0xc000001d`. Its worker stacks matched the abort site in the
original Flatpak pair. An isolated run continued through a small-BAR
allocation fallback into system memory before the crash. A separate
diagnostic MinGW link captured a fortified `memset` failure inside
pipeline blob serialization.

The cache format stores alignment padding after the counted payload.
The package fix writes those bytes through the serialized chunk's byte
view. The declared payload bounds and the padding bytes stay identical.
The earlier package marks crash keys as permanently skipped. Moving only
`warm-bad.txt` to a backup after rebuilding makes the recipes eligible
again and preserves the shader cache and save data.
[Earlier RX 6600 run](2026-12-01-victory-xmem-on-rx-6600.md)

## All startup pipelines

The fixed pair ran with the discovered recipes, empty translations,
empty driver and native pipeline caches, and six workers.

```sh
/app/bin/victory-launch warm /dump --jobs 6
```

The initial test reached its 600-second harness limit after writing
2,168 pipelines. The first progress report was at 201 seconds, following
the translation repair pass. A second launch loaded the 2,168 cached
pipelines and made the remaining 575 in 215 seconds. All 2,743 were
present with zero crashes, skips or refusals. A third launch found all
2,743 in four seconds with zero to build.

The two passes took about 13 minutes 35 seconds together, including
about 3 minutes 20 seconds of translation preparation. The earlier
xmem run prepared translations separately and took 8 minutes 25 seconds
across two launches for the startup pipeline set. The xmem revisions,
runtime libraries and cache preparation differed between these runs.

System CPU busy averaged 53.5% in the initial pass. GPU busy peaked at
30%. Across both passes, the lowest available system RAM was 23.5 GiB
and peak VRAM use was 0.62 GiB. CPU package and GPU junction peaked at
69 °C and 40 °C. The highest sampled mean CPU frequency was 3.59 GHz
and GPU core frequency reached 1.00 GHz. There were no cgroup OOM
events or logged device losses. Thermal throttle counters were
unavailable in the container.
[Initial telemetry](../../../data/benchmarks/ergolyam/2026-12-02-xmem-flatpak-warm-initial.csv) · [Resume telemetry](../../../data/benchmarks/ergolyam/2026-12-02-xmem-flatpak-warm-resume.csv)
