<p align="center"><img src="resources/icons/lumaflow.png" width="128" alt="LUMAFLOW logo"></p>

<h1 align="center">LUMAFLOW</h1>

<p align="center">
  <b>Real-time visual effects · media server · pixel mapping · spatial lighting effects · show control</b><br>
  Native C++20 / Qt 6 / OpenGL for Windows, macOS (Apple Silicon and Intel) and Linux
</p>

<p align="center">
  <a href="https://github.com/catalyst-91/LumaFlow/releases/latest"><img src="https://img.shields.io/github/v/release/catalyst-91/LumaFlow?label=release" alt="Latest release"></a>
  <a href="https://github.com/catalyst-91/LumaFlow/actions/workflows/build.yml"><img src="https://github.com/catalyst-91/LumaFlow/actions/workflows/build.yml/badge.svg" alt="Build status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue" alt="MIT licence"></a>
</p>

![LUMAFLOW live workspace](documentation/screenshots/01_main_live.png)

LUMAFLOW generates and plays back GPU visuals and drives LED walls, pixel strips and lighting fixtures from them. It runs
on its own as a VJ and media server, or as a fixture under a lighting console: a **grandMA3** or **ChamSys MagicQ**
operator patches it like any other device and controls effects, layers, colours and cues over **Art-Net, sACN, OSC or MIDI**.

It works completely offline. Nothing in a show depends on a cloud service.

---

## Contents

