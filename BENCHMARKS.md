# Repeated scans in LastCopy 0.8

On a synthetic archive of **100,000 small files**, LastCopy found all 50,000 duplicate pairs. A repeat scan read half as many bytes of file content as the first pass.

| Test | 0.7 | 0.8 building the index | 0.8 reusing the index |
|---|---:|---:|---:|
| 100,000 files of 4 KiB | 6.22 s | 4.99 s | 3.77 s |
| Peak memory, small-file test | 69 MiB | 92 MiB | 101 MiB |
| File content read, small-file test | 781 MiB | 781 MiB | 391 MiB |
| Eight 128 MiB MP4 files | 165 ms | 165 ms | 25 ms |

## How to read these numbers

- Median of three runs of the comparison engine on an Apple M5 Mac and local APFS storage. The operating system cache was warm. The index was serialized between processes. Disk sync and application rendering are outside these timings.
- The MP4 fixtures used identical edges and controlled padding to create two matching pairs. The test compares file bytes, without decoding frames or finding visually similar videos.
- The warm small-file runs ranged from 3.55 to 5.93 seconds. The index trades memory for less repeated reading. Files that can be compared directly in pairs may see little change.
- LastCopy still compares bytes before confirming duplicates. Your storage, file mix and system load affect the result.

[Back to LastCopy](README.md)
