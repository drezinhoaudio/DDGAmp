# DDG Amp Offline Test Report

## Scope and method

Tests were run on the Windows x64 Release build using an offline JUCE host
harness that instantiates `SimpleGainAudioProcessor` and calls `processBlock`
directly. The harness is built as `DDGAmp_Validation`; its checks are registered
with CTest as `DDGAmp_OfflineValidation`. The executable was run directly for
this report.

The tests are useful repeatable DSP checks, not a substitute for testing the
VST3/AAX/AU wrappers in supported DAWs. No Plugindoctor or third-party DAW was
used. The figures come from direct offline-harness measurements; CPU timings
are machine-dependent and represent an individual timing pass.

## Frequency and phase response

The analyzer renders stepped sine tones at 44.1 kHz in mono, waits 300 ms at
each frequency, then estimates the output fundamental over a 200 ms
Hann-windowed interval. The figure plots output gain relative to the input
tone and absolute input-to-output phase, wrapped to ±180 degrees.

Settings: 4x12 Medium cabinet enabled; input and output gain at 0 dB; post-EQ
gains at 0 dB; switchable mid-band distortions off. The fixed LOW/HIGH
saturations, compressors, pre-EQ shelf, and cabinet response remain active, so
this is the complete plug-in response for those settings, not an isolated EQ
measurement.

![Measured frequency response and wrapped phase](Plugin-Response-Phase.svg)

With each EQ band set to +6 dB, the measured target-band change was +5.0 dB
(Sub at 40 Hz), +6.0 dB (Bass at 100 Hz), +6.0 dB (Mid at 300 Hz), +6.0 dB
(Treble at 2 kHz), and +5.9 dB (Presence at 10 kHz). Changes at the tested
off-band frequencies were between 0.0 and 1.1 dB. Target-frequency phase
changes were -22.4° for Sub, 0.0° for Bass and Mid, approximately 0.0° for
Treble, and +10.5° for Presence.

The response remained finite through 20 kHz at 44.1 kHz sample rate (Nyquist:
22.05 kHz). The measured high-frequency roll-off includes the selected cabinet
IR and is not evidence of a separate hard Nyquist cutoff. Other sample rates
and cabinet choices were not swept in this run.

## Harmonics and aliasing

A 10,026.4 Hz, 0.4-peak sine was rendered with the cabinet disabled and the
switchable mid-band distortion off. A 65,536-sample exact-bin DFT measured
harmonic bins after a one-second warm-up.

![Measured saturation harmonics and aliased components](Plugin-Harmonics.svg)

The third harmonic lies above Nyquist and appears folded back into the audible
band. This confirms measurable aliasing for this nonlinear test signal. The
plug-in has no internal oversampling; a DAW's external oversampling feature may
change this result, but that is host-specific and was not tested here.

## Dynamics and callback timing

For the compressor check, a 1 kHz sine stepped from 0.002 peak to 0.1 peak for
500 ms and back to 0.002 peak. The cabinet and switchable mid-band distortion
were disabled. The plot shows output/input RMS gain measured in successive
10 ms windows. The initial 200 ms and windows straddling either input step are
omitted to exclude startup settling and mixed-level measurements.

![Compressor attack and release envelope](Plugin-Dynamics.svg)

The quiet baseline was +6.9 dB; gain was +2.2 dB at 10 ms into attack and
-0.7 dB at the settled high level. At 10 ms into release it was +6.6 dB, and
the recovered low-level gain was +6.8 dB. Gain reduction increased during
attack and recovered during release. No expander is implemented, so expander
behavior is not applicable.

Callback timing was measured by calling `processBlock` directly for 500
measured stereo callbacks after 200 warm-up callbacks, with the cabinet enabled
at 44.1 kHz. The percentage is average callback time divided by the available
buffer-time budget; it is not DAW-reported CPU use.

![Average and P95 callback time by buffer size](Plugin-CPU-Timing.svg)

These are local single-run measurements, not a real-time guarantee or a
cross-machine benchmark. They exclude the DAW, plug-in wrapper, editor, and
other system load.

## Null, phase, and DC checks

With EQ flat, mid-band distortion off, cabinet disabled, and the fixed
processing left active, the output did not null against a dry 1 kHz tone: the
residual was +5.5 dB relative to the dry signal, with +59.4° measured phase.
This is expected because the nominally flat setting still includes fixed
compression/makeup, asymmetric saturation, a pre-EQ shelf, and band processing.

For a 0.1-peak 1 kHz sine, the mean output over the steady-state capture was
`1.9e-8`, consistent with the output DC blocker removing steady DC offset in
this test. After the 50 ms host-bypass crossfade settled, the maximum sample
difference between bypass output and dry input was `0.0`.

## Other automated checks

- Mono and stereo layouts are accepted; 5.1 is rejected.
- All six factory programs are exposed.
- The selected factory program and parameter values survive state save/restore.
- All EQ target-band checks and the response, harmonic, attack/release, DC, and
  settled-bypass assertions passed in the final run.

## Reproduce

From the project directory in PowerShell:

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release --target DDGAmp_Validation
.\build\Release\DDGAmp_Validation.exe
```

The CMake project also registers the executable as the
`DDGAmp_OfflineValidation` CTest test.
