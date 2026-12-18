# Measure a digital effects processor’s EQ

The processor’s **1.6 kHz** band has a gain setting labeled **12**. There’s no unit beside it. How much boost does that produce?

In this example the whole signal path peaks at about **+2.7 dB near 1.6 kHz**. The response well away from the peak is close to 0 dB. That suggests roughly 3 dB of boost. To isolate the effect of the control, measure the same frequency twice, first with the band flat and then at 12.

## 1. Connect the processor

This example uses a QA403 with an unbalanced line connection. The left channel measures the processor and the right channel provides a direct reference.

![QA403 left output through the DSP to the left input, right output directly to the right input, and shorting blocks on the two negative inputs.](assets/eq-wiring.svg)

1. Stop acquisition. Connect **L+ OUT** to the processor’s mono input. Return its mono output to **L+ IN**.
2. Connect **R+ OUT** directly to **R+ IN**. Fit shorting blocks to **L− IN** and **R− IN**. Leave the negative outputs open.
3. Enable the EQ and set its bands flat. Turn off other effects, including compression, reverb and delay. Keep the processor’s input and output levels fixed throughout both sweeps.

Leave the processor in the same signal path for both measurements. A hardware bypass can also bypass the converters or change the output level.

## 2. Choose Amp Chirp Mono

Open [Quick Setup](../guide/quick.md) with the lightning bolt, choose **Amp Chirp Mono** and apply the setup. Check these settings before running the sweep.

| Setting | Value |
| --- | --- |
| Acquisition | **Bursted**, **192 kHz**, **512K** buffer, averaging off |
| [I/O Control](../guide/io.md) | **Unbalanced** input and output for the wiring shown. The capture shows **Opt THD** with a **0 dBV** input range. |
| [Generator](../guide/generators.md) | **Chirp**, **−30 dBV** (31.6 mV RMS). Send the same sweep at the same level and polarity to both analyzer outputs. |
| Sweep range | For an audio-band check, start with **20 Hz to 20 kHz**. Extend the sweep if you also want to investigate the upper cutoff. |
| [Transfer Function](../guide/transfer.md#choose-the-reference) | Select **Right Chan** and display gain in **dB re Ref**. Start with **None (Preserve Delay)** for phase. |

## 3. Measure the change at 1.6 kHz

1. With the EQ flat, press <kbd>Ctrl</kbd> + <kbd>Space</kbd> for one sweep. Check that neither the processor nor the analyzer clips.
2. On **Left Channel Transfer Magnitude**, add an X cursor from the trace legend and place it at **1,600 Hz**. Record the gain. Keep this frequency fixed for both readings.
3. Change only the processor’s **1.6 kHz** gain control to **12**. Repeat the sweep and record the new gain at the cursor.
4. Subtract the flat reading from the reading at 12. Then move the cursor to the top of the peak to check how closely its frequency matches the dial.

For example, if the flat reading were −0.2 dB and the reading at 12 were +2.7 dB, the EQ boost would be **+2.9 dB**. The flat reading here is hypothetical. The captured plot below shows only the setting at 12.

## 4. Read the measurement

<div style="position:relative;overflow:hidden;aspect-ratio:1564/906;max-width:1564px">
<img src="assets/eq-12.png" alt="Amp Chirp Mono measurement with time waveform, impulse response, transfer magnitude and phase for EQ setting 12." style="position:absolute;max-width:none;width:104.60358056265984%;height:auto;left:-2.6854219948849103%;top:-5.960264900662252%">
</div>

[Open the original Quant capture at full resolution](assets/eq-12.png)

### Find the EQ peak

<div style="position:relative;overflow:hidden;aspect-ratio:777/448;max-width:777px">
<img src="assets/eq-12.png" alt="Transfer magnitude rises to approximately +2.7 dB near 1.6 kHz and rolls off sharply above 10 kHz." style="position:absolute;max-width:none;width:210.55341055341054%;height:auto;left:-5.405405405405405%;top:-114.28571428571429%">
</div>

The magnitude curve rises to about **+2.7 dB**, corresponding to an output voltage about **1.36 times** the reference voltage. A gain of +12 dB would give nearly four times the voltage. The graph gives us a reason to check the dial’s scale before treating its numbers as decibels.

The same boost is visible in **Time Domain** near 1.2 seconds. As the chirp crosses the boosted band, its envelope grows from about 44 mV peak to 60 mV peak. The **−31.30 dBV** RMS tile summarizes the time record. Use the magnitude cursor for gain at a particular frequency.

### Separate latency from EQ

The **Chirp Timing** panel shows **950 samples** of delay. At 192,000 samples per second that is **4.948 ms**. The impulse plot centers its largest peak at zero for display. The timing panel retains the measured offset.

To examine phase with that estimated delay removed, try [Automatic compensation](../guide/transfer.md#choose-a-compensation-mode) on the Phase graph. Check **Applied Delay** in that pane. The magnitude peak stays the same. Phase becomes unreliable where the output drops into the noise, as seen at the far right of the plot.

### Check the high-frequency cutoff

The response falls sharply near 20 kHz even though the analyzer is sampling at 192 kHz. The analyzer’s sample rate alone cannot establish the processor’s bandwidth or internal sample rate. Compare the flat and boosted sweeps near the cutoff. If both fall together, repeat with a cable in place of the processor to check the analyzer path.

[Back to Recipes](overview.md)
