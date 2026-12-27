<div align="center">
  <img src="assets/mark.svg" width="72" alt="">
  <h1>LastCopy</h1>
  <p><strong>Find exact duplicates. Choose which copy stays.</strong></p>
  <p>Local file comparison for macOS and Windows · Version 0.8.0 · Private beta</p>
  <p><a href="https://cloudikapple-cpu.github.io/LastCopy/#try">Try the interactive example</a> · <a href="README.ru.md">По-русски</a> · <a href="BENCHMARKS.md">Benchmarks</a> · <a href="https://github.com/cloudikapple-cpu/LastCopy/issues/new/choose">Give feedback</a></p>
</div>

![LastCopy showing the choices to scan folders or find copies of one file](assets/start.png)

## Where else did I save this file?

You have a trip video in your archive and a second copy in Downloads under a different name. Drop one file into LastCopy, choose the folders to check, and see which copies match byte for byte. You can also scan several folders at once.

1. **Protect the archive.** Include a folder in the comparison while keeping its files out of the removal list.
2. **Review the paths.** Filter by name, type or size. Compare copies side by side, then choose which files to keep.
3. **Move duplicates to Trash.** LastCopy checks the files again and requires confirmation. You can undo a move while the items remain in the system Trash and their previous paths are free.

![Example of a filtered result with one video marked to keep and one to move to Trash](assets/review.png)

## What stays on your computer

Scanning works offline without an account. LastCopy compares non-empty files in the locations you select. It skips unavailable cloud placeholders. A scan cannot tell you whether another copy exists outside the checked locations.

Saved profiles contain local paths. The optional scan cache stores file metadata and fingerprints. The restore history is separate. Clearing the scan cache keeps your profiles and restore history intact.

## Availability

This repository is the public project page. The application source is private. **There is no public installer yet.** The current interface is in Russian. The Apple Silicon build has been tested on macOS. Windows x64 has passed cross-checks and still needs native testing.

[Follow releases](https://github.com/cloudikapple-cpu/LastCopy/releases) or [suggest a workflow to test](https://github.com/cloudikapple-cpu/LastCopy/issues/new/choose). Please use fictional filenames in public reports.

[Cache settings in dark mode](assets/settings.png)
