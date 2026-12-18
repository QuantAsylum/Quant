# Measure an RC low-pass filter

Build a one-pole filter, measure its corner frequency and check its phase with a QA403. You’ll use a chirp to measure the voltage on both sides of the resistor at the same time.

**What to expect** · With 3.3 kΩ and 33 nF, the output should fall about 3 dB below its low-frequency level near **1.46 kHz**. At that frequency it should lag the input by about **45°**.

## 1. Build the filter

You’ll need a 3.3 kΩ resistor, a 33 nF (0.033 µF) nonpolarized capacitor, a QA403, cables or test leads and two BNC shorting blocks. A BNC tee is optional.

![A 3.3 kilohm resistor connects the input to the output. A 33 nF capacitor connects the output to ground. The right channel measures the input and the left measures the output.](assets/rc-circuit.svg)

The schematic shows the shared reference connection using a tee. With separate outputs, the right channel gets its reference directly from R+ OUT.

Put the resistor in series with the signal. Connect the capacitor from the output end of the resistor to the common ground. Take the output across the capacitor. As frequency increases, the capacitor’s impedance falls and more of the input voltage drops across the resistor.

For an ideal source and an unloaded output, the time constant is **R × C = 108.9 µs**. The corner frequency is **1 / (2πRC) ≈ 1,461 Hz**. At the corner, the output amplitude is about 70.7% of its passband value. A decade above the corner, expect roughly 20 dB of attenuation.

## 2. Connect the QA403

Stop acquisition and choose one of the two wiring options. Both use **Right Chan** as the reference.

=== "Direct loopback (no tee)"

    ![QA403 with L+ OUT through the RC filter to L+ IN and a separate blue cable from R+ OUT to R+ IN.](assets/rc-direct.svg)

    1. Connect **L+ OUT → filter input** and **filter output → L+ IN**.
    2. Connect **R+ OUT directly to R+ IN** with a BNC cable.
    3. Route the same chirp to **both outputs** at the same level and polarity.

    Quant compares the filtered left signal with the right output. Any gain or phase mismatch between outputs contributes to the measurement.

=== "BNC tee"

    ![QA403 with a tee at L+ OUT feeding the filter and R+ IN. The filter output returns to L+ IN.](assets/rc-wiring.svg)

    1. Fit the tee to **L+ OUT**. Connect one branch to the filter input and the other to **R+ IN**.
    2. Connect the filter output to **L+ IN**. Leave **R+ OUT** open.
    3. Route the chirp to **L+ OUT**.

    The reference measures the voltage driving the filter. Both paths share the same output, so its response cancels in the ratio.

For either option, connect the cable shields to circuit ground. Fit shorting blocks to **L− IN** and **R− IN**. Leave both negative outputs open.

## 3. Configure Quant

Open the lightning bolt and select **Amp Chirp Mono** in [Quick Setup](../guide/quick.md). This preset also works for passive filters. Use the analyzer for playback and recording. After applying the setup, check these values before starting acquisition.

| Where | Setting |
| --- | --- |
| [I/O Control](../guide/io.md) | **Unbalanced** input and output. Select **Manual → 0 dBV** for the input range. |
| [Global Settings](../guide/settings.md) | **48 kHz**, **64K** buffer and **Bursted** acquisition. |
| [Generators](../guide/generators.md) | Select **Chirp** and route it to **both outputs** for direct loopback or **left only** for the tee. Set **−30 dBV** (31.6 mV RMS). |
| [Chirp settings](../guide/settings.md#chirp) | Sweep **20 Hz to 20 kHz**. Leave room for the pre-silence and the filter’s short decay. |
| [Transfer Function](../guide/transfer.md#result-options) | Display **FR** and **Phase** in separate panes. Use the analyzer input trace and **Right Chan** as the gain reference in both. |
| [Phase Timing](../guide/transfer.md#phase-timing) | In the Phase graph, select **None (Preserve Delay)** and choose **Apply**. |

Turn averaging off and check that the generator is unmuted. Press <kbd>Ctrl</kbd> + <kbd>Space</kbd> with acquisition stopped to capture one sweep. The time waveform should shrink as the sweep reaches higher frequencies.

## 4. Find the corner with two cursors

1. In the magnitude graph, right-click the trace in the legend and choose **Add X Cursor**. Place it near **100 Hz** in the flat part of the curve.
2. Add a second cursor and move it toward higher frequencies until **dY** is about **−3.01 dB**. Read the **second cursor’s frequency**. The dX readout gives the spacing between cursors.
3. Place a cursor at that frequency on the phase graph. Expect a reading near **−45°**.

Use the measured passband as the starting point. If it reads −0.30 dB, the target is **−3.31 dB**. Looking for an absolute −3 dB crossing would put the corner too low.

## 5. Compare with a measured filter

[![Measured QA403 magnitude and phase alongside the ideal RC response. Gain rolls off near 1.45 kHz and phase approaches minus 90 degrees.](assets/rc-response.png)](assets/rc-response.png)

For this comparison we used a separate 48 kHz QA403 recording with a four-second logarithmic sweep from 10 Hz to 21.5 kHz in a 256K buffer. We calculated the ratio of the two recorded channels in Python, preserving their relative timing. The plot shows the 20 Hz to 20 kHz portion. The shorter Quant setup above measures the same behavior.

| Frequency | Gain | Phase |
| --- | ---: | ---: |
| 100 Hz | −0.31 dB | −3.97° |
| **1,447 Hz** | **−3.31 dB** | **−45.07°** |
| 3,464 Hz | −8.58 dB | −67.36° |
| 10 kHz | −17.19 dB | −81.74° |

The measured corner is about 1% below the nominal prediction. Component tolerances and the load presented by the analyzer can affect the result. For a closer prediction, use the measured component values.

[Download the measured frequency, gain and phase data (CSV)](assets/rc-response.csv)

## 6. Try changing the phase correction

Keep the same capture and change **Delay Compensation** to **Automatic** on the Phase graph. Check **Applied Delay**. If Quant detects one sample, the displayed phase will turn upward at high frequencies. The gain curve remains unchanged.

[![Earlier Quant capture showing a 20.833 microsecond delay and a phase curve that turns upward to positive angles.](assets/rc-aligned.png)](assets/rc-aligned.png)

This earlier Quant capture illustrates the effect. At 48 kHz, one sample period is 20.833 µs. At 3,464 Hz the corresponding phase advance is **360° × 3,464 / 48,000 = 25.98°**. Adding that to −67.36° predicts −41.38°. The screenshot reads −41.39°.

The filter itself can shift the impulse peak. Restore **None (Preserve Delay)** to keep that contribution in the measured phase. If the detected delay is zero, try **Manual → 1 sample** to see the same effect, then restore **None**. See [Phase and delay](../theory/phase-and-delay.md).

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Gain rises with frequency | Check that **R+ IN** measures the signal before the resistor and **L+ IN** measures the voltage across the capacitor. Reversing these channels inverts the ratio. |
| Gain stays near 0 dB across the sweep | Check whether both inputs are connected to the same node and whether the capacitor returns to ground. |
| Missing or noisy response | Check the right reference cable and generator routing. For a baseline, bypass the filter with a cable and leave the reference connected. Expect nearly 0 dB gain and 0° phase. |
| Corner is off by a factor of ten | Verify the capacitor marking and units. **33 nF** is **0.033 µF**. |

[Back to Recipes](overview.md)
