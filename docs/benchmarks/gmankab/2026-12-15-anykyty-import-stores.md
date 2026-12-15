# December 15, 2026 · Missing stores after AnyKyty refused a host import

**Run by** [@gmankab](https://github.com/gmankab) on Fedora Linux 45, Linux 7.3.8, Xeon E5-2670 v3, Radeon RX 6800 16 GiB, 48 GiB DDR4, RADV 26.2.8.

On this system the driver refused the host-pointer import when DMA-BUF was off. The store-then-read replay returned the original data at all 64 locations it should have updated. All three repeats with DMA-BUF enabled passed the shader output and target checks. This is a synthetic compute test. Gameplay performance remains unmeasured.

## What the replays checked

I built the Linux native [AnyKyty base](https://github.com/simnJS/AnyPS5/commit/92866dfb4fb7996ad1aa5e42505347da4f01523e) and separately tested the [split mirror](https://github.com/gmankab/simnjs-anyps5/commit/4badc470875a6f22e2450471c253a6e7d6e7e8df) with the [sparse reread test](https://github.com/simnJS/AnyPS5/pull/1267). The latter change only affects a different fixture. I enabled `KYTY_LOCAL_SPLIT_MIRROR=1` on the split build. I used the same executables and driver library within each pair and verified their hashes.

| Split mirror fixture | DMA-BUF off | DMA-BUF on | Output digests |
| --- | --- | --- | --- |
| Pointer chase | Passed | Passed | Equal |
| Last word on a page | Import refused | Passed | Equal |
| Store then read | Import refused | Passed | Different for both dumps |

The [guest-miss test](https://github.com/simnJS/AnyPS5/blob/92866dfb4fb7996ad1aa5e42505347da4f01523e/core/libs/prx/libSceAgcDriver/KytyShim/tests/BdaGuestMiss.cpp#L290-L330) stops at an import refusal before checking its output. I checked the retained dumps independently. The page-end replay returned all 64 expected values. In the store replay each of the 64 output lanes and corresponding target words still held the fixture’s initial value. The other 16,320 target words matched their expected unchanged values in the first run. The import audit logged a request for 786,432 bytes of mirror coverage in each failing store run. That request alone cannot show which operation lost the writes.

I repeated the split store test in reverse order and ran it on the base with DMA-BUF off then on. All three runs for each setting produced identical hashes for both dumps. The validation layer was present in every replay. The base logged the existing buffer size error from [#736](https://github.com/simnJS/AnyPS5/issues/736) once per run. The split runs logged no Vulkan errors. No sync hazards or GPU incidents were reported.

## Reproduction

Build `kyty_shim_bda_guest_miss_tests` and `kyty_shim_bda_pointer_chase_tests` with testing enabled. The following runs the upstream tests on the base. Use the RADV driver and a current Khronos validation layer. A host that accepts host-pointer imports may behave differently.

```sh
for dma in 0 1
do
  KYTY_HOST_IMPORT_DMA_BUF="$dma" KYTY_HOST_IMPORT_AUDIT=1 \
  KYTY_DISABLE_DEVICE_MEMORY_REPORT=1 ANYPS5_REQUIRE_VULKAN=1 \
  ANYPS5_NO_SHADER_CACHE=1 VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation \
  VK_LAYER_VALIDATE_SYNC=1 VK_LOADER_DEBUG=layer \
  ctest --test-dir build -V -j1 -R '^kyty_shim_bda_(guest_miss_.*|pointer_chase)$'
done
```

For the [measured runs and SHA-256 values](../../../data/benchmarks/gmankab/2026-12-15-anykyty-import-stores.csv) I used an isolated copy of those CTest entries. A wrapper forwarded the original replay arguments, saved the child process log and hashed the dumps before the successful tests removed them. Each run used a fresh temporary directory. No title data was used.