- [Download](#download)
- [Features](#features)
- [Screenshots](#screenshots)
- [Getting started](#getting-started)
- [Lighting console integration](#lighting-console-integration)
- [Command-line tools](#command-line-tools)
- [Building from source](#building-from-source)
- [Plugin SDK](#plugin-sdk)
- [Architecture](#architecture)
- [Documentation](#documentation)
- [Verification status and known limitations](#verification-status-and-known-limitations)
- [Licence](#licence)

---

## Download

Get the installers from the **[latest release](https://github.com/catalyst-91/LumaFlow/releases/latest)**.

| Platform | Download | Requirements |
|---|---|---|
| macOS, Apple Silicon (M1 and later) | [`LUMAFLOW-3.0.0-macOS-arm64.dmg`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/LUMAFLOW-3.0.0-macOS-arm64.dmg) | macOS 15 (Sequoia) or later |
| macOS, Intel | [`LUMAFLOW-3.0.0-macOS-x86_64.dmg`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/LUMAFLOW-3.0.0-macOS-x86_64.dmg) | macOS 15 (Sequoia) or later |
| Windows, installer | [`lumaflow-3.0.0-win64.exe`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/lumaflow-3.0.0-win64.exe) | Windows 10/11 x64 |
| Windows, portable | [`lumaflow-3.0.0-win64.zip`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/lumaflow-3.0.0-win64.zip) | Windows 10/11 x64 |
| Linux, Debian/Ubuntu | [`lumaflow_3.0.0_amd64.deb`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/lumaflow_3.0.0_amd64.deb) | Ubuntu 24.04 x86_64 |
| Linux, any distribution | [`LUMAFLOW-3.0.0-x86_64.AppImage`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/LUMAFLOW-3.0.0-x86_64.AppImage) | x86_64, glibc 2.39+ |
| Linux, tarball | [`lumaflow-3.0.0-Linux.tar.gz`](https://github.com/catalyst-91/LumaFlow/releases/latest/download/lumaflow-3.0.0-Linux.tar.gz) | x86_64 |

All platforms need an **OpenGL 3.3** capable GPU (any GPU from the last decade). 1080p at 60 fps needs a dedicated or recent
integrated GPU.

**First launch on macOS:** the app is ad-hoc signed but not notarised. Right-click **LUMAFLOW** in Applications and choose
**Open**, or allow it under System Settings → Privacy & Security.<br>
**First launch on Windows:** the installer is not code-signed. If SmartScreen appears, choose **More info**, then **Run anyway**.<br>
**Linux:** `sudo apt install ./lumaflow_3.0.0_amd64.deb`, or `chmod +x LUMAFLOW-3.0.0-x86_64.AppImage` and run it.

Every release also includes the [user manual](documentation/LUMAFLOW_Professional_User_Manual.pdf) (82 pages), the
[quick start guide](documentation/LUMAFLOW_Quick_Start_Guide.pdf), a narrated demo video and `SHA256SUMS.txt`.

---

## Features

### Visuals
- **37 built-in GPU effects:** particles, energy, geometry and organic families, plus glitch, strobe, gradient, text, logo,
  audio spectrum, waveform, feedback tunnel, solid colour and test patterns. Every effect exposes speed, scale, colour A/B and four effect-specific parameters.
- **6-layer compositor** with alpha, additive, multiply, screen and masked blending, per-layer masks, solo, opacity and transforms.
- **Preview / program** workflow: build the next look on preview, then **TAKE** it to program with a timed crossfade.
- **Node-based effect editor** with 60+ node types (noise, shapes, maths, colour, time, audio, feedback), subgraphs and custom GLSL
  nodes. Graphs compile to GLSL and are validated on the GPU before they can go live.
- **Media playback** through FFmpeg: video with background decoding, in/out points, looping and cached reverse; still images;
  text and logo layers. A searchable SQLite media library with thumbnails.
- **Effect assistant:** describe a look ("slow blue plasma with gold particles on the beat") and get a layer preset, node graph or
  spatial effect. The built-in generator runs locally. An optional external model can be configured to generate GLSL.

### Pixel mapping and fixtures
- **Pixel mapping** for LED strips, matrices (zigzag, any start corner) and patched fixtures, with gamma, brightness limiter and
  address-conflict detection.
- **GDTF import and export** (including multi-instance geometry) and **MVR import and export**, with automatic capability
  detection (dimmer, RGB, RGBW, RGBA, RGBWA, RGBWA+UV, CMY, pan/tilt, strobe).
- **Colour engine:** virtual dimmer for fixtures without one, RGB to RGBW/RGBWA conversion, per-fixture calibration and white point.
- **3D stage view** showing every fixture at its real position with its live colour.
- **Spatial effects** that follow fixture positions rather than patch order: 16 ordering modes (left-right, centre-out, radial,
  radial, diagonal, symmetrical, mirrored, random, custom grid...), with wings, blocks, groups, bounce and reproducible random.

### Control and show
- **Protocols:** Art-Net 4 (in/out, ArtPoll, ArtSync), sACN E1.31 (multicast and unicast, priority), OSC 1.0 over UDP,
  MIDI 1.0 (notes, CC, program change, pitch bend), MIDI Time Code and LTC.
- **Bidirectional mapping:** learn any input to any parameter, with scaling, inversion, deadband, smoothing, edge triggers and
  soft takeover. Ownership policies (last change wins, console priority, touch priority, locked) decide which source controls a value.
  Feedback goes back to motorised faders and OSC surfaces without loops.
- **Show control:** cue lists with follow and wait times, scenes, presets, and a multi-track timeline with keyframes, event tracks
  and timecode chase.
- **Audio analysis:** FFT bands, beat detection and BPM drive any parameter. A photosensitive-safety limiter caps strobe
  rates at 3 Hz by default (WCAG 2.3.1).
- **Outputs:** windowed and fullscreen outputs with region mapping, DMX, recording to video, and **NDI®**, **Spout** (Windows) and
  **Syphon** (macOS) stream outputs. Output modules can be added as plugins.
- **Remote and multi-machine:** a browser remote with token-based roles, and multi-instance sync over UDP multicast.

### Reliability
- Autosave, versioned backups and crash recovery that reopens the last good state.
- A render watchdog, shader error isolation (a broken shader keeps the last working version on screen) and **safe mode**
  (`--safe-mode`), which starts without plugins, custom effects, DMX output or remote control.
- Plugins are probed in a separate process first, so a crashing plugin is reported instead of taking the show down.

---

## Screenshots

| | |
|---|---|
| ![Effects library](documentation/screenshots/02_effects_library.png) **Effects library** | ![Node editor](documentation/screenshots/03_node_editor.png) **Node-based effect editor** |
| ![Pixel mapper](documentation/screenshots/04_pixel_mapper.png) **Pixel mapper** | ![3D stage](documentation/screenshots/06_stage_3d.png) **3D stage and spatial effects** |
| ![Console links](documentation/screenshots/07_console_links.png) **Console links** | ![Personality](documentation/screenshots/09_personality.png) **Console personality generator** |
| ![Timeline](documentation/screenshots/11_timeline.png) **Timeline** | ![Layers](documentation/screenshots/18_layers_compositing.png) **Layers and compositing** |

<p align="center"><img src="documentation/screenshots/effects_contact_sheet.png" alt="All built-in effects" width="900"><br><i>The built-in effect library</i></p>

---

## Getting started

1. Install LUMAFLOW for your platform and start it. To explore with a ready-made show, start it with `--demo`
   (`lumaflow --demo`), or open `examples/projects/demo_festival.lumaflow`.
2. **Pick an effect:** double-click an effect in the library to load it on the selected layer, or right-click it and choose
   **Load to preview layer** to prepare it off-air. Adjust speed, scale and colours in the inspector.
3. **Go live:** press **TAKE** to crossfade preview to program.
4. **Add outputs:** under *Output Configuration*, add a fullscreen output for a projector or LED processor, a DMX output for
   fixtures (Art-Net or sACN universe), or an NDI, Spout or Syphon stream.
5. **Map your rig:** in the *Pixel Mapper*, create strips or matrices, or import fixtures from GDTF/MVR. The program image is
   sampled onto every pixel in real time.
6. **Save** the show (`.lumaflow`). Autosave and backups run in the background.

The [quick start guide](documentation/LUMAFLOW_Quick_Start_Guide.pdf) walks through this with screenshots.

---

## Lighting console integration

LUMAFLOW presents itself to a console as a media server fixture. Choose a personality size, patch it on the console, and the
console's encoders and playbacks control LUMAFLOW directly.

| Personality | Channels | What it controls |
|---|---|---|
| Basic | 16 | Master intensity and strobe, layer 1 effect and look, layer 2 effect and opacity, scenes, transitions, cue GO/BACK, blackout, tap tempo, audio reactivity |
| Standard | 32 | Everything in Basic, plus full layer 1 control (colours, effect parameters) and layers 2–3 effect selection |
| Extended | 64 | Full control of layers 1–3 and layer 4 selection |
| Advanced | 128 | Full control of all six layers, plus extended master and audio controls |

- **grandMA3:** import the generated GDTF (`fixture-profiles/gdtf/LUMAFLOW_MediaServer.gdtf`) and follow the setup notes in
  `fixture-profiles/grandma3/`. OSC control and feedback use the `/gma3/...` address space.
- **ChamSys MagicQ:** import the GDTF (MagicQ versions with GDTF support), or build the head in the MagicQ Head Editor from the
  channel sheets in `fixture-profiles/magicq/`.
- **Any console:** the channel layout of every mode is documented in the [DMX channel reference](documentation/DMX_CHANNEL_REFERENCE.md).
  Lower modes are prefixes of higher modes, so upgrading the mode never moves an existing channel.

Personalities are versioned. Changing one needs operator approval, breaking changes are flagged, and you can roll back.

| Interface | Default | Reference |
|---|---|---|
| OSC in | UDP **8000** | [OSC reference](documentation/OSC_REFERENCE.md) |
| MIDI | system MIDI ports (Linux) | [MIDI reference](documentation/MIDI_REFERENCE.md) |
| Art-Net / sACN | universes set per output | [DMX channel reference](documentation/DMX_CHANNEL_REFERENCE.md) |
| Browser remote | HTTP **8080** | User manual, chapter 33 *Remote control* |
| Multi-instance sync | UDP **7700**, multicast 239.255.77.77 | User manual, chapter 34 *Multi-instance synchronisation* |

---

## Command-line tools

`lumaflow-cli` renders and converts without the GUI, for scripting, testing and preparing content:

```bash
lumaflow-cli info                                  # version, GPU, FFmpeg, MIDI and audio backends
lumaflow-cli effects                               # list built-in effects and their parameters
lumaflow-cli render-frame -e plasma -o plasma.png  # render one effect to an image
lumaflow-cli render-all -o previews/               # render every effect to PNG
lumaflow-cli render-video --project show.lumaflow -t 10 -o show.mp4   # render a show's timeline to video
lumaflow-cli benchmark                             # frame times for every effect at the chosen resolution
lumaflow-cli import-gdtf fixture.gdtf              # inspect a GDTF file
lumaflow-cli import-mvr venue.mvr                  # inspect an MVR scene
lumaflow-cli export-profiles -o profiles/          # generate the console personalities (GDTF, CSV, docs)
lumaflow-cli validate-shader my_effect.glsl        # compile-check a custom effect
lumaflow-cli send-osc 127.0.0.1 8000 /lumaflow/master/intensity 0.5
```

Run `lumaflow-cli --help` for every command. Desktop app options: `--demo`, `--safe-mode`, `--data-dir <dir>`,
`--canvas WxH`, `--window-size WxH`.

---

## Building from source

Requirements: CMake 3.21+, a C++20 compiler, Qt 6.4+ (Core, Gui, Widgets, OpenGL, OpenGLWidgets, Network, Xml, Concurrent),
zlib and SQLite. FFmpeg is optional (video playback) and so is ALSA (Linux audio and MIDI).

**Linux (Ubuntu 24.04)**
```bash
sudo apt install ninja-build qt6-base-dev qt6-base-dev-tools libqt6opengl6-dev libgl-dev \
     libavformat-dev libavcodec-dev libswscale-dev libavutil-dev zlib1g-dev libsqlite3-dev libasound2-dev
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
xvfb-run ctest --test-dir build --output-on-failure    # the GPU tests need an OpenGL 3.3 context
cd build && cpack -G "DEB;TGZ"
```

**macOS (Apple Silicon or Intel)**
```bash
brew install qt ffmpeg ninja pkg-config sqlite
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$(brew --prefix qt)" \
      -DSYPHON_FRAMEWORK_DIR=/path/to/dir/containing/Syphon.framework    # optional, enables Syphon
cmake --build build
./installers/macos/package_macos.sh build "$(uname -m)"                   # builds the .app and DMG in dist/
```

**Windows (Visual Studio 2022)**
```powershell
vcpkg install ffmpeg[avcodec,avformat,swscale]:x64-windows zlib:x64-windows sqlite3:x64-windows pkgconf:x64-windows
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Qt\6.7.3\msvc2019_64 `
      -DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_INSTALLATION_ROOT\scripts\buildsystems\vcpkg.cmake
cmake --build build
cd build; cpack -G "NSIS;ZIP"
```
Spout 2 is downloaded and built automatically on Windows (pinned commit).

CMake options: `LUMAFLOW_BUILD_GUI`, `LUMAFLOW_BUILD_TESTS`, `LUMAFLOW_WITH_FFMPEG`, `LUMAFLOW_WITH_ALSA`,
`LUMAFLOW_WITH_SPOUT`, `LUMAFLOW_WITH_SYPHON`, `SYPHON_FRAMEWORK_DIR`.

The [GitHub Actions workflow](.github/workflows/build.yml) builds and packages every platform on each push. Pushing a `v*`
tag publishes a release with all installers attached.

---

## Plugin SDK

Plugins are shared libraries with a plain C ABI (`sdk/include/lumaflow_plugin.h`), so they can be written in C, C++, Rust or
anything else that exports C functions. A plugin can add effects, shader nodes, protocols, fixture importers/exporters,
output modules (frame sinks), media decoders or automation.

```c
#include "lumaflow_plugin.h"
LF_PLUGIN_EXPORT const LfPluginInfo* lf_plugin_query(void) { /* name, version, category, descriptors */ }
LF_PLUGIN_EXPORT int  lf_plugin_init(const LfHostApi* host) { return 0; }   /* optional */
LF_PLUGIN_EXPORT void lf_plugin_shutdown(void) {}                            /* optional */
```

Examples in `sdk/examples/`: `effect_starfield` (an effect) and `output_framegrab` (an output module). There is also
`crashing_plugin`, which demonstrates that a faulty plugin is isolated. Install plugins into `<data dir>/plugins`.

---

## Architecture

| Component | Responsibility |
|---|---|
| `lumacore` | Parameter registry, protocols (Art-Net, sACN, OSC, MIDI, timecode), fixtures, GDTF/MVR, colour engine, pixel mapping, spatial effects, console personalities and mapping, timeline, storage, audio, media, effects, node compiler, remote, sync, plugins, effect assistant, recovery |
| `lumarender` | Offscreen OpenGL renderer on its own thread, adaptive quality, output regions, recorder, NDI/Spout/Syphon outputs |
| `lumaengine` | Owns and connects all subsystems |
| `lumaflow` | Qt Widgets desktop application |
| `lumaflow-cli` | Headless tools |

Each job runs on its own thread: UI and control (60 Hz), render, network, remote HTTP, sync, decoders, audio and watchdog.
The renderer receives immutable snapshots, so network, disk and UI work never stall a frame. Every controllable value has a
stable id (`master.intensity`, `layer2.speed`...), and every input source (console DMX, OSC, MIDI, remote, timeline, sync, UI)
writes through one mapping engine that applies ownership rules. See the [developer guide](documentation/DEVELOPER_GUIDE.md).

```
src/          application and libraries        resources/        shaders, effects, presets, icons
sdk/          plugin SDK and examples           fixture-profiles/ GDTF, grandMA3 and MagicQ files
tests/        Qt Test suites                    examples/         demo show, node graphs, rigs, mappings
installers/   Windows, macOS, Linux packaging   documentation/    manuals and references
```

---

## Documentation

- **[User manual (PDF, 82 pages)](documentation/LUMAFLOW_Professional_User_Manual.pdf)** · **[Quick start guide (PDF)](documentation/LUMAFLOW_Quick_Start_Guide.pdf)**
- References: [OSC](documentation/OSC_REFERENCE.md) · [MIDI](documentation/MIDI_REFERENCE.md) · [DMX channels](documentation/DMX_CHANNEL_REFERENCE.md)
- [Developer guide](documentation/DEVELOPER_GUIDE.md) · [Troubleshooting](documentation/TROUBLESHOOTING.md) · [Compatibility matrix](documentation/COMPATIBILITY_MATRIX.md)
- [Release notes](documentation/RELEASE_NOTES.md) · [Known limitations](documentation/KNOWN_LIMITATIONS.md) · [Hardware validation checklist](documentation/HARDWARE_VALIDATION_CHECKLIST.md)
- Demo video: attached to each release, with script, storyboard and subtitles in `video/`

---

## Verification status and known limitations

| Area | Status |
|---|---|
| Linux | Built and tested on every push: 9 test suites (100 test functions) covering protocols, fixtures, mapping, show, GPU rendering, network loopback, plugins and stream outputs |
| macOS | Built for Apple Silicon and Intel on every push. CI verifies the code signature, launches the bundled CLI and renders a frame on the GPU |
| Windows | Built and packaged on every push; not launched in CI |
| Consoles | Tested against simulated Art-Net, sACN, OSC and MIDI senders and receivers. **Not yet tested with a physical grandMA3 or MagicQ** |
| Hardware | No LED processors, Art-Net nodes or capture/SDI hardware tested yet. Performance figures come from a software renderer; 60 fps at 1080p on real GPUs has not been measured |
| Platform gaps | No native MIDI or audio-capture backends on Windows and macOS yet. Test signal and WAV inputs work everywhere |

The full list is in [KNOWN_LIMITATIONS.md](documentation/KNOWN_LIMITATIONS.md). The
[hardware validation checklist](documentation/HARDWARE_VALIDATION_CHECKLIST.md) covers testing on a real rig. Reports from
real-world use are welcome in [Issues](https://github.com/catalyst-91/LumaFlow/issues).

---

## Licence

LUMAFLOW is released under the [MIT licence](LICENSE).

It uses Qt 6 (LGPLv3, dynamically linked), FFmpeg (LGPL), zlib, SQLite (public domain), ALSA (LGPL), Spout 2 (BSD-2-Clause)
and Syphon (BSD). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
NDI® is a registered trademark of Vizrt NDI AB. The NDI runtime is not bundled; install it from ndi.video to enable NDI output.
grandMA3 is a trademark of MA Lighting Technology GmbH, and MagicQ of ChamSys Ltd.
