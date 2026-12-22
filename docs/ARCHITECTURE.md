# Architecture

## Design principle: one wire format, one source of truth

The Python implementation in `core/` defines the protocol. Every other implementation
(desktop receiver, Kotlin Android app) must produce identical bytes for identical input.
This is enforced mechanically:

- `scripts/generate_parity_vectors.py` runs the Python reference and writes JSON/PNG
  fixtures into `android/app/src/test/resources/parity/`.
- Android JVM tests replay those fixtures through the Kotlin port and compare packet
  bytes, fountain droplet indices, matrix cell order, tracker candidates, homography and
  a complete file transfer.

If a constant or formula changes in `core/color_matrix.py`, `core/protocol.py` or
`core/fountain.py`, regenerate the fixtures and the Kotlin tests fail until the port is
updated.

## Components

### Python reference (`core/`)

| Module | Responsibility |
|---|---|
| `protocol.py` | 14-byte big-endian v2 header (uint32 block count), CRC32 trailer, file metadata block, stream splitting |
| `fountain.py` | Mulberry32 PRNG, Robust Soliton CDF, droplet sampling, LT encoder/decoder |
| `color_matrix.py` | Grid layout, palettes, finder anchors, separators, calibration/timing cells, pack/unpack |

### Desktop receiver (`desktop_receiver/`)

`tracker.py` is the optical front end:

1. **Scanline detector** – walks rows for dark/light/dark/light/dark runs matching the
   finder ratio. The three inner runs determine the module size and exact center, so
   anchors flush against a dark background still match. A vertical cross-section
   confirms each hit.
2. **Contour detector** – a `RETR_TREE` hierarchy pass over four binarizations as a second
   opinion for partially occluded anchors.
3. **Refinement** – the isolated dark core is a compact connected component under any
   rotation; its centroid and area recover the exact center and marker width.
4. **2D verification** – 16 radial profiles must each show dark core → light ring →
   dark outer ring with the expected radius ratio. This rejects noise and 1-D
   coincidences that a scanline alone would accept.
5. **Quad selection** – enumerate candidate quadruples, score convexity, area, side and
   diagonal regularity, corner angles and anchor-size uniformity.
6. **Homography** – map the four measured anchor centers to their canonical positions
   for the chosen density, then warp and sample cell centers.

`color_classifier.py` provides adaptive RGB thresholds calibrated from the matrix
calibration swatches.

### Android app (`android/`)

- `core/Protocol.kt`, `core/Fountain.kt`, `core/ColorMatrix.kt` – direct ports.
- `core/TrackerCore.kt` – the entire tracker pipeline operating on an `IntArray`
  grayscale frame. No native dependency, so it runs under JUnit on the JVM.
- `core/ImagePipeline.kt` – pure-Kotlin RGBA conversion, grayscale, perspective warp and
  cell sampling; the Android receiver carries no OpenCV payload.
- `core/MatrixDecoder.kt` – density/mode/rotation sweep with a cached fast path.
- `core/TransferSession.kt` – sender packet source, receiver LT session and metadata-aware
  file extraction.
- `ui/` – `MatrixView` (crisp cell bitmap + beam sweep), `CameraController` (CameraX
  RGBA analysis), `TrackerOverlayView`, sender and receiver panels.

Camera frames are RGBA_8888 from CameraX, converted to packed RGB in pure Kotlin. Analysis is
throttled and runs on a single background executor; UI updates are posted to the main
thread.

## Reliability notes

- Every frame carries CRC32, so corrupted optical reads are dropped before entering the
  fountain solver.
- The metadata block is prepended to the file stream; extraction must skip it. Slicing
  the reconstructed stream to `filesize` from byte zero keeps the metadata prefix and
  truncates the tail (fixed in `split_file_stream`).
- The decoder combines ripple peeling with incremental GF(2) elimination, so it recovers
  from arbitrary droplet order and loss.
- Anchor detection requires agreement between horizontal, vertical and 16 radial
  profiles; random noise cannot assemble a quad.
