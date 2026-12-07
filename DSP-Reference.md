# DDG Amp DSP formula reference

This note records the equations and fixed DSP settings implemented in
`Source/PluginProcessor.cpp`. The [signal path](./SignalPath.svg) shows their
order in the plugin. View the [DSP formula sheet image](./DSP-Formulas.svg)
for a visual summary. Frequencies are nominal filter settings, not
brick-wall boundaries.

## Conventions

- `x[n]` is the current input sample, `Fs` is the sample rate, and `dB` means
  decibels.
- Linear gain from decibels is `g = 10^(dB / 20)`.
- A one-pole smoother with time constant `tau` uses
  `a = exp(-1 / (Fs * tau))` and `s[n] = a*s[n-1] + (1-a)*v[n]`.
- Compressor envelopes use attack time while the measured level rises and
  release time while it falls.

## Input gain and compressor

Input gain is smoothed over 20 ms, then applied before the input compressor:

```text
g_in = 10^(inputGain_dB / 20)
u[n] = input[n] * g_in
e[n] = a * e[n-1] + (1-a) * abs(u[n])
L[n] = 20 * log10(max(e[n], 1e-6))
```

The compressor uses `T = -35 dB`, ratio `R = 4:1`, a `K = 6 dB` soft knee,
20 ms attack, and 10 ms release. Its gain reduction is:

```text
o = L - T
r = 1/R - 1

G_reduction(o) =
    0                              if o <= -K/2
    r * (o + K/2)^2 / (2*K)        if -K/2 < o < K/2
    r * o                          if o >= K/2
```

The result is in dB and is non-positive. After applying that gain, the signal
passes through the asymmetric tube curve below at drive `d = 1.15`. The fixed
makeup gain is 12.75 dB, calculated from the implementation as
`(-18 - T) * (1 - 1/R)`.

## Tube saturation and parallel bands

The shared tube shaper is:

```text
q = tanh(d * x)
Tube(x, d) = q + 0.1 * q^2
```

After the input compressor it uses `d = 1.15`. The low band uses `d = 8` and
an 85% wet mix; the high band uses `d = 12` and is fully wet:

```text
Low(x)  = 0.15*x + 0.85*Tube(x, 8)
High(x) = Tube(x, 12)
```

The input is split into parallel paths using second-order state-variable
filters with resonance `0.707`:

| Path | Filter sequence | Nominal cutoff |
|---|---|---:|
| Low | Low-pass | 80 Hz |
| Low-mid | High-pass, then low-pass | 80 Hz, 300 Hz |
| High-mid | High-pass | 300 Hz |
| High | High-pass | 12 kHz |

These are overlapping filter responses, not hard frequency gates. The low and
high paths each add one delayed repeat at half amplitude, with no feedback:

```text
y[n] = x[n] + 0.5*x[n-D]
D = round(Fs * delay_ms / 1000)
```

The low repeat is 2 ms and the high repeat is 5 ms. This direct-plus-repeat
combination has transfer magnitude `|1 + 0.5*exp(-j*2*pi*f*D/Fs)|`; it ripples
with frequency but does not have perfectly silent notches.

## Switchable mid-band distortion

Drive `d` is adjustable from 1x to 60x (24x default). The five selectable
waveshapers are:

```text
Soft Clip: tanh(2.5 * tanh(d*x))
Hard Clip: clamp(d*x, -1, 1)
Fuzz:      (tanh(2*d*x + b) - tanh(b)) / (1 - tanh(b)^2), b = 0.3
Foldback:  (2/pi) * asin(sin(d*x))
Extreme:   clamp(2 * tanh(2*d*x), -1, 1)
```

For each channel and mid band, smoothed input and distorted-output power
estimates are tracked with a 100 ms time constant:

```text
P_in[n]  = a*P_in[n-1]  + (1-a)*x[n]^2
P_out[n] = a*P_out[n-1] + (1-a)*distorted[n]^2
g_target = clamp(sqrt(P_in/P_out), 0.1, 1)
           if P_in > 1e-10 and P_out > P_in; otherwise 1
g_comp[n] = a_c*g_comp[n-1] + (1-a_c)*g_target   (50 ms time constant)
```

