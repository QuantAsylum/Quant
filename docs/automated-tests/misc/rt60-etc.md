# RT60 and ETC

Open **Automated Tests → Misc** and double-click **RT60 and ETC**. Use this test to measure how quickly a reverb pedal or DSP builds up and decays. Quant sends a noise burst through a [direct electrical connection](../../theory/direct-and-acoustic.md#dsp-reverb). For a microphone measurement of a physical room, use the [acoustic transfer function results](../../guide/transfer.md#etc).

## Arena reverb in stereo { #arena }

[![Arena preset in Stereo mode. Capture, impulse response and ETC above wet energy decay and octave RT60.](../assets/arena-stereo.png)](../assets/arena-stereo.png)

*Select the plot to open it at full resolution.*

**Which frequencies linger longest?** Start at the lower right. Both channels take roughly **5.2 seconds** to decay by 60 dB in the 500 Hz and 1 kHz bands, compared with about **2.7 seconds** at 8 kHz. The high frequencies fade sooner, so the tail becomes darker as it dies away. The blue and orange bars are nearly equal in each band. That tells you the two channels have similar decay times, even if their waveforms differ.

### Follow the burst through the five graphs

1. **Capture** (upper left) shows the recorded voltages. The loud burst ends near 500 ms in this example. The quieter signal that continues afterward is the reverb tail.
2. **Impulse response** (upper middle) shows the signed response recovered by deconvolution. A strong peak near zero dominates the vertical scale. Zoom in to see the weaker arrivals.
3. **ETC** (upper right) shows energy over time in dB relative to each channel’s peak. The logarithmic scale reveals the tail that looks almost flat in the impulse response. The summary’s **Buildup** measures the time from wet onset to peak wet energy.
4. **Wet energy decay** (lower left) shows how much energy remains. The legend says **Left after burst** and **Right after burst**. For both channels Quant used the recorded tail, so time zero here is the end of the burst. The T30 lines show the fitted portion used to estimate RT60. Read the slope, rather than the abrupt drop near the end of the record.
5. **Octave RT60** (lower right) compares left and right decay estimates in milliseconds from 125 Hz through 8 kHz. A taller bar means a longer decay. The bar height gives no indication of how loud that band was.

## Concert reverb in stereo { #concert }

[![Concert preset with left and right T20 fits and octave RT60 estimates peaking near 2,600 ms at 500 Hz.](../assets/concert-stereo.png)](../assets/concert-stereo.png)

*Select the plot to open it at full resolution.*

**Concert’s midrange decays in about half the time of [Arena’s](#arena).** The 500 Hz bars nearly fill both plots. Check the vertical scale on **Octave RT60** before comparing them. Concert tops out near 2,600 ms, while Arena extends above 5,000 ms.

In **Wet energy decay**, both Concert traces use **T20** fits on the recorded tail after the burst. Arena shows **T30** fits. Both estimate the time for a 60 dB decay using different portions of the slope. The Concert **ETC** flattens near −75 dB relative to peak. That flat region gives little information about further decay.

## Club reverb in stereo { #club }

[![Club preset with T20 fits on both channels and five pairs of octave RT60 bars from 250 Hz to 4 kHz.](../assets/club-stereo.png)](../assets/club-stereo.png)

*Select the plot to open it at full resolution.*

**Club decays more quickly than Concert and Arena.** At 1 kHz, both channels decay by an estimated 60 dB in just under a second. In the upper-right **ETC** plot, the traces level out near −74 dB roughly a second after the initial peak. The lower-left **Wet energy decay** plot shows T20 fits for both channels using the recorded tail after the burst.

The largest visible channel difference is at **250 Hz**, where the left channel reads about 1.01 s and the right about 1.14 s. At 125 Hz and 8 kHz, neither channel produced a qualifying decay estimate. A missing bar does not mean the decay time was zero.

## Studio reverb in stereo { #studio }

[![Studio stereo capture with T30 fits on both channels and octave decay times peaking near 700 ms at 500 Hz.](../assets/studio-stereo.png)](../assets/studio-stereo.png)

*Select the plot to open it at full resolution.*

**Studio has the shortest midrange decay of the four presets.** At 500 Hz, the bars nearly reach the top of the graph, but the scale ends at about 700 ms. At 8 kHz, both channels decay in about 480 ms.

The largest visible difference between channels occurs at 125 Hz. The left channel reads about 525 ms and the right about 600 ms. At 500 Hz the two estimates nearly coincide.

The **Wet energy decay** legend shows T30 fits for both channels using the recorded tail after the burst. Follow the initial steep slope. The later fluctuations near −60 dB make it difficult to judge decay by eye.

## Compare the four presets { #compare-presets }

The **Octave RT60** plots use different vertical scales. These approximate readings are in seconds. Ranges show the spread between channels where visible at the precision shown. A dash means no estimate qualified.

| Octave band | [Studio](#studio) | [Club](#club) | [Concert](#concert) | [Arena](#arena) |
| --- | ---: | ---: | ---: | ---: |
| 125 Hz | 0.53–0.60 | — | 2.0–2.2 | 3.9–4.0 |
| 250 Hz | 0.68–0.69 | 1.01–1.14 | 2.3–2.4 | 4.7 |
| 500 Hz | 0.70 | 0.99–1.01 | 2.6 | 5.2 |
| 1 kHz | 0.68–0.69 | 0.96–0.98 | 2.5–2.6 | 5.2 |
| 2 kHz | 0.64–0.65 | 0.92 | 2.3 | 4.6 |
| 4 kHz | 0.57–0.60 | 0.84–0.86 | 2.0 | 3.8 |
| 8 kHz | 0.48–0.49 | — | 1.4–1.5 | 2.7 |

At 500 Hz, Arena takes about 7.4 times as long as Studio to decay by 60 dB. All four presets decay faster at 4 kHz than at 500 Hz.

## Connect the processor

Use **Bursted** mode, enabled and unmuted analog outputs, and a manual [input range](../../guide/io.md) that accommodates both channels. Start at a low level, check for clipping and let any earlier reverb fade before the next run.

| Mode | Wiring and timing |
| --- | --- |
| **Mono** | [Route the left channel through the processor](path-delay.md#single-arrival-and-multiple-arrivals) and connect the right output directly to the right input. The recorded loopback provides the time reference. |
| **Stereo** | [Route both channels through the processor](path-delay.md#stereo-relative). The earliest detected arrival sets time zero. Both outputs play the same burst, so the test cannot isolate crossfeed. |

Match **Output Mix** to the processor. **Dry + Wet** needs a distinct dry peak followed by a quiet gap before the effect begins. Set **Max Processing Delay** to include that peak and end before the wet arrival. If they overlap, Quant may be unable to separate the pre-delay. **Fully Wet** measures the onset of the effect. In Mono this includes processing latency, so the onset alone cannot establish the preset’s pre-delay.

## Set up the analysis

Choose a [five-pane layout](../../guide/layout.md) and assign separate graph targets to reproduce the display above. Review the following settings before selecting **Apply**.

| Setting | What to check |
| --- | --- |
| **Buffer Size** | Allow the tail to decay into silence. At 48 kHz, 256K samples with a 20 ms burst and two 10 ms margins leave about 5.42 s. A longer burst leaves less time. This override applies only to the test capture. |
| **Max Processing Delay** | Default 10 ms, range 0.1–1,000 ms. Sets the search interval for the dry peak. |
| **Wet Onset Threshold** | Default −30 dB, range −80 to −3 dB relative to peak wet energy. Raise it if dry ringing triggers an early onset. |
| **ETC Smoothing** | Default 1 ms, range 0.1–50 ms. Longer averaging smooths the energy curve and can hide short gaps used to detect wet onset. |
| **RT60 Fit** | **Automatic** tries T30 first, then T20. T30 fits a 30 dB drop from −5 to −35 dB. T20 uses −5 to −25 dB. Both extrapolate to 60 dB. |
| **Frequency Analysis** | Choose **Octave bands** for the bar chart or **Broadband only** to skip band analysis. |

## Check whether the estimate is reliable

Quant normally integrates the wet impulse response backward to obtain remaining energy. If deconvolution is unclear, it can use a distinct recorded tail after the burst, as in the Arena example. This fallback supports late decay estimates but cannot supply impulse-based early decay time (EDT).

Check the summary for the decay source, fit quality (R²) and available level range. Aim for at least 10 dB of headroom below the fitted region. If Quant flags an unfinished tail, increase the buffer and repeat. A missing bar means the fit failed the quality checks. Modulated reverbs can vary between runs.

For a pedal with individually spaced repeats, use [Path Delay](path-delay.md) to measure the interval and feedback of each repeat train.
