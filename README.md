<div align="center">
  <img src="assets/mark.svg" width="72" alt="">
  <h1>LastCopy</h1>
  <p><strong>Find duplicate files on Windows and Mac. Choose which copy stays.</strong></p>
  <p>Free to use · All features included · No account or subscription · English and Russian</p>
  <p><a href="https://github.com/cloudikapple-cpu/LastCopy/releases/download/v1.0.0/LastCopy-1.0.0-Windows-x64-Setup.exe"><strong>↓ Download for Windows x64</strong></a>　·　<a href="https://github.com/cloudikapple-cpu/LastCopy/releases/download/v1.0.0/LastCopy-1.0.0-macOS-Universal.zip"><strong>↓ Download for macOS</strong></a></p>
  <p><a href="README.ru.md">По-русски</a> · <a href="https://cloudikapple-cpu.github.io/LastCopy/#try">Try the interactive example</a> · <a href="BENCHMARKS.md">Benchmarks</a> · <a href="https://github.com/cloudikapple-cpu/LastCopy/releases/tag/v1.0.0">Checksums and release notes</a></p>
</div>

**Public beta 1.0.0.** Windows 11 x64 and macOS 12.3+ (Apple Silicon and Intel). These builds have no publisher certificate or Apple notarization. Your system may warn or block installation. [Read the installation notes](#install) before opening the download.

## Two names, one video

You found a video in Downloads. Is it already in the family archive under a different name? Pick the file as a reference, include both folders and protect the archive. LastCopy compares the contents byte by byte. You see the paths before anything moves.

![Example scan with Alps.mp4 protected in the family archive and IMG_3412.mp4 selected in Downloads](assets/review-en.png)

- **Exact duplicates.** Compare folders and drives together, exclude subfolders, filter groups, save profiles and export CSV. Start from Finder or File Explorer.
- **Similar photos.** Compare resized or recompressed JPEG, PNG and WebP images side by side. These results are view-only.
- **Recovery.** Moving files to the system Trash requires confirmation and a fresh check. At least one checked copy stays in each group. Restore while the item is still in Trash, the original folder is available and the name is free.
- **Local scans.** No account or file uploads. Optional alerts watch one chosen folder while the app is open. The optional update check contacts GitHub for public release information without sending your files or paths.

On a synthetic 100,000-file dataset, a repeat scan took **2.57 seconds** on an Apple M5 with a warm cache. [See the method, memory use and comparison with Czkawka](BENCHMARKS.md).

## Install

| Platform | Download | Instructions |
| --- | --- | --- |
| Windows 11 x64 | [Setup.exe](https://github.com/cloudikapple-cpu/LastCopy/releases/download/v1.0.0/LastCopy-1.0.0-Windows-x64-Setup.exe) | Run the installer. Microsoft Edge WebView2 is required. Windows may show an unknown publisher warning. |
| macOS 12.3+ | [Universal ZIP](https://github.com/cloudikapple-cpu/LastCopy/releases/download/v1.0.0/LastCopy-1.0.0-macOS-Universal.zip) | Unzip and move LastCopy to Applications. This build is ad hoc signed, without Developer ID or notarization. [Apple’s safety guide](https://support.apple.com/en-us/102445). |

Verify the [SHA-256 checksums](https://github.com/cloudikapple-cpu/LastCopy/releases/download/v1.0.0/SHA256SUMS.txt). Start with a test folder and keep a backup. A scan only covers accessible files in the locations you select. Copy sizes may differ from the space recovered.

[See the start screen](assets/start-en.png) · [Report a problem or suggest a feature](https://github.com/cloudikapple-cpu/LastCopy/issues/new/choose). Please use fictional paths in public reports.

If LastCopy helped you sort an archive, **star this repository** so others can find it.

LastCopy is freeware. This repository hosts downloads, the website and feedback. The application source remains private. The automatically generated “Source code” archives contain the public project page. Third-party notices are available in Settings and on the release page.
