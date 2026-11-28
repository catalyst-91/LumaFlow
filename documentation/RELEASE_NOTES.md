# LUMAFLOW 3.0.0

The first major release of LUMAFLOW: a native C++20 / Qt 6 application for real-time visual effects, media serving,
pixel mapping, spatial lighting effects and show control. It runs standalone, or under a grandMA3 or ChamSys MagicQ console
via Art-Net, sACN, OSC and MIDI.

## Downloads

| Platform | File | Notes |
|---|---|---|
| **macOS, Apple Silicon** (M1 and later) | `LUMAFLOW-3.0.0-macOS-arm64.dmg` | macOS 15 (Sequoia) or later. Ad-hoc signed, not notarised: right-click the app, then **Open**, the first time |
| **macOS, Intel** | `LUMAFLOW-3.0.0-macOS-x86_64.dmg` | As above |
| **Windows 10/11, x64** | `lumaflow-3.0.0-win64.exe` | Installer with Start-menu and desktop shortcuts. Not code-signed: SmartScreen asks once (**More info**, then **Run anyway**) |
| Windows 10/11, x64 | `lumaflow-3.0.0-win64.zip` | Portable: unzip and run `bin/lumaflow.exe` |
| **Linux x86_64** (Ubuntu 24.04) | `lumaflow_3.0.0_amd64.deb` | `sudo apt install ./lumaflow_3.0.0_amd64.deb` |
| Linux x86_64 (any distribution) | `LUMAFLOW-3.0.0-x86_64.AppImage` | `chmod +x` it and run it |
| Linux x86_64 | `lumaflow-3.0.0-Linux.tar.gz` | Plain install tree under `usr/` |
| Documentation | `LUMAFLOW_Professional_User_Manual.pdf`, `LUMAFLOW_Quick_Start_Guide.pdf` | 82-page manual, plus a quick start |
| Demo | `LUMAFLOW-3.0.0-Demo.mp4` | Narrated product demo recorded from the real application |

Verify downloads against `SHA256SUMS.txt`.

## Highlights

* **37 built-in GPU effects**: particles, energy, geometry, organic, text and logo, audio spectrum and waveform, feedback, test patterns
* **6-layer compositor** with alpha, additive, multiply, screen and masked blending, masks, solo, and preview/program with timed TAKE
* **Node-based effect editor** that compiles to GLSL: 60+ node types, subgraphs, custom GLSL nodes and live GPU-validated preview
* **Video and images** via FFmpeg, with background decoding, in/out points, loop and cached reverse
* **Pixel mapping** for strips, matrices (zigzag, start corner) and patched fixtures, with gamma, limiter and conflict detection
* **GDTF and MVR** import/export, capability detection, virtual dimmer and RGB to RGBW/RGBWA conversion
* **3D stage view** with live fixture colours; spatial effects with 16 ordering modes, wings, blocks, groups and reproducible random
* **Protocols:** Art-Net 4, sACN E1.31, OSC 1.0, MIDI 1.0, MTC and LTC
* **grandMA3 and MagicQ integration:** auto-generated 16/32/64/128-channel personalities (GDTF) with approval, versioning and rollback
* **Bidirectional mapping** with learn, scaling, deadband, smoothing, edge triggers, soft takeover, ownership policies and loop-safe feedback
* **Show control:** cue lists, scenes, presets, and a multi-track timeline with keyframes and event tracks
* **Audio analysis** (FFT bands, beat, BPM), calibration and a photosensitive-safety limiter
* **Stream outputs:** NDI®, Spout (Windows) and Syphon (macOS), plus output-module plugins
* **Remote web UI** with token roles, multi-instance UDP sync, a plugin SDK (C ABI) with out-of-process probing, and an effect assistant
* **Reliability:** autosave, versioned backups, crash recovery, last-known-good, render watchdog and safe mode

## How this release was verified

* **Linux:** 9 automated test suites (100 test functions, including GPU, network loopback and plugin isolation) pass in CI
  under Xvfb + Mesa. The `.deb` was installed and run on Ubuntu 24.04.
* **macOS:** both DMGs are built on GitHub's Apple Silicon and Intel runners. Each build checks the bundle with
  `codesign --verify --deep --strict`, launches the bundled `lumaflow-cli`, lists all 37 effects and renders a frame on the GPU.
* **Windows:** built with MSVC, Qt 6.7 and Spout 2, then packaged with windeployqt and CPack (NSIS + ZIP). CI does not launch it.

## Known limitations

No physical lighting console, LED hardware or video-output hardware was available. Console integration was tested against
simulated senders and receivers, and NDI against a test double of the runtime. The 60 fps at 1080p target needs a hardware
GPU and has not been measured. Windows and macOS have no native MIDI or audio-capture backends yet (test signal and WAV
input work everywhere). See `documentation/KNOWN_LIMITATIONS.md` for the full list.
