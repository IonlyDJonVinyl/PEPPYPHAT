# Known limitations

## v1.4.4 (Windows x64 and macOS Universal)

Sound and interface differences remain. In the 48 kHz / 256-sample test host using the same stimulus and 404 unique parameter sets, median absolute level difference was 0.0022 dB and median residual was −42.0 dB; 45 residuals were above −10 dB and 212 at or below −40 dB (v1.4.2: −28.0 dB median, 77 above −10 dB, 144 at or below −40 dB). The 44.1 kHz / 512 and 96 kHz / 1024 runs measured median residual −41.8 and −48.9 dB, with 209 and 246 residuals at or below −40 dB. Median absolute level difference was 0.0018 and 0.0017 dB; the largest single-preset level error measured 5.13 dB at 44.1 kHz.

An extended module run (151 cases over all 34 MM filter modes plus colour, dynamics, level and envelope stress) improved from −67.3 to −68.9 dB median residual; five cases improved by more than 1 dB and none regressed by more than 1 dB. Flanger-only tests measured −113 to −118 dB residual, static LFO tests about −56 dB, static RingMod about −81 dB. The packaged VST3 loaded in an independent VST3 host (18 tests at 44.1/48/96 kHz) matched the internal renderer bit for bit and round-tripped all parameter states without mismatch.

Remaining limitations:
- **HQ/K20 high-resonance extremes**: HQ 28, 22 and 16 with strong envelope measure about −21, −26 and −27 dB residual; no validated correction was found for the feedback and state saturation there.
- **Strong envelope modulation on RingMod and Comb** and **comb at 96 kHz**: static cases are close, but stressed envelope cases measure −27.7 dB (RingMod) and −21 to −28 dB (comb rather than the static filter values).
- **Random-LFO distribution**: 74 of the 404 presets use a random LFO; their output is non-deterministic in both plugins and individual runs differ slightly. Remaining outliers include Randomizer, ModMuff, RezDancer, Toy NoiseBender and XPad Stepper.
- **Parameter text and automation**: filter types, LFO shapes and targets show human-readable labels here where the original VST2 host interface returns numeric indices; switches 6/32/37/38/43/46/47 read 1 only at exactly 1.0 in the raw original sweep and switch at 0.5 here; the BP High sweep is confounded by BP Low. Visible text is not pixel-identical because of the own skin.
- 74 of the 404 presets use a random LFO (see above); the preset figures are a snapshot from one test signal. Run your own material for a final judgement.

These measurements apply to the test host and stimuli, not all hosts or audio.

## Historical v1.4.2 (Windows)

In the 48 kHz / 256-sample test host, median absolute level difference was 0.013 dB and median residual was −28.0 dB; 77 residuals were above −10 dB and 144 at or below −40 dB. Isolated static RingMod measured approximately −81 dB residual; strong envelope modulation measured −27.7 dB. Modulated Flange Pitcher and VCS FX 1 diverged. Flanger improved at 44.1 kHz, with slight regression at 48 and 96 kHz. Modulated and high-resonance filter settings and stochastic LFO distributions remained limitations.

## Historical v1.4.1 measurements and limitations

PEPPYPHAT is an independent recreation of CamelPhat 3 (v3.50.1.629, x64 VST2), measured against the original plugin. It is not a bit-exact clone.

## Measured against the original (48 kHz, block 256, 404 unique preset parameter sets)

| Metric | v1.4.0 | v1.4.1 |
|---|---:|---:|
| \|level\| median / p90 | 0.020 / 0.30 dB | 0.016 / 0.34 dB |
| Residual median (whole file) | −21.1 dB | −27.8 dB |
| Residual > −10 dB | 86 / 404 | 77 / 404 |
| Residual > −3 dB | 36 / 404 | 33 / 404 |
| Residual ≤ −40 dB | 98 / 404 | 134 / 404 |
| Deterministic presets (330): residual median | −24.5 dB | −32.1 dB |
| Deterministic presets: residual > −10 dB / > −3 dB | 43 / 13 | 35 / 11 |

74 of the 404 presets use a random LFO; their output is non-deterministic in both the original and this plugin, so they can only be compared statistically. Their sample-by-sample residual is naturally large (median about −8 dB). The numbers above are a snapshot from one test signal; run your own material for a final judgement.

Parameter mapping, bypass, band filter, distortions, Magic EQ, compressor, master section, most 2/4-pole filter types and the flanger are very close to the original in isolation (typically −40 to −220 dB residual). The remaining differences are concentrated in:

