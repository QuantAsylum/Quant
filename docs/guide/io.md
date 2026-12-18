# I/O Control

<span class="q-zoom" aria-hidden="true" style="width:184px;aspect-ratio:139/46;background-size:1381.294964028777% auto;background-position:25.49129702414374% 0.19342359767891681%"></span>

Open **I/O Control** to choose how Quant sets the input range and how the analyzer connects to your device. The toolbar shows the current full-scale input (FSI) and ranging strategy.

![QA403 I/O Control with Opt THD and unbalanced input and output selected](../assets/flyouts/io.png)

## Auto

For a sine measurement, Quant starts a fresh probe at maximum FSI using the current generator level. It then chooses a range for the measurement. Check the [generator level](generators.md) before starting.

- **Opt THD** chooses a range for measuring harmonic distortion.
- **Opt THD+N** considers noise as well as harmonic distortion. Choose this when the combined residual is the result you care about.

For multitone, noise and chirp, Quant uses peak headroom instead of the sine-wave distortion tables. See [Autorange settings](settings.md#autorange) for probe timing and thresholds.

!!! info "Theory of Operation"
    [How autoranging works](../theory/autoranging.md) explains why a +1 dBV signal can lead to two different range choices, with a chart of QA403 balanced-input recommendations.

## Manual

Select a number to fix the range in [dBV](../measurements/dbv.md) and turn off autoranging. The QA403 offers **0, 6, 12, 18, 24, 30, 36 and 42 dBV**. A lower range gives greater sensitivity. A higher range accommodates a larger signal before clipping.

Allow for the largest signal expected on **either** channel. For the [Quick Start loopback](../quick-start.md), a −20 dBV tone is 20 dB below the 0 dBV range. The FSI tile shows the range, while the RMS tile shows the signal level.

## Input

Match **Balanced** or **Unbalanced** to the input wiring. On the QA403 this selects the range table for Opt THD and Opt THD+N. The input hardware and voltage scaling stay the same. On the QA404, the selection switches the physical input route.

## Output

On the QA403 the setting determines where the requested generator voltage is measured.

- **Balanced** sets the voltage across the positive and negative legs together.
- **Unbalanced** sets the voltage from one leg to ground.

The QA403 adjusts its drive level accordingly. If a loopback reading is about 6 dB off, compare the wiring with **Output** before changing the generator level.

On the QA404 only the selected output route is active. **Grounded** disconnects the DAC from the connectors while the generator can continue running.

---

[← Back to I/O Control on the home page](../index.md#io)
