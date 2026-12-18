# Transfer Function

A spectrum tells you the level at one point. A transfer function compares two signals to show how a device or signal path changes amplitude and phase with frequency.

## Start with an amplifier

Imagine feeding an amplifier a steady 100 mV RMS at each test frequency. Measure the input as the **reference** and the output as the **response**.

![Reference and response paths around an amplifier](../assets/graphs/path.svg)

At 1 kHz the output is 1 V RMS. Divide 1 V by 0.1 V to get a voltage ratio of 10. The gain in decibels is **20 × log₁₀(10) = 20 dB**.

| Frequency | Reference | Response | Gain |
| --- | ---: | ---: | ---: |
| 20 Hz | 100 mV | 500 mV | 14 dB |
| 100 Hz | 100 mV | 1 V | 20 dB |
| 1 kHz | 100 mV | 1 V | 20 dB |
| 10 kHz | 100 mV | 1 V | 20 dB |
| 20 kHz | 100 mV | 707 mV | 17 dB |

![Illustrative amplifier gain versus frequency](../assets/graphs/transfer.svg)

At 20 kHz the gain is **3 dB below the midband gain**. If the input had also fallen to 70.7 mV, the same 707 mV output would mean a gain of 20 dB. That is why the reference matters.

## Choose the reference

For gain, Quant divides the response by the reference at each frequency. **Where you take the reference determines what you measure.** A change present in both signals cancels in the ratio. A change present only in the response remains.

In the graph settings, the gain reference applies to all traces in the graph. A saved graph showing **Mixed (legacy)** keeps its earlier choices until you select a common reference.

### Right Chan

**Use this to isolate a device’s response.** Feed the same analog generator output to the device input and the analyzer’s right input. Connect the device output to the left input. Quant divides the left signal by the right signal, recorded during the same acquisition.

| Signal | Path |
| --- | --- |
| Right · reference | DAC → right ADC |
| Left · response | Same DAC → device under test → left ADC |

The DAC’s reconstruction filter shapes both signals before they split. The two ADC channels also have closely matched input filters. Dividing left by right removes the common DAC response and largely cancels the ADC filter response, including the phase shift they have in common.

Suppose the converter filters cause a 0.5 dB drop at 20 kHz and the device adds another 1 dB of loss. The right channel falls by 0.5 dB and the left by 1.5 dB. The ratio shows **1 dB of loss** from the device.

The ADC channels are separate. Differences between them, unequal cables or extra circuitry in one branch remain in the result. To check the residual error, feed the same signal directly to both inputs and look for a flat 0 dB ratio. Keep both inputs below clipping and use a signal with energy across the band you want to measure.

### Output Trace

A digital output trace represents the samples sent to the DAC. It cannot tell you what voltage actually reached the device input. The reference bypasses both the DAC and the ADC, so their filter responses remain in a comparison against the measured input. In the example above, that comparison would show **1.5 dB of loss** at 20 kHz.

This comparison is useful when you want to include the converters in an end-to-end measurement. For device gain alone, use **Right Chan**.

!!! note "Current behavior of Output Trace and Saved Ref"
    Both names appear in the reference list. In the current build, both use the selected source’s recorded right channel. Selecting **Output Trace** does not automatically load the digital output samples. Selecting **Saved Ref** does not load a separate baseline. Both require a usable right channel.

### Saved Ref

A saved reference lets you ask what changed between two measurements. For example, first measure a cable loopback, then insert a filter. Comparing the new response with the loopback would remove the repeatable response of the measurement path. Keep the sample rate, signal level, input ranges and cabling the same so that the filter is the only change.

