# Generators

<span class="q-zoom" aria-hidden="true" style="width:205px;aspect-ratio:166/46;background-size:1156.6265060240964% auto;background-position:42.47434435575827% 0.19342359767891681%"></span>

Open **Generators** to select the signal and adjust it while watching the measurement. The toolbar summarizes the active source. Here it shows a **1 kHz sine at −30 dBV**, about 31.6 mV RMS.

![Generator flyout showing sine, amplitude, frequency and three adjustment sliders](../assets/flyouts/generators.png)

## Waveform and shortcuts

The four buttons change the source in [DAC Routing](settings.md#dac-routing). The highlighted button identifies the active waveform.

| Waveform | Amplitude controls | Frequency adjustments move |
| --- | --- | --- |
| **Sine** | Combined RMS level of enabled tones | Tone 1 only |
| **Multitone** | Total RMS level of the tone series | Start and stop frequencies |
| **Noise** | RMS noise level | No frequency adjustment |
| **Chirp** | RMS level of the sweep | Start and stop frequencies |

Select the **globe** to inspect output routing. The **gear** opens the [active waveform settings](settings.md#generator), where you can edit individual tones, multitone density, noise distribution or chirp timing.

## Enter an exact value

**Amplitude** sets the requested generator level. For a sine with multiple tones enabled, a level adjustment moves all enabled tones by the same number of dB within the available range. Use the gear to change one tone independently.

**Freq** edits Tone 1 for Sine. For a chirp or multitone, open the gear to specify the two endpoints separately.

Use the **calculator** beside a field for numeric entry. The **circular arrow** cycles amplitude display units while keeping the value unchanged. If the measured frequency differs slightly from your entry, check [Snap Frequencies To Bin Centers](settings.md#processing).

## Fine adjustments

Choose a step size above a slider. Drag from the center, scroll over the slider or focus it and press **Left** or **Right**. After a drag the slider returns to center and the new setting remains. The endpoint labels show how far one drag can move the value.

| Control | Step sizes | Example |
| --- | --- | --- |
| **Amplitude Adjustment Coarseness** | 0.01, 0.1, 1 or 10 dB | One 0.1 dB step up moves −30.0 to −29.9 dBV. |
| **Frequency Adjustment Coarseness Hz** | 0.01, 0.1, 1, 10, 100 Hz or 1 kHz | One 100 Hz step up moves 1 kHz to 1.1 kHz. |
| **Frequency Adjustment Coarseness Octaves** | 0.001, 0.01, 0.1 or 1 octave | One octave up doubles 1 kHz to 2 kHz. One octave down halves it to 500 Hz. |

For a band, use **Hz** to add a fixed amount to both endpoints. Use **Octaves** to scale both endpoints by the same ratio. For example, a 100 Hz–1 kHz band moves to 200 Hz–1.1 kHz with a 100 Hz increase, or 200 Hz–2 kHz with a one-octave increase, provided both endpoints are within range.

If the expected tone is missing, check [MUTE](mute.md), output routing and the source assigned to the [measurement tile](tiles.md).

---

[← Back to Generators on the home page](../index.md#generators)
