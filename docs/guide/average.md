# Averaging

<span class="q-zoom" aria-hidden="true" style="width:152px;aspect-ratio:113/46;background-size:1699.1150442477876% auto;background-position:33.81294964028777% 0.19342359767891681%"></span>

Open **Averaging** to combine repeated captures. These controls share their values with [Global Settings → Acq Settings](settings.md#averaging). Individual graph traces can override them.

![Averaging with TD and FD Count off and Power (RMS) selected](../assets/flyouts/average.png)

**Both stages are off in this example.** The FD Mode field shows the method Quant will use when you select a count.

## TD — captures per group

Choose how many captures to combine before the FFT. Quant aligns the waveforms and averages their signed samples. A repeatable signal reinforces itself while unrelated noise tends to cancel. A signal that changes phase between captures can also cancel.

Time-domain averaging requires **Bursted** acquisition. Select **Off** to pass each capture directly to the FFT.

## FD Mode — how to combine spectra

| Method | Use it when… |
| --- | --- |
| **Power (RMS)** | You want a steadier spectrum that preserves noise power. |
| **Magnitude** | You want to average spectral amplitudes. |
| **Complex (coherent)** | You have a repeatable, phase-aligned signal. Incoherent noise can cancel, making measured THD+N appear lower. |

Coherent options are unavailable when the acquisition mode cannot maintain alignment. Check **Acquisition Mode** in [Acq Settings](settings.md#acq-settings).

## FD Count — groups per average

Select the number of successive spectra to combine. **Off** bypasses frequency averaging regardless of the selected mode.

For example, with **TD = 2** and **FD Count = 4**, Quant combines two captures before each FFT and four spectra afterward. A full average uses eight captures.

## Reset and global settings

**Reset** clears accumulated global history and keeps the selected methods and counts. Use it after changing the test signal to keep earlier results out of the next comparison. Traces using local averaging overrides retain their own history.

The **globe** opens the same averaging defaults in Global Settings. If one trace behaves differently, check its local override before changing the global values.

---

[← Back to Averaging on the home page](../index.md#average)
