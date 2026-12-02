# ToTape Studio

A native UI for **Airwindows ToTape7, ToTape8, and ToTape9**, following the cream, charcoal, and brass
style of [ButterComp Studio](https://github.com/johandoornenbal/codex-tryout).
Built with JUCE as a **VST3 for Apple Silicon Macs (M2 and newer)**. This is an independent adaptation, not an official
Airwindows release.

![Native plugin editor](docs/ui-preview.png)

Choose **Small (75%)**, **Medium (100%)**, or **Large (125%)** from the size menu
at the top right. The whole interface scales proportionally for all three tape
models. The size is saved per plugin instance with the session and retained when
reopening the editor. Older sessions open at Medium, the original size.

Choose **ToTape7**, **ToTape8**, or **ToTape9** from the selector at the top.
The controls update to the original parameters of that version. Each version has
its own automatable parameter bank, retained when switching and saved with the
selected version in the host session. Double-click a knob to reset it, type a
value below it, or use Reset to Default to reset only the selected version.
All original parameters default to 50%; head frequency is displayed as 68.8 Hz
(the underlying default is 68.75 Hz).

ToTape9 remains the default. Existing ToTape9 sessions and automation retain their
original parameter IDs/order; older session states without a version selector
load as ToTape9. The plugin identity is unchanged.

Version selection takes effect at the next audio block. The entering engine is
reset to its original initial state, with its retained parameter values applied.
No crossfade, smoothing, normalization, or extra effect is inserted into the DSP.
Switch at a quiet point or with playback stopped to avoid an audible discontinuity.

**ToTape8 and ToTape9 controls:**

| Control | Display | Meaning |
| --- | --- | --- |
| Input | 0–100% | Original squared input drive; 50% = unity |
| Tilt | 0–100% | Dubly encode/decode balance |
| Shape | 0–100% | Dubly encode/decode filter shape |
| Flutter | 0–100% | Flutter depth; 0% disables modulation |
| Flutter speed | 0–100% | Original flutter speed mapping |
| Bias | 0–100% | Under/overbias; 50% = neutral |
| Head bump | 0–100% | Low-frequency resonance amount |
| Head frequency | 25–200 Hz | Resonance frequency; default 68.75 Hz |
| Output | 0–100% | Original output gain before the clipping stage; 50% = unity |

**Link Input / Output (ToTape8 and ToTape9):** Enable the checkbox to have Input
knob edits move Output by the opposite gain change. The link preserves your
current gain balance: for example, Input from 50% to 100% adds about 12 dB and
moves Output from 50% to 12.5% to compensate. Output edits establish a new
reference. Each version remembers its own link setting; linking defaults to off.
Compensation clamps to Output's original range and recovers the reference when
Input returns within range. At zero Input no finite inverse exists; enabling the
link there establishes its reference on the first positive Input setting.

Linking applies to editor edits, including typed values and double-click reset.
Both parameter changes are reported to the host, so recording a linked movement
records Input and Output automation. Automation playback, generic host controls,
and state recall retain their independent parameter values and do not apply
compensation a second time. This is gain linking, not loudness matching: tape
saturation can still change perceived volume. The original DSP is unchanged.

**ToTape7 controls:** Encode amount, Encode frequency, Tape drive, Flutter,
Flutter speed, Bias, Head bump, Head frequency, Decode amount, and Decode
frequency. All except Head frequency use normalized 0–100% displays, preserving
the original mappings. Encode/decode frequency are normalized filter controls,
not Hz readouts. Tape drive at 50% is unity. ToTape7 has no separate Output knob.

![ToTape7 editor](docs/ui-preview-7.png)

[ToTape8 editor preview](docs/ui-preview-8.png)

Stereo input/output; 32- and 64-bit floating-point processing. The output meters
use illuminated analogue faces, red needles and a −60 to 0 dBFS scale, styled
after ButterComp Studio. They show smoothed stereo sample peaks after processing, with a −60 dBFS floor.
The displayed dB values and needles use a 120 ms attack and 450 ms release
time constant at 60 frames per second. Damping follows elapsed time, so timer
jitter does not change the response. Short peaks are deliberately averaged in
the display; audio processing is unaffected. They are not VU, loudness, or true-peak meters. Reel motion is decorative
and follows signal activity, not simulated physical tape speed. The original output stages are retained:
ClipOnly2 for ToTape7/8, ClipOnly3 for ToTape9. One sample of small-signal latency is reported
to the host; flutter additionally introduces its original variable delay.
Parameters are sampled once per audio block, as in the original plugin.

## Per-model LUFS level matching

Each model keeps its own learned gain, Match ON/OFF setting, and Original/Processed
A/B setting. Switching from ToTape8 to ToTape9 recalls ToTape9's settings. These
settings and all three learned adjustments are saved in the host session.

Play a representative section and click **Learn Match**. Learning collects
15 seconds of audible, input-gated windows (about 15.3 seconds of continuous
audio); silence pauses the clock. **Finish Learning** can finish early after at
least three seconds. The small **Match -3.0 dB** readout in the lower strip shows
the signed adjustment, with input and untrimmed tape LUFS beneath it.

The match is a fixed post-engine gain, not continuous automatic gain control.
The Airwindows DSP and its parameters are untouched. Matching measures the input
and the tape engine output before compensation, using stereo BS.1770 K-weighting,
400 ms windows with 100 ms hops, and absolute/relative loudness gates. The learned
gain ramps over 20 ms, stays fixed, and is capped at +/-24 dB. Positive gain may
require extra headroom; this feature is not a limiter. Relearn after changing the
source or tape settings, including Input/Output Link adjustments.

- **Match ON/OFF** enables the selected model's adjustment while retaining it.
- **Listen: Original / Listen: Processed** compares the dry input with the processed path,
  including matching when enabled. A 5 ms crossfade softens changes; Original
  has one sample of delay to align the plugin's fixed latency. The tape engine
  continues processing during Original A/B.
- **Reset Match** clears only the selected model's learned gain and cancels its
  measurement. Tape controls, linking, Match ON/OFF, A/B and other models' learned
  adjustments remain as set.

Changing model during learning cancels that measurement and preserves the last
successful result. Host bypass pauses measurement. Failed or silent measurements
keep the previous successful adjustment and report the reason. Older sessions
load with no learned gain, so their sound stays unchanged. The output meters show
the final audible output, after matching and A/B selection.

## Settings A/B and blind comparison

Set up a sound and learn its LUFS match if desired, then click **Save A**.
Repeat for **Save B**. Click **A** or **B** to switch between the snapshots.
Each snapshot includes the selected ToTape version, all version settings,
and each version's learned LUFS compensation and Match ON/OFF state.
Saving to an occupied slot replaces that snapshot.

With both slots saved, **Blind Compare** randomly assigns A and B to buttons
**1** and **2** with equal odds for either assignment, then starts playback of
slot **1**. The assignment stays fixed while you switch between the two
numbered buttons. Only **1**, **2**, and **Reveal** are visible. **Reveal**
restores the interface, highlights the active A/B slot, and keeps it playing.
Each new blind session draws a fresh assignment.

The DAW project saves both snapshots. Projects reopen in the normal view.

## Build, sign, and install on your Mac

Install Xcode Command Line Tools (`xcode-select --install`) and CMake 3.22+
(`brew install cmake`), close your DAW, then run from the repository:

```sh
bash scripts/build-sign-install-mac.sh
```

This one command builds and tests the Apple Silicon VST3, ad-hoc signs a staged
copy, verifies its signature, and installs it to:

`~/Library/Audio/Plug-Ins/VST3/ToTape Studio.vst3`

An existing installation is replaced only after the new copy passes signing and
verification. If replacement fails, the script attempts to restore the previous
installation. The source bundle is left unchanged. Restart or rescan plugins in
your VST3 DAW afterwards.

To sign and install an already downloaded/extracted bundle without compiling:

```sh
bash scripts/build-sign-install-mac.sh --install-only "/path/to/ToTape Studio.vst3"
```

The script targets arm64 (including M2 and later) and macOS 11+, uses no `sudo`,
and follows the workflow from [GuitarSim](https://github.com/johandoornenbal/guitarsim).
Run it in a native Apple Silicon terminal with Rosetta disabled. The bundle is
ad-hoc signed, not notarized. Logic Pro requires an Audio Unit and cannot load
this VST3 target.

Optional `TAPE_BUILD_DIR` and `TAPE_INSTALL_DIR` environment variables
override the build and installation folders. Extra CMake configure arguments are
passed through, for example:

```sh
bash scripts/build-sign-install-mac.sh -DJUCE_PATH=/absolute/path/to/JUCE
```

The first configure downloads pinned JUCE 8.0.12 unless an existing checkout is
provided. The default build output is:

`build-mac/ToTapeStudio_artefacts/Release/VST3/ToTape Studio.vst3`

For command-line options, run `bash scripts/build-sign-install-mac.sh --help`.
GitHub Actions also builds, tests, ad-hoc signs, and archives the arm64 VST3.
Actual macOS compilation, signing, and DAW playback require verification on a Mac;
Linux script checks do not establish that those steps work.

## Checks

```sh
# Engine checks without JUCE, GUI libraries, or an audio device:
cmake -S . -B build-dsp -DTAPE_DSP_ONLY=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-dsp --parallel 3
ctest --test-dir build-dsp --output-on-failure
```

The three DSP suites cover parameter extremes, rates from 44.1 to 192 kHz, variable
block lengths, deterministic reset, and impulse latency. The three reference
suites compile the untouched upstream processing source behind a small test-only
VST2 interface and compare float/double processing including silence and parameter
changes. Both implementations use the same deterministic dither seeds.
The JUCE wrapper check verifies all three banks and their selector/slider bindings,
independent reset, input/output gain linking and host gestures, state recall,
legacy state migration, float/double routing,
host latency, and rendering each native editor. It writes `ui-preview.png`,
`ui-preview-7.png`, and `ui-preview-8.png` in the build directory.

The managed Linux cloud instance remains available for development validation:
run `bash scripts/setup-cloud.sh`, then `source scripts/cloud-env.sh` in new
shells. It builds a Linux VST3 for checks; the release workflow produces the
macOS arm64 VST3. AU and standalone targets are not built.

## Licenses

Airwindows ToTape7/8/9 © Chris Johnson / Airwindows, MIT. Wrapper/UI: MIT.
JUCE is separately licensed under AGPLv3 or commercial terms; the wrapper's MIT
license does not relicense JUCE. See [THIRD_PARTY.md](THIRD_PARTY.md).

## Verified in this cloud instance

Linux VST3 compilation passed. All nine CTest suites passed: 63 DSP
scenarios, 144 upstream comparisons with maximum absolute error 0, and the JUCE
wrapper/editor checks for all three versions. Loudness analysis is checked
against independent libebur128 results at 44.1/48/96/192 kHz. Per-model wrapper
checks cover learned trim versus the original engine output, post-engine gain,
A/B alignment, model-specific enable and A/B recall, reset isolation, switch
cancellation, bypass pause and old-session defaults.
No physical audio device is available here; audio checks render test buffers.
The screenshot above comes from the actual editor. Native macOS compilation,
signing, and DAW playback have not been executed in this Linux instance.
