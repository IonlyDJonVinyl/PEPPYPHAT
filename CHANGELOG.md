# Changelog

## 1.4.4 — Windows x64 and macOS Universal

DSP audit update. Measured against the original CamelPhat 3 (v3.50.1.629).

### Fixed
- LFO: the first control tick is no longer modulated and the old phase lead is removed; ramp and square edges keep a 1.25 ms anticipation. 221 deterministic LFO presets on 48 kHz / 256 improved from −24.95 to −38.97 dB median residual.
- Flanger: interpolated 200-step sine table, single-precision phase accumulation and correct timing. Broadband tests improved from −37…−44 dB to −113…−118 dB residual.
- Comb+ and Comb−: envelope decay now runs before the peak detector, and when a crossfade ends the next blend reads the latest cutoff value. Strong envelope tests improved from −20/−29 dB to −58/−72 dB residual.
- Long preset names in the bitmap font are scaled horizontally to fit; unsupported characters still fall back to the readable JUCE font. The pixel hitmap and button gestures are unchanged.

### Measured (404 unique presets)
| Rate / block | Median residual 1.4.2 | Median residual 1.4.4 | ≤ −40 dB (was → now) | > −10 dB |
|---|---:|---:|---:|---:|
| 44.1 kHz / 512 | −29.3 dB | −41.8 dB | 140 → 209 | 45 |
| 48 kHz / 256 | −28.0 dB | −42.0 dB | 144 → 212 | 45 |
| 96 kHz / 1024 | −28.0 dB | −48.9 dB | 150 → 246 | 36 |

151 extended module tests over all 34 MM filter modes, colour, dynamics, level and envelope stress improved from −67.3 to −68.9 dB median; none regressed by more than 1 dB. The packaged VST3 in an independent VST3 host matched the internal renderer bit for bit in all 18 tests, with 0 state roundtrip mismatches. 74 of the 404 presets use a random LFO, so individual runs vary slightly.

### Still different from CamelPhat 3.50.1.629
See `docs/known-limitations.md`. Remaining gaps: HQ/K20 high-resonance extremes, strong envelope on RingMod and 96 kHz comb (about −18 to −28 dB), random-LFO distribution, and switch/automation text edge cases.

## 1.4.3 — Windows x64 and macOS Universal

- Automatic update check when the editor opens, with an in-plugin **Install update** flow on Windows: the bundled `PeppyUpdate.exe` downloads and verifies the release, waits for the DAW to release the plugin, replaces only this plugin bundle and rolls back on failure.
- Command-click support on macOS.
- First release with a macOS Universal build since v1.4.0.

## 1.4.2 — Windows x64

- Updated RingMod with a shared twice-sampled carrier, eight-sample cutoff steps and measured startup; adjusted envelope timing and flanger delay compensation.
- Preserve temporary edits while browsing presets and notify hosts of automation gestures.
- Improved selector edge routing, display contrast, fitting of long or unsupported names, and switch labels to reflect host state.

Sound and interface differences remain; see the known limitations. The macOS download remains v1.4.0.

## 1.4.1 — 2026-12-20

Windows x64 build. (The macOS Universal build is still the v1.4.0 binary until it is rebuilt on macOS.)

### Fixed
- Random LFO shapes were deterministic because the oscillators were seeded with fixed constants; they now use a fresh seed per engine reset like the original.
- RingMod (filter types 9/11) carrier startup: it now starts with the measured carrier phase lead for the cutoff (module residual at cutoff 0.5: +5.7 dB → −27.6 dB). Fixed presets include Neural Meltdown (+5.5 → −11.6 dB), Bass Ringer Follower (−0.8 → −20.3 dB), Metallics (−2.5 → −23.4 dB) and Ring The Changes. (The CombP/CombM startup fade-in still differs; steady-state comb is unaffected.)
- Flanger delay was 0.125 samples short and its LFO started with a phase offset. Corrected: flanger-only residual is now about −40 dB (was −10 to −26 dB) for rates 0–1.
- Project state keeps the current preset name, custom `.fxp` preset names and banks loaded with Load Bank after reopening; the preset menu tick follows the loaded preset.
- MIDI Learn is applied on the audio thread instead of a 60 Hz message-thread timer.
- VST3 `getTailLengthSeconds()` reports 0.5 s instead of 0.
- Boolean displays for Link, LFO On/Sync and the Phat modes match the original (1 only at 100 %); other switches still switch at 50 %.
- `.fxb`/`.fxp` loading validates the `CcnK` + `FBCh`/`FPCh` header before parsing.
- The MM filter On button owns its bottom two pixel rows where it meets the filter-type selector hit area.
- The editor no longer performs an automatic GitHub request when it opens; Check for updates is manual only.
- `install.ps1` removes the old pre-release `PEPPY CamelPhat.vst3` duplicate from the VST3 folder.

### Build
- CMake no longer contains a hard-coded JUCE path; set `-DPEPPY_JUCE=<checkout>` or let CMake fetch JUCE 8.0.4.
- Added README, MIT license, .gitignore, known-limitations document and source in this repository.

### Still different from CamelPhat 3.50.1.629
See `docs/known-limitations.md`. In short: 330 deterministic presets improved from −24.5 to −32.1 dB median residual (35 above −10 dB, 11 above −3 dB remain); presets whose LFOs modulate RingMod/Comb filter parameters, envelope, attack or the bit crusher, K20/high-resonance extremes and 96 kHz still show audible or measurable deviations.

## 1.4.0 — 2026-12-19

First public release: Windows x64 and macOS Universal VST3 + standalone. Preset browser/menu, `.fxb`/`.fxp` loading and saving, MIDI learn, 53 parameters, 33 filter types, randomize, XY pad, two LFOs, manual update check.
