<p align="center">
  <img src="assets/icon.webp" alt="CelSuite QR ChromaBeam icon" width="130" style="border-radius: 50%;" />
</p>

<h1 align="center">CelSuite QR ChromaBeam</h1>

<p align="center">
  <b>Optical, air-gapped file transfer over light</b><br/>
  Native Kotlin Android app · PySide6 desktop suite · LT fountain codes · 1/2/3-bit RGB matrices
</p>

<p align="center">
  <a href="https://github.com/HenryJayZ/CelSuite_QR_Chromabeam/releases"><img src="https://img.shields.io/github/v/release/HenryJayZ/CelSuite_QR_Chromabeam?color=5EEAD4&style=for-the-badge" alt="Latest release" /></a>
  <a href="https://github.com/HenryJayZ/CelSuite_QR_Chromabeam/actions"><img src="https://img.shields.io/github/actions/workflow/status/HenryJayZ/CelSuite_QR_Chromabeam/build_and_release.yml?style=for-the-badge" alt="Build status" /></a>
  <img src="https://img.shields.io/badge/platforms-Android%20%7C%20Linux%20%7C%20Windows-A78BFA?style=for-the-badge" alt="Platforms" />
  <img src="https://img.shields.io/badge/network-100%25%20offline-FBBF24?style=for-the-badge" alt="100% offline" />
</p>

<p align="center">
  <img src="assets/banner.webp" alt="ChromaBeam banner" width="820" style="border-radius: 14px;" />
</p>

---

## Overview

**CelSuite QR ChromaBeam** is an optical file-transfer protocol for devices that must stay
physically isolated: screens transmit, cameras receive, and nothing ever touches a network,
Bluetooth radio or cable.

Two implementations share one wire format:

- **Android (Kotlin)** – a fully native app (`android/`) with a CameraX receiver, pure-Kotlin
  optical tracking, animated matrix sender and Downloads-based file saving.
- **Desktop (PySide6)** – a unified transmit/receive workstation (`desktop_app.py`) with
  webcam capture and fullscreen matrix output.

The Python implementation in `core/` is the reference: layout constants, the fountain PRNG
and the packet format are mirrored bit-for-bit in Kotlin and validated by cross-language
fixtures.

## Highlights

| Feature | Detail |
|---|---|
| **Multi-mode color** | 1-bit monochrome (2 colors), 2-bit (4 colors), 3-bit RGB (8 colors) |
| **Grid densities** | 32×32, 48×48, 64×64 with module-scaled anchors |
| **Fountain coding** | Luby Transform droplets + Robust Soliton distribution, GF(2) incremental solver |
| **Loss tolerance** | Any K(1+ε) droplets in any order reconstruct the file |
| **Integrity** | CRC32 per frame rejects blurred/shaken captures before the solver |
| **Orientation** | 4-way rotation invariance (0°/90°/180°/270°) |
| **Auto discovery** | Receiver sweeps density, color mode and rotation until a valid packet appears |
| **Ergonomic anchors** | Four real QR-style 1:1:3:1:1 finder patterns, one per corner |
| **Tiny Android APK** | ~1.1 MB release build: no native imaging payload, R8 + resource shrinking |

## Architecture

```
┌──────────────────────────┐        light        ┌──────────────────────────┐
│ Sender                   │  ─────────────────▶ │ Receiver                 │
│ PySide6 / Kotlin UI      │                     │ Kotlin / PySide6         │
└───────────┬──────────────┘                     └───────────┬──────────────┘
            │ LTEncoder                                      │ OpticalTracker
            ▼                                                ▼
   protocol packet ──▶ color matrix ──▶ camera ──▶ MatrixDecoder
                                                           │
                                                           ▼
                                                     LTDecoder ──▶ file
```

### Frame format

```
+-----------+----------+----------+----------+----------+-----------+----------+
| Magic (2B)| File ID  | K blocks | Block sz | Seed     | Payload   | CRC32    |
| 0x43 0x42 | uint16_be| uint32_be| uint16_be| uint32_be| blockSize | uint32_be|
+-----------+----------+----------+----------+----------+-----------+----------+
```

The sender prepends a metadata block to the file before fountain encoding:

```
[ filesize uint32 ][ nameLen uint8 ][ name ][ mimeLen uint8 ][ mime ]
```

### Matrix geometry

- Four 7-module finder patterns (`1:1:3:1:1`) in **all four corners**, each with a
  1-module white separator. Four measured anchors give a true projective homography,
  not three points plus a guessed fourth.
- Calibration swatches (black, red, green, blue, white) on the top border.
- Alternating timing tracks on the top and bottom borders.
- Every remaining cell is a data cell, filled row-major.

## Quick start

### Android

```bash
cd android
./gradlew :app:assembleRelease
# APK: android/app/build/outputs/apk/release/app-release.apk
```

Or open `android/` in Android Studio. The app asks for camera permission only when the
receiver starts; received files are written to `Downloads/ChromaBeam` on Android 10+.

### Desktop

```bash
pip install -r requirements-desktop.txt
python desktop_app.py
```

Use **Beam Sender** to pick a file and project the matrix, and **Optical Receiver** to
scan it with a webcam.

## Testing

```bash
# Python reference suite
python -m pytest tests/ -q

# Kotlin/Android parity suite
cd android && ./gradlew :app:testDebugUnitTest
```

The Python suite covers protocol round-trips, fountain recovery, tracker behaviour and
full optical loopbacks (rotation, tilt, blur, noise, UI clutter, file transfer). The Kotlin
suite compares the native port against fixtures generated by the Python reference:

```bash
python scripts/generate_parity_vectors.py --source .
```

## Repository layout

```
core/                 Python reference protocol, fountain and matrix
desktop_app.py        PySide6 unified desktop app
desktop_receiver/     OpenCV tracker, color classifier, headless receiver
android/              Native Kotlin Android app (Gradle project)
scripts/              Parity-fixture generator, desktop packaging
tests/                Python test suite
docs/                 Architecture notes and changelog
assets/               Icons, banner and wallpaper
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Changelog](docs/CHANGELOG.md)
- [Android module](android/README.md)

<p align="center">
  <img src="assets/footer.webp" alt="CelSuite footer" width="100%" />
</p>
