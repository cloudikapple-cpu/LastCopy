# LastCopy 1.0.0 performance

**100,000 files, 50,000 pairs, 2.57 seconds** on a repeat scan. LastCopy 1.0 used 14.8% less elapsed time than 0.9 in this test. Czkawka used less CPU time, and was slightly faster when both scanners ran without their own caches.

| Scanner | 100,000 files | CPU time | Peak RSS | 1 GiB of video |
| --- | ---: | ---: | ---: | ---: |
| LastCopy 0.9, no cache | 4.13 s | 7.79 s | 61.7 MiB | 164.7 ms |
| LastCopy 1.0, no cache | 3.67 s | 6.87 s | 67.8 MiB | 164.5 ms |
| Czkawka 12.0.2, no cache | 3.64 s | 3.52 s | 173.8 MiB | 573.7 ms |
| LastCopy 0.9, warm index | 3.01 s | 5.51 s | 101.5 MiB | 26.3 ms |
| LastCopy 1.0, warm index | 2.57 s | 4.62 s | 98.4 MiB | 26.5 ms |
| Czkawka 12.0.2, cache enabled | 3.54 s | 3.44 s | 188.5 MiB | 156.0 ms |

Medians of three runs on an Apple M5 Mac, local APFS, warm OS cache. CPU and memory refer to the small-file test. LastCopy used balanced mode and a serialized index. Czkawka CLI used HASH with BLAKE3, minimum one byte, deletion off. Its cache may skip small files. These measurements exclude the desktop interface and LastCopy’s disk sync. Results vary by drive and file mix.

- Small files were 4 KiB each. With its index, LastCopy read 391 MiB of file content instead of 781 MiB. It still compared matching files byte by byte.
- Eight 128 MiB MP4 files had common edges and two matching pairs. This measures exact file comparison without video decoding.
- For a separate photo test, 60 generated PNG patterns and 40 smaller versions yielded all 40 expected pairs in both apps. The synthetic patterns cannot predict accuracy on personal photos.

[Raw timing data](benchmarks.csv) · [English](README.md) · [Русский](README.ru.md)
