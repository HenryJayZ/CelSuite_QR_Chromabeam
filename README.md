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

Two apps share one wire format: a fully native Kotlin Android app with a CameraX receiver
and an animated matrix sender, and a unified PySide6 desktop workstation with webcam capture
and fullscreen matrix output.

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
| **Tiny Android APK** | ~1.1 MB release build, no native imaging payload |
| **Air-gapped** | Zero internet, Bluetooth, Wi-Fi or cables |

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

## Download

Grab the latest Android APK or desktop binary from
[**Releases**](https://github.com/HenryJayZ/CelSuite_QR_Chromabeam/releases):

- 📱 **Android** – one small APK for arm64 and 32-bit ARM devices (debug-signed, enable
  "install unknown apps" to sideload)
- 🐧 **Linux x86_64** – compact onefile binary
- 🪟 **Windows x64** – compact onefile `.exe`

Source code is maintained in a private repository; this repository is the public
release and documentation page.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Changelog](docs/CHANGELOG.md)

<p align="center">
  <img src="assets/footer.webp" alt="CelSuite footer" width="100%" />
</p>
