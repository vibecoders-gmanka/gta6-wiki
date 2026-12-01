# PSVI CPU patches through the first 3D transition

**Tester** [@gmankab](https://github.com/gmankab). **Hardware** Radeon RX 6800 16 GB, Xeon E5-2670 v3, 48 GB DDR4. **Runtime** Linux native on Fedora Linux 45 with stock RADV 26.2.7. I ran PS5 build 01.002.001 from a read-only package view and a fresh copy of the same 1,242-module shader store in both runs.

Both runs used PSVI `56b6d323` (upstream `2602aa02` plus the queue teardown fix), Kyty `6a8dc213`, the image heap, deferred readback, and polling queue completion. The repeat enabled Kyty's existing `--amd-cpu` option after a Toolbox refresh. I restored the missing Pillow dependency and restarted the image matcher while the title was showing Continue. The option changes several instruction families. [Upstream renderer](https://git.disroot.org/flo/kyty/commit/2602aa02f1e46bbd927412efd494ca3ba7c32a96) · [Merged shutdown fix](https://git.disroot.org/flo/kyty/pulls/270) · [Earlier CPU flag test](ps5-kytyps5-startup.md)

The stock run logged a `CLWB` trap on the Xeon. REA disassembly and the loader log identified the guest's cache-line writeback loop. I resolved the hottest native sample address through the linker map to Kyty's host exception handler. The stock eight-second profile recorded 269 samples at three guest loop addresses. The repeat reported 10 native `CLWB` replacements and an eight-second sample found zero at those same addresses. The captures occurred at different times after Continue, about 30 and 60 seconds respectively. The repeat also showed the illustrated loading screen at about **30 presentations per second** across the full reports from 95 to 150 seconds.

| Measurement | CPU patches off | CPU patches on |
| --- | ---: | ---: |
| First heavy 3D report since launch | 400.5 s | 239.7 s |
| Subsequent sampled span | 59.6 s | 55.4 s |
| Reported flips in that span | 31 | 41 |
| Flips per second | 0.52 | 0.74 |
| Refused operations / released operations | 122,846 / 131,042 (93.75%) | 156,346 / 163,215 (95.79%) |

I used the first report with at least 10,000 released and 5,000 refused operations as the transition marker. The totals exclude that partial transition report and use the subsequent complete reports through the first minute. Refusals and lowering counters can include work carried across interval boundaries. Both windows were black after the transition and at the 900-second cap. Neither run logged an AMDGPU fault, ring timeout, or reset. Both read-only package views detached. The CPU-patched run recorded 979 flips after the transition marker through the final report at 895.1 seconds, with 2,486,705 refused operations out of 2,679,711 released.

The flag reduced time to the first heavy 3D report by **160.8 seconds**. Black presentations and cascades from page-table writers that failed to render still blocked visible gameplay. These runs did not produce an open-world FPS measurement.

Both runs left linked call programs disabled. At 610.7 seconds in the CPU-patched run, PSVI continued to report refused call programs and page-table writers. Its later root diagnostic attributed 1,985 same-frame dependent refusals in one frame to a call program that could not supply a module. The remaining suspected causes include writer refusals and dependency limits even when the call-program option is enabled.
