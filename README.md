# PEPPYPHAT

A multi-effect VST3 and standalone plug-in for Windows and macOS by PEPPY: an independent recreation of the discontinued CamelPhat 3, built from measurements. Part of the PEPPY plugin family.

![PEPPYPHAT](https://peppymakesmusic.com/projects/peppyphat.png)

## Download

Get the builds from the [Releases](https://github.com/IonlyDJonVinyl/PEPPYPHAT/releases) page.

- **v1.4.4** ships the updated **Windows x64** and **macOS Universal** builds (VST3 and standalone).

## Installation

**Windows**

1. Extract the Windows ZIP.
2. Copy the complete `PEPPYPHAT.vst3` folder to `C:\Program Files\Common Files\VST3\` (or your user VST3 folder) and rescan plugins in your DAW.
3. Or run `PEPPYPHAT.exe` to use it standalone.

If you use `vst\install.ps1` it also removes the old pre-release `PEPPY CamelPhat.vst3` duplicate.

**macOS** (Apple silicon and Intel)

1. Extract the macOS ZIP.
2. Copy `PEPPYPHAT.vst3` to `~/Library/Audio/Plug-Ins/VST3/` and rescan plugins in your DAW.
3. Or open `PEPPYPHAT.app` to use it standalone.

The macOS build is ad-hoc signed and not notarized. The first time, right-click the app and choose Open.

## Features

- Band filter with Low, High, resonance, link and band reject mix.
- Bit crusher, Mech, Tube and Xcita distortion.
- 33 filter types with envelope: low, band and high pass families, comb, ring modulator, formant and more.
- Flanger, Magic EQ, compressor and master section.
- Two LFOs with ten shapes and tempo sync, and an X/Y pad for any two controls.
- Randomize, MIDI learn, and linear or circular knobs.
- Loads and saves `.fxb` banks and `.fxp` presets in the CamelPhat format. When a CamelPhat 3 installation is present, its banks appear in the menu. No presets of the original are included.
- Click the display for banks, presets and **Check for updates**. The plugin also checks GitHub for a newer release when its editor opens. On Windows, **Install update** downloads and verifies the release and replaces only this plugin bundle after the DAW has released it.

## Compatibility and accuracy

- Windows x64 and macOS Universal, VST3 and standalone, 44.1 to 96 kHz. Comparison measurements are limited to the test host and conditions used.
- This is an independent, clean-room reimplementation. It is close to CamelPhat 3, but not mathematically identical: the preset sound and filter behaviour still show measurable differences, especially when LFOs modulate a RingMod/Comb filter and at 96 kHz. See [docs/known-limitations.md](docs/known-limitations.md) for the measured status.
- The plugin reads factory banks from an installed Camel Audio CamelPhat data folder on your own machine. Without that folder it starts with six simple built-in presets.
- PEPPYPHAT contains no code, graphics or presets of the original. Camel Audio, CamelPhat and Apple are trademarks of their owners; this project is not affiliated with or endorsed by them.

## Licence

Free to use, also in commercial productions. The source code is not public; see [LICENSE](LICENSE). Built with JUCE. Camel Audio/CamelPhat names, manuals and presets remain the property of their owners and are not included.
