# Ensoniq EPS-16 Plus Audio Unit and VST3 Emulator

Hardware-level emulation of the Ensoniq EPS-16 Plus sampler for macOS and
Windows, built as a resizable Audio Unit and VST3 instrument.

This project builds on and references open-source work by Karl Stenerud,
Aaron Giles, Christian Brunschen, MAMEdev, Raw Material Software and their
contributors. See [Credits and third-party work](#credits-and-third-party-work)
and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for provenance and
licence details.

![EPS-16 Plus VST3 panel and keyboard](docs/images/eps16-plus-vst3-panel-keyboard.png)

## 1.1.1

- Added OEX-6 multi-output support: Main plus separate stereo Bus 2, Bus 3 and
  Aux 1 outputs in Audio Unit and VST3, with corrected output labels/routing.
- Routed external MIDI through the original EPS MIDI input, preserving all
  16 channels for OS-controlled MULTI and MONO operation.
- Added polyphonic/channel pressure and channel-aware controller,
  program-change and pitch-bend handling, including CC7, CC64 and CC70.
- Preserved MIDI playback when restoring presets and DAW projects.
- Fixed a Windows crash when starting the emulation.

## 1.0.10

- Added a native 64-bit Windows VST3 build and cloud build workflow.
- Added compatibility with older EFE exchange files whose header begins with
  uppercase `EPS File:` instead of the newer `Eps File:` spelling.

## 1.0.9

- Added a universal Audio Unit v2 build alongside the universal VST3.
- Added EFE instrument import through the emulator LOAD control and more
  tolerant handling of physical HFE captures with damaged or unformatted
  sectors.
- Added experimental read-only SCSI CD-ROM ISO mounting for loading instruments
  from EPS CD-ROM libraries and their ISO backups, including reliable repeated
  instrument replacement from the same image.
- Added experimental Control/Option plus number-key shortcuts for original EPS
  CMD and EDIT pages, with a brief visual acknowledgement glow.
- Fixed repeated PLAY and STOP panel actions after recording a sequence.
- Kept host sampling input aligned to the emulated ADC conversion clock and
  added regression coverage for host resampling and original EPS sample rates.

## 1.0.8

- Fixed pitch and duration of samples recorded below 44.6 kHz. The emulated
  ADC now retains the board oscillator's absolute phase instead of accumulating
  CPU polling latency; the original Ensoniq OS rate table and ES5505 playback
  increments remain unchanged.
- Added an original-OS recording regression covering all seven EPS sampling
  rates and their corresponding ES5505 playback increments.

## 1.0.7

- Added the original EPS-16 Plus Level Detect meter. The VST renders the bar
  count and independent Trigger Sensitivity marker sent by the Ensoniq OS/KPC;
  it does not calculate a separate host-side level.
- Fixed live volume-value updates on the LOAD/Instrument page by decoding the
  original OS direct-cell VFD writes; the page remains cursorless exactly as
  transmitted by the Ensoniq OS.
- Fixed live instrument-name editing so cursor movement and replacement
  characters follow the original OS VFD command stream instead of repeatedly
  redrawing the first letter.
- Increased display polling to 30 Hz for responsive metering while keeping
  ROM/resource discovery and status work on a slower cadence.
- Reduced plug-in CPU overhead by publishing display state once per DAW audio
  block and excluding probe-only 68000 diagnostics from release builds.
- Renamed the public plug-in and package from "EPS-16 Plus Prototype" to
  "Ensoniq EPS-16 Plus". The VST3 identity remains unchanged so existing DAW
  projects and presets remain compatible.

## 1.0.6

- Added direct support for the verified EPS-16 Plus 1.00F split main ROMs.
  Place the unchanged 64 KiB U28/upper and U27/lower dumps together in
  `EPS_files`; the plug-in identifies them by SHA-256 and interleaves them in
  memory without creating or modifying a ROM file.
- Existing combined 128 KiB `eps16plus-rom.bin` installations remain fully
  compatible and continue to take precedence when present.

## 1.0.5

- Fixed external-file discovery when the VST3 is installed in the user folder
  but existing ROM, KPC and OS files remain in the system-wide `EPS_files`
  folder, or vice versa. Both standard locations are now searched
  automatically; no file move or DAW database change is required.

## 1.0.4

- Added a Terminal installer that removes download metadata and prepares the
  plug-in before it enters the DAW's watched VST3 folder, preventing a first
  Gatekeeper rejection from being cached by the host.
- Installation now stages, verifies and locally signs the complete universal
  bundle before atomically placing it in the VST3 folder. No DAW database
  changes are part of installation.

## 1.0.3

- Added an expandable 61-key on-screen keyboard with click-height velocity,
  delivered through the original EPS keyboard-controller path.
- Added hardware-style Pitch and Mod wheels. Pitch returns to centre, Mod
  remains latched, and both use the original analog controller inputs.
- Added Intel x86_64 support targeting macOS 10.13 High Sierra. The universal
  VST3 contains both Intel and Apple Silicon code in one installation.

## 1.0.2 Beta

- Standard EPS SysEx messages now pass between the VST3 host and the emulated
  MIDI UART. The original OS and its `MIDI SYS-EX` setting remain in control.
- Fixed `EFFECT DOWNLOAD FAILED` for longer external Waveboy effects,
  including `RESON FILTER` and `FM+FX`, by preserving ES5510 host access while
  the original OS verifies the program and honoring its host-release command.

## 1.0.1 Beta bug-fix release

- Presets saved while a MIDI key was held no longer restore that key as an
  unreleaseable playing note.
- Existing affected presets remain compatible. Snapshot versions 1–4 are
  repaired automatically during restore by releasing the external keyboard
  through the original KPC/OS event path.
- Instruments, sample RAM, effects, display state and mounted disks remain
  part of the complete preset and DAW-project state.

## About the EPS-16 Plus

This project does not replace that workflow with a modern sample player. It
recreates the hardware around the original Ensoniq software: the Motorola
68000 program, keyboard/panel controller, ES5505 voice chip, ES5510 effects
processor, floppy controller, display and audio paths are presented to the
unaltered EPS operating system.

The original EPS OS remains in charge. A click in the GUI becomes the same
kind of hardware event as a physical button press; the emulator does not infer
menus from text or bypass the sampler's own logic.

## Download

### [Download Ensoniq EPS-16 Plus 1.1.1 — macOS Universal AU + VST3](https://github.com/mardlib/Ensoniq-EPS-16-Plus/releases/download/v1.1.1/Ensoniq-EPS-16-Plus-1.1.1-macOS-universal.zip)

### [Download Ensoniq EPS-16 Plus 1.1.1 — Windows x64 VST3](https://github.com/mardlib/Ensoniq-EPS-16-Plus/releases/download/v1.1.1/Ensoniq-EPS-16-Plus-1.1.1-Windows-x64.zip)

SHA-256 checksums are included with the [release assets](https://github.com/mardlib/Ensoniq-EPS-16-Plus/releases/tag/v1.1.1).

The macOS plug-ins support Intel Macs with macOS 10.13 High Sierra or newer
and Apple Silicon Macs with macOS 11 or newer. The Windows VST3 supports
64-bit Windows 10 and Windows 11 hosts.

> **Original Ensoniq files are required.** ROM, KPC firmware and operating
> system disk images are copyrighted and are not included in this repository
> or download.

## What is working?

- The original EPS-16 Plus ROM, operating system and KPC panel firmware paths.
- Authentic 22-cell Futaba-style VFD, indicators, decimal points and
  OS-controlled cursor segments.
- Original-OS Sampling Level Detect meter and independent Trigger Sensitivity
  marker, rendered from Ensoniq display traffic rather than host audio levels.
- ES5505 sample voices with hardware interpolation, looping, envelopes,
  panning, four-pole filtering and per-voice behavior.
- ES5510 effects and routing, including repeated switching between ROM effects
  10, 11, 12 and 13 and Waveboy external-input programs.
- LINE sampling and the modeled MIC preamp/input filter, with recording and
  audible playback controlled by the original OS.
- Eight instruments/tracks, layers, wavesamples, stacking and the original
  front-panel editing workflow.
- MIDI notes, velocity, pitch bend, controllers, program changes, polyphonic
  pressure and channel pressure delivered through the original MIDI input;
  the EPS OS remains in charge of Base Channel, MULTI and MONO routing.
- Standard EPS SysEx input and output through the emulated MIDI UART, governed
  by the original OS and its `MIDI SYS-EX` setting.
- Original EPS sequencer controls. Ableton tempo, Start, Continue and Stop can
  drive the EPS through MIDI Clock when `CLOCK SOURCE=MIDI` is selected.
- Independent plug-in instances and complete DAW project/preset restore,
  including sample RAM, instruments, effects, display/parser state and mounted
  disk.
- EPS media: insert IMG or HFE disks, import an individual EFE instrument,
  swap media, create a blank disk and save as IMG or hardware-compatible HFE.
- Resizable, hardware-inspired panel with mouse-operated Data Entry, volume,
  arrow keys and original button layout.

![EPS VFD, disk controls and media name](docs/images/eps16-plus-vst3-display.png)

## Installation

1. Quit the DAW and unpack the ZIP.
2. Open Terminal, type `/bin/bash ` (including the trailing space), drag
   `Install EPS-16 Plus.command` from the unpacked folder into Terminal and
   press Return. The installer removes download metadata, verifies the bundle
   and prepares its local signature before atomically placing it in the DAW's
   watched VST3 folder.
3. Add your own legally obtained files to the installed `EPS_files` folder:

   ```text
   ~/Library/Audio/Plug-Ins/VST3/EPS_files/
   ```

   ```text
   eps16plus-rom.bin   combined 128 KiB U28/U27 main ROM
   eps16plus-kpc.bin   32 KiB KPC 2.33 EPROM
   EPS130OS.img        819,200-byte EPS-16 Plus OS disk
   ```

   Alternatively, the two unchanged EPS-16 Plus 1.00F ROM dumps may be placed
   in the same folder. The plug-in identifies them by checksum and interleaves
   them in memory; their filenames do not matter:

   ```text
   eps16plus-100f-upper.u28   64 KiB U28 high-byte ROM
   eps16plus-100f-lower.u27   64 KiB U27 low-byte ROM
   ```

   `EPS130OS.hfe` is also accepted. The original filename
   `Ensoniq EPS KPC2 v2.33 27c256.BIN` is recognized without renaming.

4. Start the DAW, rescan VST3 plug-ins and insert the emulator as an
   instrument. A successful boot normally reaches `NO INSTRUMENTS`.

The resulting layout should be:

```text
~/Library/Audio/Plug-Ins/VST3/
  Ensoniq EPS-16 Plus.vst3
  EPS_files/
    eps16plus-rom.bin
    eps16plus-kpc.bin
    EPS130OS.img
```

The original EPS-16 Plus manual remains the reference for sampling,
instruments, layers, wavesamples, loops and synthesis.

## Standalone application

This fork adds a standalone desktop application alongside the AU and VST3
plug-ins, so the EPS-16 Plus can be played without a DAW. It is the same
emulator and panel, wrapped in JUCE's standalone host.

**Getting it.** Open the repository's **Actions** tab, choose the
**Standalone app** workflow, open the latest successful run and download the
artifact for your system (macOS universal, Windows x64 or Linux x64). Pushing
a `v*` tag also attaches the ZIPs to that GitHub release.

**Installing.**

- **macOS:** copy `Ensoniq EPS-16 Plus.app` and the `EPS_files` folder
  together into `/Applications`. The app is ad-hoc signed but not notarized,
  so right-click → **Open** the first time, or run
  `xattr -dr com.apple.quarantine "/Applications/Ensoniq EPS-16 Plus.app"`.
- **Windows:** unpack the folder anywhere and keep
  `Ensoniq EPS-16 Plus.exe` beside `EPS_files`. SmartScreen may warn because
  the program is unsigned (More info → Run anyway).

**ROM, KPC and OS files** are the same ones the plug-in uses. The app looks
in `EPS_files` beside itself, then in a per-user folder
(`~/Library/Application Support/Ensoniq EPS-16 Plus/EPS_files` on macOS,
`%APPDATA%\Ensoniq EPS-16 Plus\EPS_files` on Windows), then in the
existing AU/VST3 `EPS_files` locations, so an existing plug-in installation
is picked up without copying anything. Restart the app after adding files.

**Audio, MIDI and sampling.** Use **Options → Audio/MIDI Settings** to pick
the audio interface, sample rate, buffer size and MIDI keyboard. To sample,
enable the input channels there and untick **Mute audio input** (JUCE mutes
the input by default to prevent microphone feedback). Without a host there is
no DAW transport, so the sequencer runs from its internal clock or incoming
MIDI clock, and only the Main stereo output is used (OEX buses are a plug-in
feature).

**State.** The complete machine (instruments, sample RAM, mounted disk) is
saved when the app quits and restored at the next launch. **Options** also
offers *Save current state…*, *Load a saved state…* and *Reset to default
state* (a cold boot).

## Audio and MIDI

Load the plug-in on a MIDI instrument track. MIDI notes 36–96 play the
virtual 61-key EPS keyboard. Notes outside the physical keyboard range are
ignored.

The panel's expandable on-screen keyboard includes spring-centred Pitch and
latched Mod wheels. Both use the original global hardware-controller inputs;
the original EPS operating system remains responsible for their modulation.

Pitch Wheel and Mod Wheel feed the original global controller inputs. The EPS
is not an MPE instrument: member-channel MPE expression is deliberately not
translated into invented EPS functions. Standard Note On/Off remains on the
direct, stable keyboard path.

When the plug-in window has keyboard focus, the computer arrow keys operate
the four physical EPS arrow buttons. Use Left/Right to move between menu pages
or fields and Up/Down to change the value selected by the original OS. The
keys are not captured when another window has focus. **Experimental:**
Control+1 through Control+0 press CMD followed by the matching numbered EPS
page key. Option+1 through Option+0 press EDIT followed by the numbered key and
open that original-OS edit page.
Mouse and shortcut presses show a brief cyan acknowledgement glow without
changing or imitating the original EPS status LEDs.

The plug-in provides a stereo main output and an additional stereo
`Sampling Input`. In Ableton Live, route audio to that input with the
plug-in's input/sidechain chooser. MIC/LINE selection, threshold, input filter,
recording and sample assignment are still performed on the EPS panel through
the original OS.

## Sequencer sync

The GUI exposes the original `RECORD`, `STOP / CONT` and `PLAY` buttons.
Recording on the hardware requires holding RECORD while pressing PLAY; in the
plug-in use **Shift-click on PLAY** for the same overlapping button gesture.

Ableton tempo and transport are serialized as standard MIDI realtime bytes and
received by the emulated EPS MIDI hardware. Select `CLOCK SOURCE=MIDI` inside
the EPS to follow the DAW. With `INTERNAL`, the EPS continues to use its own
clock.

## Floppy controls

The four small disk buttons are emulator media controls. They do not replace
the large original EPS `LOAD` mode button.

| Button | Action |
| --- | --- |
| `OS` | Reinsert the configured EPS operating-system disk. |
| `NEW` | Insert a freshly formatted blank 800 KiB EPS disk. |
| `LOAD` | Import an EFE instrument or insert an IMG/HFE v1 floppy or ISO SCSI image. |
| `SAVE` | Export the mounted disk, including OS-written changes, as IMG or HFE. |

Use IMG for convenient backups and emulator interchange. Use HFE when the
disk is intended for a compatible Gotek/HxC setup or real EPS hardware.
Loading an EFE creates a temporary EPS disk in memory, writes the native file
into its directory/FAT, and presents that disk to the original operating
system; the EFE payload itself is not interpreted by the plug-in.
**Experimental:** Read-only SCSI ISO mounting is intended for loading
instruments from EPS CD-ROM libraries and their ISO backups through the
original EPS LOAD pages. Insert the ISO with the emulator's small `LOAD`
button.
Each plug-in instance owns an independent virtual drive. The mounted media
name is shown above the four disk icons.

## OEX-6 output routing and uninterrupted track selection

The plug-in exposes Main Output, OEX Bus 2, OEX Bus 3 and OEX Aux 1 as
stereo output pairs. Enable the additional outputs in the host and route
separate audio tracks from them. The EPS OS owns wavesample/track output
assignments; the plug-in does not add an independent routing matrix.

For externally sequenced MULTI setups, select `FX=BANK` or a global ROM effect
on the EFFECT SELECT/BYPASS page to keep one effect setup while selecting
instruments. In `FX=INST`, selecting an instrument can reload its stored effect
and briefly interrupt the complete Main output, including the dry signal. This
is documented original-EPS behavior, not a Track Select audio-cut fix.

## Presets, projects and multiple instances

Saving the DAW project captures the full running machine state: CPU and OS
state, instruments, sample RAM, effects, display, controller state and mounted
disk. Reopening the project can therefore continue from the same point.

This does not replace the disk `SAVE` command when a separate disk image is
needed outside the DAW project. ROM and OS files are never embedded in the
project state.

## Known limitations

- This is the **1.1.1** release for Intel macOS 10.13+ and Apple Silicon
  macOS 11+.
- The Audio Unit v2 and VST3 bundles both contain Intel and Apple Silicon code.
- SCSI ISO mounting and the Control/Option number-key shortcuts are
  experimental.
- The bundle is ad-hoc signed but not Apple-notarized. Use the included
  Terminal installer so it is prepared before the DAW scans it for the first
  time.
- The original EPS has no MPE voice-expression model.
- There is intentionally no modern host-side parameter editor or sample
  browser. The original OS, panel workflow and EPS manual remain authoritative.
- Copyrighted Ensoniq ROM, KPC and OS files must be supplied by the user.

## Validation

The 1.0.9 Audio Unit v2 and VST3 bundles contain checked x86_64 and arm64
slices with deployment targets macOS 10.13 and macOS 11 respectively. They are
ad-hoc signed, strictly code-sign verified and ZIP-tested. Automated and
original-OS regressions cover:

- LINE and MIC sampling, all seven hardware recording rates, their original-OS
  playback increments, threshold movement and audible playback;
- original-OS Level Detect bars and independent Trigger Sensitivity movement;
- VFD fields and cursor segment masks;
- ES5510 effects 10–13, external Waveboy effect downloads and audio-bus routing;
- bidirectional standard EPS SysEx transport through the emulated MIDI UART;
- Pitch Wheel, Mod Wheel, MIDI pressure transport and Note Off;
- sequencer RECORD/PLAY/STOP, repeated transport actions and DAW-clock serialization;
- IMG/HFE I/O, EFE import, experimental SCSI ISO loading, disk swapping and
  blank-disk creation;
- snapshot compatibility, VST state and three independent instances;
- absence of illegal 68000 instructions in the tested workflows.

## Project and technical documentation

This repository also contains the clean-room reverse-engineering and test
foundation used to build the plug-in:

- [VST3 architecture and build notes](docs/vst3-prototype.md)
- [Hardware and original-OS bring-up](docs/bringup.md)
- [Panel/KPC protocol](docs/panel-protocol.md)
- [Parameter and ownership mapping](docs/parameter-mapping.md)
- [KPC firmware reference](docs/kpc-reference.md)

The disk tools can decode HFE v1, validate MFM sectors and CRCs, import native
EFE exchange files into a temporary logical 800 KiB EPS image, inspect the
Ensoniq filesystem and create hardware-compatible HFE output. Development builds use the external
[Musashi](https://github.com/kstenerud/Musashi) 68000 core and JUCE; no
copyrighted Ensoniq binaries are stored in the source tree.

The plug-in also accepts physical HxC/Gotek captures containing unused missing
or CRC-damaged sectors. Readable sectors are mounted unchanged; the emulated
WD1772 reports the recorded CRC or record-not-found condition only if the EPS
OS accesses a damaged sector. Strict command-line extraction remains available
for archival validation and continues to reject incomplete images.

## License

Copyright (C) 2026 Martin Sovinz and contributors.

Except for third-party material identified in source headers or
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), this project's original code
and documentation are licensed under the **GNU Affero General Public License,
version 3 only** (`AGPL-3.0-only`). See [LICENSE](LICENSE) for the full text.

You may use, modify and redistribute the emulator, including commercially,
subject to the license. When distributing the plug-in or modified versions,
provide the corresponding source code and retain the required notices.
Modified versions that users interact with remotely over a network must also
offer those users the corresponding source as required by section 13.

Using the emulator to make music does not, by itself, place your recordings,
compositions or independently supplied samples under the AGPL.

JUCE 8 is used under its AGPLv3 option. Third-party components retain their
respective licenses and notices. This license grants no rights to Ensoniq ROMs,
KPC firmware, operating-system images, trademarks or other separately supplied
third-party material.

## Credits and third-party work

- [Musashi](https://github.com/kstenerud/Musashi), by Karl Stenerud, executes
  the Motorola 68000 code. The VST3 build applies a small thread-local
  adaptation at build time so independent plug-in instances can run safely.
- [JUCE 8](https://github.com/juce-framework/JUCE), by Raw Material Software,
  provides the VST3 wrapper, DAW audio/MIDI integration, plug-in state,
  windowing and GUI framework.
- [MAME](https://github.com/mamedev/mame) is **not** embedded as the emulator
  framework. Its BSD-3-Clause Ensoniq device implementations were important
  hardware and behavioral references. In particular, the ES5505 voice-chip
  core is informed by the MAME ES5505/ES5506 work by Aaron Giles, and the
  standalone ES5510 execution core adapts pipeline and instruction semantics
  from the MAME ES5510 device by Christian Brunschen.
- The Ensoniq EPS-16 Plus service manual, legally supplied firmware/disk
  images, real hardware photographs and captured OS/KPC traffic were used to
  verify mappings and behavior. Those copyrighted Ensoniq files are never
  distributed by this project.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and
license details. The same notices are included in the downloadable package.

## Build

Place JUCE 8 at `work/deps/JUCE` and Musashi at `work/deps/Musashi`. Build the
two architecture slices and then combine them into the release package:

```sh
cmake -S . -B work/vst3-build \
  -DEPS16_BUILD_VST3=ON \
  -DEPS16_JUCE_DIR="$PWD/work/deps/JUCE" \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64

cmake --build work/vst3-build --target Eps16Plus_VST3 -j 8

cmake -S . -B work/vst3-build-high-sierra \
  -DEPS16_BUILD_VST3=ON \
  -DEPS16_JUCE_DIR="$PWD/work/deps/JUCE" \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=x86_64 \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=10.13

cmake --build work/vst3-build-high-sierra --target Eps16Plus_VST3 Eps16Plus_AU -j 8

cmake -S . -B work/vst3-build \
  -DEPS16_X86_64_VST3_BUNDLE="$PWD/work/vst3-build-high-sierra/vst3/Eps16Plus_artefacts/Release/VST3/Ensoniq EPS-16 Plus.vst3" \
  -DEPS16_X86_64_AU_BUNDLE="$PWD/work/vst3-build-high-sierra/vst3/Eps16Plus_artefacts/Release/AU/Ensoniq EPS-16 Plus.component"

cmake --build work/vst3-build --target eps16_universal_plugin_package -j 8
ctest --test-dir work/vst3-build --output-on-failure
ctest --test-dir work/vst3-build-high-sierra --output-on-failure
```

The universal package target verifies both architectures and their deployment
targets, signs both bundles and creates one AU + VST3 archive.

### Standalone application

The plug-in target also builds a JUCE standalone application
(`EPS16_BUILD_STANDALONE`, on by default). On macOS a single universal build
is enough:

```sh
cmake -S . -B work/standalone-build -G Ninja \
  -DEPS16_BUILD_VST3=ON \
  -DEPS16_JUCE_DIR="$PWD/work/deps/JUCE" \
  -DCMAKE_BUILD_TYPE=Release \
  "-DCMAKE_OSX_ARCHITECTURES=arm64;x86_64" \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=10.13

cmake --build work/standalone-build --target eps16_standalone_package -j 8
```

The same command without the two `CMAKE_OSX_*` options builds the Windows or
Linux application (`-G "Visual Studio 17 2022" -A x64` on Windows). The
package target writes
`work/standalone-build/standalone-package/Ensoniq-EPS-16-Plus-<version>-Standalone-<platform>.zip`.
On Linux, where the AU/VST3 plug-ins are not supported, only the standalone
application is built. The `Standalone app` GitHub Actions workflow builds all
three platforms on every push.

### Windows VST3

No local Windows computer is required. The `Windows VST3` GitHub Actions
workflow builds a native 64-bit VST3 with Visual Studio 2022 and uploads a ZIP
artifact. Run it manually from the repository's Actions page, or create a
version tag such as `v1.0.10` to run it automatically.

The resulting archive contains the VST3 bundle, an adjacent `EPS_files`
resource folder, license notices and Windows installation instructions. Copy
the bundle and `EPS_files` to:

```text
C:\Program Files\Common Files\VST3\
```