When enabled, the band output is
`distorted * g_comp * 10^(6/20)`. The +6 dB is fixed makeup; compensation
only attenuates when the measured distorted power exceeds the input power.
When disabled, that band passes through unchanged.

## Bus glue compressor

The summed bands feed a shared peak envelope detector using the maximum
absolute channel level. The same soft-knee equation is used with threshold
`-12 dB`, ratio `3:1`, knee `6 dB`, 20 ms attack, and 10 ms release. Its output
is multiplied by the compressor gain and then by fixed `10^(6/20)` (+6 dB)
makeup gain.

## EQ and cabinet convolution

The fixed pre-EQ is a +12 dB high shelf with a 2 kHz transition frequency.
The user post-EQ consists of:

| Filter | Frequency | Range | Default |
|---|---:|---:|---:|
| Low shelf | 60 Hz | -12 to +12 dB | 0 dB |
| Peaking | 100 Hz | -12 to +12 dB | 0 dB |
| Peaking | 300 Hz | -12 to +12 dB | 0 dB |
| Peaking | 2 kHz | -12 to +12 dB | 0 dB |
| High shelf (Presence) | 4 kHz | -12 to +12 dB | 0 dB |

Peaking filters use `Q = 0.707`; shelves use slope `S = 1`. Each is a
second-order biquad:

```text
H(z) = (b0 + b1*z^-1 + b2*z^-2) / (1 + a1*z^-1 + a2*z^-2)
A = 10^(gain_dB / 40)
w = 2*pi*frequency / Fs
```

The peak filter uses `alpha = sin(w)/(2*Q)` and `a0 = 1 + alpha/A`, then:

```text
b0 = (1 + alpha*A) / a0
b1 = -2*cos(w) / a0
b2 = (1 - alpha*A) / a0
a1 = -2*cos(w) / a0
a2 = (1 - alpha/A) / a0
```

For either shelf, `alpha = sin(w)/sqrt(2)` and `beta = 2*sqrt(A)*alpha`.
With `c = cos(w)`, the low-shelf coefficients are:

```text
a0 = (A+1) + (A-1)*c + beta
b0 = A * ((A+1) - (A-1)*c + beta) / a0
b1 = 2*A * ((A-1) - (A+1)*c) / a0
b2 = A * ((A+1) - (A-1)*c - beta) / a0
a1 = -2 * ((A-1) + (A+1)*c) / a0
a2 = ((A+1) + (A-1)*c - beta) / a0
```

The high-shelf coefficients are:

```text
a0 = (A+1) - (A-1)*c + beta
b0 = A * ((A+1) + (A-1)*c + beta) / a0
b1 = -2*A * ((A-1) + (A+1)*c) / a0
b2 = A * ((A+1) + (A-1)*c - beta) / a0
a1 = 2 * ((A-1) - (A+1)*c) / a0
a2 = ((A+1) - (A-1)*c - beta) / a0
```

The selected cabinet impulse response is applied by convolution:

```text
y[n] = sum_k h[k] * x[n-k]
```

JUCE trims and normalizes the selected IR. The six profiles therefore have
different frequency responses; the exact result depends on the selected WAV
profile. Disabling the cab blends to a smoothed, level-matched dry path.

## DC blocking and final output

The 10 Hz DC blocker is a first-order high-pass:

```text
y[n] = x[n] - x[n-1] + a*y[n-1]
a = exp(-2*pi*10/Fs)
```

Output volume is smoothed over 20 ms and applied after the cabinet and DC
blocker. The processed signal is limited to `[-1.5, 1.5]`, then host bypass
crossfades between that signal and the saved dry input over 50 ms.

## Frequency response and harmonics

There is no single fixed full-plugin frequency-response curve: compressor
gain and waveshaping depend on signal level, delays add frequency-dependent
ripple, the EQ is adjustable, and each cabinet IR has its own response.
The [frequency and harmonics diagram](./Frequency-and-Harmonics.svg) maps the
nominal crossover/EQ frequencies and explains the generated harmonic
families. It is an explanatory map, not a measured analyzer plot.
