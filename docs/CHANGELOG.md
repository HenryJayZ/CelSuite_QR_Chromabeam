# Changelog

## 2612.22.2

### Changed
- Android receiver is now 100% pure Kotlin: grayscale conversion, perspective warp and
  cell sampling moved from OpenCV into `core/ImagePipeline.kt`. The OpenCV dependency is
  gone entirely.
- Release builds enable R8 minification and resource shrinking.
- The release APK dropped from **47.5 MB to 1.1 MB** with the same user-facing features.
- Desktop packaging trims Qt translations/plugins and unused Python packages, and uses
  headless OpenCV to avoid shipping a second Qt copy. Measured release binaries:
  Linux onefile **86.1 MB** (was 99.3 MB) and Windows **62.5 MB** (was 65.7 MB).

## 2612.22.1

### Changed
- Brand refresh from the new woven wallpaper: circular icon (WebP/PNG/ICO and Android
  launcher mipmaps), full-width footer strip and the master wallpaper itself.

## 2612.22.0

### Changed
- **Protocol v2**: the block count is now `uint32` (header is 14 bytes instead of 12), removing
  the 65,535-block ceiling. Matrix capacities now allow streams from ~4.7 MiB up to ~69 MiB
  per transfer depending on density and color mode, instead of silently wrapping.
- Sender block size uses the shared `PACKET_OVERHEAD` constant (header + CRC), so a packet can
  never overflow the matrix cell budget after a header change.

### Fixed
- Robust Soliton CDF is cached per K in Python and Kotlin. Previously every droplet rebuilt
  the O(K) distribution, which made large transfers quadratic.
- LT decoder reduction now only visits indices present in the droplet instead of every solved
  block, removing another O(K) cost per droplet.
- Sender capacity guards: files over the 4 GB metadata limit and block sizes outside the
  protocol field are rejected with a clear message instead of producing corrupt frames.
- Android: added launcher icons for all densities.

### Added
- Large-transfer tests: 512 KB with 30% loss in Python and 256 KB with 30% loss in Kotlin.
- uint32 block-count round-trip tests in both languages.

## 2612.21.1

### Added
- Native Kotlin Android application (`android/`): animated matrix sender with file picker,
  CameraX receiver with OpenCV tracking, progress HUD and Downloads-based file saving.
- Kotlin ports of the protocol, LT fountain, color-matrix layout, adaptive classifier,
  tracker pipeline and transfer session.
- Cross-language parity suite: JSON/PNG fixtures generated from the Python reference are
  replayed by Android JVM tests (packets, droplets, layouts, tracker frames, full file
  transfer with rotation).
- `scripts/generate_parity_vectors.py` to regenerate those fixtures.

### Fixed
- Finder-pattern scanline detector now tolerates anchors flush against dark backgrounds
  and matrix edges; vertical cross-section picks the closest ratio match instead of the
  first nearby false hit.
- Rotated/tilted anchor centers are refined from the isolated dark-core centroid instead
  of a biased horizontal/vertical scanline center.
- Radial 2D anchor verification rejects random noise and text strokes while accepting
  blurred, rotated and partly occluded finder patterns.
- Reconstructed file extraction now skips the metadata prefix and keeps the file tail
  (`split_file_stream`); previously the saved file started with metadata bytes and was
  truncated.

### Changed
- Retired the Kivy Android WebView shell, the web receiver and the offline single-file
  HTML export. The native Android app replaces them.
- Removed duplicate PyQt6 sender, scratch experiments, debug scripts and generated test
  images.
- Repository consolidated into `core/`, `desktop_app.py`, `desktop_receiver/`,
  `android/`, `scripts/`, `tests/`, `docs/` and `assets/`.
