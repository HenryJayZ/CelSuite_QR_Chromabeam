# Changelog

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
- JS matrix renderer paints the white anchor separator like the Python reference.

### Changed
- Retired the Kivy Android WebView shell, the web receiver and the offline single-file
  HTML export. The native Android app replaces them.
- Removed duplicate PyQt6 sender, scratch experiments, debug scripts and generated test
  images.
- Repository consolidated into `core/`, `desktop_app.py`, `desktop_receiver/`,
  `android/`, `scripts/`, `tests/`, `docs/` and `assets/`.
