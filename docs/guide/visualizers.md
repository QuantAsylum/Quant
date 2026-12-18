# Visualizers

Select the graph gear, choose **Visualizer** as the domain, then select a display. Start by checking the source in [Trace Pool](pool.md).

## Oscilloscope

![Left-channel waveform from the time-domain example](../assets/graphs/time.png)

The waveform above is the [Time Domain](time.md) example. The Oscilloscope visualizer also plots sample voltage against elapsed time. It calculates each sample’s time from its position in the buffer and the sample rate. Compare left and right channels to see differences in shape or timing.

## THD Bargraph

[![Harmonic Levels with six bars](../assets/graphs/harmonics.png)](harmonics.md)

Use a steady tone to compare individual harmonics. **1H** is the reference. Here **3H** at −113.8 dBc is just 0.3 dB above **2H**. The THD tile combines harmonics into one number. [Read the bars →](harmonics.md)

## Chirp Harmonics / THD

Use this view to ask where distortion rises across a sweep. It needs a compatible chirp measurement. Read the horizontal axis as the swept fundamental frequency. Follow a harmonic across frequency to see where its contribution grows.

For a single 1 kHz test tone, choose **THD Bargraph**. For a sweep that passes through 1 kHz, use **Chirp Harmonics / THD** to compare distortion there with neighboring frequencies.

[← Choose another graph](graphs.md#pick-a-view)