For a visual comparison in this build, [take a snapshot](graphs.md#compare) of the loopback before inserting the filter. The two curves show the before and after levels. A snapshot does not divide one curve by the other.

### Generated Chirp

**Use this when you know the sweep but have no recorded reference channel.** For example, a single microphone can record a loudspeaker playing a chirp. Quant can reconstruct the excitation without a second microphone or a cable back to the analyzer’s right input.

1. **Record the sweep.** For a direct chirp capture, Quant saves the start and stop frequencies, amplitude, sample rate, burst length, sweep portion, initial silence and fade time with the samples.
2. **Rebuild the reference.** Quant uses those saved parameters to recreate the digital sweep. Changing the generator settings later leaves the reference for that capture unchanged.
3. **Recover the response.** Quant compares the recorded left channel with the reconstructed sweep by deconvolution. This separates the system’s response from the sweep itself. The impulse response shows the direct arrival and later reflections. The frequency response shows how the level varies across the sweep.

The reconstructed sweep has never passed through the physical playback or recording chain. A loudspeaker measurement therefore includes the playback electronics, loudspeaker, room, microphone and recording electronics. For an electrical loopback, the DAC and ADC filters remain visible. Choose **Right Chan** when you want their common contribution to cancel.

Use a complete, compatible chirp capture. Quant needs the retained sweep information and matching sample rate and burst length. Selecting **Generated Chirp** after recording a sine wave cannot supply the missing sweep. If Quant reports missing chirp parameters, acquire a new chirp or use a recorded right channel.

### Absolute level versus gain

**Absolute** is a display choice, separate from the four references. Gain answers “How much did the signal change?” Absolute level answers “What voltage did I measure?” For the amplifier above, 1 V RMS is **0 dBV**, while the gain relative to 100 mV is **20 dB**. Changing the display preserves the reference used for the analysis.

## Phase Timing

Open the gear on a **Transfer Function** graph. On the **Graph** tab, scroll below **Y Axis** to **Phase Timing**. Choose **Delay Compensation**, check **Applied Delay**, then select **Apply**. The setting affects the phase of all traces in this graph. Magnitude, impulse response and recorded samples stay unchanged.

![Phase Timing with None selected. Quant detects 20.833 µs of delay and leaves the phase unchanged.](../assets/graphs/phase-timing.png)

### Choose a compensation mode

| Delay Compensation | What Quant does | When to use it |
| --- | --- | --- |
| **None (Preserve Delay)** | Applies zero correction. You see the measured phase relative to the selected reference. | Start here for analog filters, amplifier phase or comparisons where relative arrival time matters. |
| **Automatic** | Corrects each trace’s phase using its detected delay. | Use it to examine a loudspeaker or DSP response when travel time or processing latency dominates the phase plot. Check that the detected delay makes sense for your setup. |
| **Manual** | Applies exactly the signed value in **Manual Delay**. This replaces the automatic estimate. | Remove a known processing delay or apply the same correction to several measurements to preserve their relative timing. |

**Only the plotted phase changes.** Quant adjusts the phase angle at each frequency before unwrapping. It never shifts the recorded waveform, inserts zeros or discards samples.

**What does “samples” mean here?** It measures time. At 48 kHz, one sample period is 20.833 µs. Entering **1** with **samples** selected gives the same phase correction as entering **20.833 µs** to the precision shown. Use **µs** or **ms** to keep the same time correction when the sample rate changes.

**What values can I enter?** Manual Delay accepts positive, negative and fractional values in all three units. Quant sets no fixed time limit based on the capture length. The table shows how the same setting changes phase by different amounts at two frequencies.

| Manual Delay | Phase change at 100 Hz | Phase change at 250 Hz |
| --- | ---: | ---: |
| −1 ms | −36° | −90° |
| 0 ms | 0° | 0° |
| +1 ms | +36° | +90° |

For example, if the measured phase at 100 Hz is −50°, entering **+1 ms** advances the plotted phase to **−14°**. Entering **−1 ms** instead moves it to **−86°**.

### Read the timing values

- **Detected Delay** shows the time shift Quant found when aligning the response with the reference. It can include the effect of the device itself. In the screenshot, Quant detected 20.833 µs of delay.
- **Applied Delay** previews the correction for the selected mode. Here **None** applies zero, even though the disabled Manual Delay field still shows 5 ms. Selecting **Automatic** would use 20.833 µs for the phase correction. Selecting **Manual** would use the displayed 5 ms.
- **No capture** means there is no timing result to preview. For recordings synchronized to a marker, **Sweep Alignment Offset** gives the shift relative to that synchronization point. Without a transmit timestamp, absolute travel time is unknown.

The **Chirp Timing** overlay reports the compensation mode and applied delay. To compare two modes, display the same phase trace in two graphs and set each graph independently.

**Phase Unwrap** changes how Quant draws phase after compensation. Enable it to follow a continuous curve across the ±180° boundary. It leaves the applied delay unchanged.

See [Phase and delay](../theory/phase-and-delay.md) for a measured example showing why a phase correction of one sample period can make an RC filter appear to lead at high frequencies.

<span id="read-the-results"></span>

## Result Options

Open the graph gear and choose **Transfer Function**. On **Graph**, select **Trace Result**. Under **TF Traces**, make sure the trace is enabled and its **Result** matches the graph. Select **Apply**. If you change the result and the plot is blank, check that match first.

| What do you want to find? | Start here |
| --- | --- |
| Gain, bandwidth or a resonance | [FR](#fr) |
| Lead, lag or the effect of latency | [Phase](#phase) |
| Polarity, ringing or a delayed copy | [IR](#ir) |
| Which arrivals fall inside a window | [IR + Window](#ir-window) |
| Weak reflections after the main arrival | [ETC](#etc) |
| How quickly sound dies away | [RT60](#rt60) and [RT60 + Estimates](#rt60-estimates) |

!!! note "When to use ETC and RT60"
    **ETC**, **RT60** and **RT60 + Estimates** are acoustic measurements. Use them with a loudspeaker and microphone to identify reflections and measure how sound decays in a room. Quant needs acoustic analysis data from a compatible capture.

    For a direct electrical measurement of an amplifier or filter, start with **FR**, **Phase** and **IR**. A useful exception is a [direct measurement of DSP reverb](../theory/direct-and-acoustic.md#dsp-reverb). In that case, ETC and RT60 describe the simulated room.

### FR { #fr }

Read frequency horizontally and magnitude vertically. Check the units first. **Gain (dB re Ref)** compares the response with the reference. A flat line at 0 dB means equal amplitudes. With an absolute dBV scale, 0 dBV means 1 V RMS.

To find a low-pass filter’s corner, place one cursor in the flat passband and a second where the response has fallen about 3 dB. For the amplifier above, look for **17 dB** because the passband gain is **20 dB**. Reduce smoothing if you suspect a narrow notch.

[Try the RC low-pass filter recipe →](../recipes/rc-low-pass.md)

### Phase { #phase }

Read the angle in degrees at the frequency of interest. A first-order low-pass filter has about 45° of lag at its corner. To check that prediction, use **None (Preserve Delay)**. A jump from −180° to +180° can be a display wrap. Enable **Phase Unwrap** to follow the curve through it. [Choose delay compensation](#choose-a-compensation-mode) separately.

### IR { #ir }

<div style="overflow:hidden;max-width:654px;aspect-ratio:654/448;position:relative">
<img src="../assets/graphs/quant-ir.png" alt="Left Channel Impulse Response centered at sample index zero, with Automatic compensation and a measured delay of 20.833 µs." width="674" height="472" style="position:absolute;display:block;max-width:none;width:103.05810398%;height:auto;left:-2.29357798%;top:-3.12500000%">
</div>

The horizontal axis spans ±20,000 samples. The peak sits at zero even though **Chirp Timing** reports a one-sample delay. The graph centers the peak for display. **Automatic** uses the measured delay to correct phase.

The impulse response shows signed amplitude over time. Quant places the largest absolute peak at **zero**. A negative peak can therefore be the center. Negative positions show samples before that peak. The center gives you a reference for measuring spacing between arrivals. Use the timing readout to investigate delay relative to the excitation.

Zoom in around zero. A cluster of alternating peaks that dies away may indicate ringing. A separate, smaller copy of the main pulse can indicate a reflection. If the horizontal axis reads **Sample Index**, divide the difference between cursor positions by the sample rate. At 48 kHz, a separation of 240 samples is **5 ms**. Check that the strongest peak really is the direct arrival before interpreting that interval.

### IR + Window { #ir-window }

<div style="overflow:hidden;max-width:654px;aspect-ratio:654/448;position:relative">
<img src="../assets/graphs/quant-ir-window.png" alt="IR with Window showing a red taper over the cyan impulse, centered at sample index zero." width="700" height="498" style="position:absolute;display:block;max-width:none;width:107.03363914%;height:auto;left:-4.58715596%;top:-6.69642857%">
</div>

Here the horizontal axis spans ±5,000 samples, a fourfold zoom. The red window reaches full weight at the cyan peak and tapers to zero near ±4,000 samples.

This view keeps the same IR and adds a second curve labeled **Window**. Quant scales the overlay to the largest absolute IR amplitude so it fits on the same axis. The top of the window represents full weight, the slopes represent partial weight and zero represents exclusion. Look at where the reflection falls relative to the slope.

**What does the Window selector change?** It depends on how Quant obtained the response.

- For a chirp with window coefficients supplied by the analysis, Quant displays those coefficients. The chirp analysis has already used its own window to calculate the spectrum.
- For a conventional right-channel transfer calculation, **TF Traces → Window** controls the overlay. **None** gives a flat line. **Short Gate** and **Long Gate** show centered windows of 50 ms and 250 ms respectively, limited by the available record. **Global Default** and **Rect + Gauss** span the record with tapered edges.
- For a response with a captured decay and no supplied coefficients, the overlay begins 5 ms before the peak. The short and long gates extend up to 50 ms and 250 ms after it, limited by the available tail.

Changing the overlay leaves the existing FR calculation intact. To see what happens when you actually multiply an IR by a window and recalculate its spectrum, follow the [three-plot windowing example](../theory/impulse-response.md).

### ETC { #etc }

The energy time curve makes weak acoustic reflections easier to see after the direct sound arrives. Quant displays the magnitude of the impulse response in dB relative to its strongest value in the analysis interval. Both polarities appear as peaks. An arrival with half the peak amplitude appears about **6 dB down**.

Use the **First reflection** readout as a starting point. Check the corresponding pulse in **IR** to see its shape and polarity. A second peak alone cannot tell you which surface caused it.

### RT60 { #rt60 }

Use RT60 to estimate a room’s reverberation time. The vertical axis shows **remaining energy in dB**. At each instant Quant sums the squared impulse response from that point to the end of the analysis interval. The curve starts at 0 dB and falls as less energy remains. A steep slope means a faster decay.

RT60 is the estimated time for a 60 dB decay. For example, a steady 20 dB drop in 0.2 s implies an RT60 of 0.6 s. Look for a reasonably straight section before the tail flattens into noise. This graph shows decay over time for the selected response.

### RT60 + Estimates { #rt60-estimates }

Both RT60 views use the same energy decay curve. With the acoustic summary visible, compare the estimates in seconds. Each extrapolates a fitted slope to a full 60 dB decay.

| Readout | How to interpret it |
| --- | --- |
| **T20** | Fits the portion from −5 to −25 dB. Useful when the later decay is noisy. |
| **T30** | Fits −5 to −35 dB. Requires a longer clean decay. |
| **C50** | Ratio of energy in the first 50 ms to later energy, in dB. Positive values indicate more early energy. |
| **D50** | Percentage of total energy arriving in the first 50 ms. Equal early and late energy gives 50% and a C50 of 0 dB. |

If T20 and T30 disagree, inspect the curve for a change in slope or a noisy tail. **Not resolved** means Quant could not obtain a usable value. Check the recording level and allow enough time after the sweep to capture the decay.

[← Choose another graph](graphs.md#pick-a-view)
