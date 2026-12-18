# Spectrum

<span class="q-zoom" aria-hidden="true" style="width:164px;aspect-ratio:236/292;background-size:813.5593220338983% auto;background-position:64.4893111638955% 85.40609137055837%"></span>

Read frequency along the horizontal axis. The labels 100, 1k and 10k are equally spaced because each step multiplies the frequency by ten.

## Read the example

The tall cyan peak at **1 kHz** is the fundamental. Read its voltage against the left **dBV** axis. The right **dBr** axis shows a relative level. Check the [reference](../measurements/dbr.md) before comparing relative readings.

## Compare distortion with noise

The **THD** tile reads −104.15 dB. **THD+N** reads −86.12 dB, about 18 dB higher. The second measurement includes noise as well as distortion.

Use [Harmonic Levels](harmonics.md) to identify dominant harmonics. To compare noise floors across captures, keep the buffer size, window, sample rate and [averaging](average.md) consistent.

---

[← Back to Spectrum on the home page](../index.md#spectrum)