- **LFO modulation of RingMod/Comb filter parameters**, of the filter envelope/attack, and of DistBitCrusher. Presets such as VCS FX 1, Flange Pitcher, ComputerizeME RingD and Keeper Seeker are still clearly different with their LFOs active, while the same presets with LFOs off are much closer (about −11 to −27 dB residual).
- **Random-LFO distribution**: random shapes now use a fresh seed per instance like the original, but the clone's values can push the K20 high-resonance filter further than the original (for example Toy NoiseBender averages about 1.8 dB louder with a larger spread across runs).
- **High-cutoff RingMod**: the carrier startup phase table is measured at 0.01 cutoff steps; above cutoff 0.7 it can be one sample off, which is audible as phase error.
- **K20/XP/MG filter families at extreme cutoff and resonance**: steady-state residuals around −18 to −23 dB at cutoff 0.985, resonance 0.9, and type 14 (BitRed) at cutoff 0.9 around −14 dB.
- **Comb startup fade-in**: the first ~10–20 ms after the first block or a type switch differ from the original; after that the steady comb is very accurate.
- **Sample rate**: at 96 kHz the preset residual is slightly worse than at 48 kHz (100 vs 86 presets above −10 dB in the v1.4.0 test) with a few outliers (Pipe Spring phase-inverted, ResSquare quieter, BPdaBASS near-silent in both). 44.1 and 48 kHz are the most accurate.
- **Host buffer sizes** that are not a multiple of 64 samples (for example 100, 441, 480) change both the original and this plugin; the clone deviates somewhat more there.
- **Flanger on sparse or silent input**: the original's wet path can mute for very sparse impulse trains after roughly half a second; this is not modelled. Continuous audio is unaffected.
- **macOS build**: ad-hoc signed and not notarized; the first launch needs right-click → Open.

## Behavioural differences that are intentional

- PEPPY branding (logo, version label), extra items in the preset menu (About, Read Manual, Check for updates...) and the optional resize handle.
- The plugin checks GitHub for the latest release when its editor opens and shows an update card when a newer version is published (plus the manual "Check for updates" item). On Windows the card offers **Install update**, which downloads the release ZIP, verifies its SHA-256, waits for the DAW to release the plugin and replaces only this plugin bundle, rolling back on failure. No other network requests are made.
- The plugin starts with six simple built-in presets when no CamelPhat data folder is present; no Camel Audio presets are shipped.
- MIDI Learn mappings are stored in the project state; there is no unlearn menu yet.

## Fixed in v1.4.1

- Random LFOs were deterministic (fixed seeds); they now vary per run.
- RingMod carrier startup phase was wrong for static cutoffs (about 111 samples off at cutoff 0.5); an empirical startup-phase table brings the module from +5.7 dB residual to about −28 dB at cutoff 0.5 and helps several presets (Neural Meltdown +5.5 → −11.6 dB, Bass Ringer Follower −0.8 → −20 dB, Metallics −2.5 → −23 dB).
- Flanger delay was 0.125 samples short and its LFO started with a phase offset; corrected (module residual −10…−26 dB → about −40 dB).
- State now keeps the active preset name, custom `.fxp` name and user-loaded `.fxb` banks after reopening a project; preset-menu ticks follow.
- MIDI Learn is applied on the audio thread instead of a 60 Hz UI timer.
- VST3 tail length reports 0.5 s instead of 0.
- Boolean parameter display for Link, LFO On/Sync and the Phat modes matches the original (1 only at 100 %).
- `.fxb`/`.fxp` loading validates the CamelPhat header.
- The MM filter On button owns the two bottom rows it shares with the filter-type selector.
- The automatic update request at editor open was removed; Check for updates is manual only. (v1.4.3 restored an automatic check on editor open with an optional in-plugin install.)

## Fixed in v1.4.4

- LFO: the first control tick is no longer modulated; the old phase lead was removed; ramp and square edges keep a 1.25 ms anticipation. 221 deterministic LFO presets improved from −24.95 to −38.97 dB median residual.
- Flanger: interpolated 200-step sine table, single-precision phase accumulation and correct timing (broadband residual −37…−44 dB → −113…−118 dB).
- Comb+ / Comb−: envelope decay before the peak detector, and the next blend reads the latest cutoff when a crossfade ends (strong envelope residual −20/−29 dB → −58/−72 dB).
- Long preset names in the bitmap font are scaled horizontally to fit; the JUCE font fallback stays for missing characters. Pixel hitmap, gesture parameter indices and the UI layout are unchanged.
- Added the bundled `PeppyUpdate.exe` and the automatic update check / Install update flow in v1.4.3; new macOS Universal build.
