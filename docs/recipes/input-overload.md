# Find the input overload point

How hard can you drive an effects processor before it starts to clip? Sweep the input level at **1 kHz** and watch for the **knee** in total harmonic distortion (THD), where a small increase in input produces a sharp rise in distortion.

In this example the knee occurs near **−2.1 dBV**. That puts the approximate input limit at **−2 dBV**, or **0.79 V RMS**, for this processor and its current settings. Leave some headroom below the knee for clean operation.

## 1. Connect the processor

With acquisition stopped, connect **L+ OUT** on the QA403 to the processor’s line input. Return the processor’s line output to **L+ IN**. For this unbalanced connection, short **L− IN** with a BNC shorting block and leave **L− OUT** open. Select **Unbalanced** for input and output in [I/O Control](../guide/io.md).

Use a flat preset and disable intentional distortion, compression and limiting. Keep the input trim and output level fixed. Record those settings so you can repeat the measurement. Check that the processor can accept the proposed sweep range and that its output stays within the analyzer’s input range.

## 2. Set up the amplitude sweep

Select the running figure on the toolbar. Choose **Amp** and double-click [Gain and Distortion versus Amplitude](../automated-tests/amp/gain-distortion.md).

| Setting | Value |
| --- | --- |
| Test Frequency | 1,000 Hz |
| Start Level | −30 dBV (31.6 mV RMS) |
| Stop Level | +5 dBV (1.78 V RMS) |
| Increment | 2 dB for the initial sweep |
| Plot Gain, Plot THD and Plot THD+N | Enable all three |
| Target Graph | Graph 1 in this example |

The example shows a **64K** buffer and **18 dBV** full-scale input (FSI). FSI describes the analyzer’s input range. The horizontal axis shows the generator level driving the processor. If the level fields use volts, enter the RMS equivalents above.

Select **Apply** to run the sweep. Quant steps the generator level while holding frequency constant. Each point on the result graph represents a separate measurement.

## 3. Read the full sweep

[![Gain, THD and THD+N versus generator amplitude, alongside harmonic levels and the left-channel spectrum.](assets/overload-sweep.png)](assets/overload-sweep.png)

*Select the plot to open it at full resolution.*

Follow the blue **THD** trace in the upper-left graph from left to right. At low levels the red **THD+N** trace sits above it because noise contributes to the reading. The traces converge as the level rises, then turn sharply upward near −2 dBV. The green gain trace still looks nearly flat at that point. Distortion gives the clearer indication of overload here.

The harmonic bars and spectrum show strong multiples of 1 kHz at the end of the sweep. The **−23.44 dB** THD tile describes that high-level capture. To read distortion at the onset of clipping, use a cursor on the sweep instead.

## 4. Locate the knee { #knee }

1. Enlarge the result graph using its magnifying glass.
2. Right-click the blue **THD (dB) L** legend entry and select **Add X Cursor**.
3. Drag the cursor to the bend just before the steep rise. Read the generator level on **X** and the distortion on **Y**.

[![Cursor on the THD knee at approximately minus 2.1 dBV generator amplitude and minus 65.7 dB THD.](assets/overload-knee.png)](assets/overload-knee.png)

The cursor reads approximately **−2.1 dBV** on X and **−65.7 dB** on Y. The bend suggests the onset of clipping. With the generator connected directly to the processor, the generator level gives an estimate of its input level. Account for any external attenuation or gain between them.

## 5. Confirm the limit

Press <kbd>F3</kbd> to reopen the test. Sweep **−4 to 0 dBV** in **0.1 dB** increments. The cursor can sit between measured points on the coarse sweep, so the extra digits in its readout do not establish the threshold that precisely. Use the finer sweep to identify where the steep rise begins.

If the knee persists, reduce the processor’s output level while keeping its input trim unchanged and repeat. A knee that moves with output level points to a possible downstream limit. Check the analyzer for overload and inspect the waveform for flattened peaks. A single sweep shows where the complete signal path begins to distort. Isolating the clipping stage takes this additional check.

[Back to Recipes](overview.md) · [Convert dBV to volts](../measurements/dbv.md)
