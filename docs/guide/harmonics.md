# THD Bargraph

**Harmonic Levels** is the title of the [THD Bargraph visualizer](visualizers.md) on the home page.

<span class="q-zoom" aria-hidden="true" style="width:185px;aspect-ratio:325/339;background-size:590.7692307692307% auto;background-position:73.47962382445141% 20.3778677462888%"></span>

The horizontal axis gives the harmonic order. The graph uses **dBc**, so the fundamental is the 0 dB reference. Its actual voltage may be well below 0 dBV.

## Read the example

| Order | Frequency for a 1 kHz tone | Level |
| --- | --- | --- |
| 1H | 1 kHz | 0 dBc |
| 2H | 2 kHz | −114.1 dBc |
| 3H | 3 kHz | −113.8 dBc |
| 4H | 4 kHz | −115.0 dBc |
| 5H | 5 kHz | −117.4 dBc |
| 6H | 6 kHz | −114.9 dBc |

The third harmonic is 0.3 dB higher than the second. Among the displayed harmonics above the fundamental, it is the largest.

## Find other peaks

Use the [spectrum](spectrum.md) to investigate noise or tones between harmonics. A 1.5 kHz spur would have no bar in this example.

---

[← Back to Harmonic Levels on the home page](../index.md#harmonics)
