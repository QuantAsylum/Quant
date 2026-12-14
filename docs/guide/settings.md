# Global Settings

Open the **gear beside the Run control** to change settings across Quant. The gear inside a graph controls only that graph.

Select a section below to match the tabs in the dialog. The pictures show one QA403 session. Values and available controls depend on your device and routing. Use **Apply** to save your changes or **Cancel** to close without applying the draft.

[Application](#application) · [Routing](#routing) · [Acq Settings](#acq-settings) · [Measurement](#measurement) · [Default Units](#default-units) · [Monitor](#monitor) · [Generator](#generator) · [DAC Routing](#dac-routing) · [Other](#other)

## Application

### Reset

![Reset in Global Settings](../assets/settings/reset.png){ width="511" }

**Set Defaults** — Restore defaults across all Global Settings tabs. Select **Apply** to save them. Save your workspace first if you want to return to the current setup.

**Reset Friendly Names** — Deletes saved analyzer nicknames. Quant prompts for names again when the analyzers reconnect.

### Appearance

![Appearance in Global Settings](../assets/settings/appearance.png){ width="511" }

**Theme** — Choose the color scheme for all Quant windows. Select the theme before choosing channel colors.

**Default Left Channel Color** — Sets the default left trace color for this theme. The example uses cyan.

**Default Right Channel Color** — Sets the default right trace color for this theme. Choose a contrasting color so overlapping traces are easy to follow.

**Translucent Dialog** — Lets the graph show through a dialog. Clear it for an opaque background when reading small labels.

**Show Logo in Graph** — Shows the QuantAsylum mark inside the graph area.

### Number Formatting

![Number Formatting in Global Settings](../assets/settings/number-formatting.png){ width="511" }

**Log Format Digits after DP** — Sets decimal places for logarithmic readings. With two places, −6.023 dB displays as −6.02 dB.

**Linear significant digits** — Sets total significant digits for linear values in engineering notation. Choose 3–6. At four digits, 0.0123456 V displays as 12.35 mV. Formatting changes displayed precision only.

## Routing

### Engine Input

![Engine Input in Global Settings](../assets/settings/engine-input.png){ width="511" }

**Engine Input** — Selects the measurement source. For [QA403 loopback](../quick-start.md), use **Analyzer ADC (analog)**.

**Input Device** — The upper selector identifies the analyzer. The PC input selector below it supplies the one-second loopback test. Choosing a PC test input does not switch the measurement engine.

**Input Sample Rate** — Sets the analyzer sampling rate. On a single analyzer the analog output follows this rate. At 48 ksps the Nyquist frequency is 24 kHz.

### Engine Output

![Engine Output in Global Settings](../assets/settings/engine-output.png){ width="511" }

**Engine Output** — Choose the analyzer DAC for synchronized analog loopback or a PC DAC for playback through a computer audio device.

**PC Output Device** — Select the computer playback endpoint used for the test signal. Listening to the analyzer uses a separate device choice under **Monitor**.

**Output Sample Rate** — Locked to input for the same analyzer. For PC DAC measurements use 48 ksps on both sides in this build.

**Clock Relationship** — Reports how input and output clocks relate. Two independent devices set to 48 ksps can still drift relative to each other.

**DAC full-scale output (dBV RMS)** — Enter the measured RMS level of a full-scale sine at the current PC volume. Quant uses this to scale playback. Recheck it if you change volume. This is separate from the dBr reference.

**Amp & Freq Settling (ms)** — Minimum wait before capture after a steady PC signal changes level or frequency. Increase it if the beginning of each measurement includes a transition.

### Loopback Test

![Loopback Test in Global Settings](../assets/settings/loopback-test.png){ width="511" }

**Test ADC/DAC (1 s)** — Tests selected PC audio devices. With a DAC selected it plays a 1 kHz tone at −20 dBFS for one second. With an ADC selected it also measures input. Check the playback destination and volume first.

**Input level** — Peak level from the selected PC ADC. With no input selected, −∞ dBFS is expected.

**Status** — Reports whether the test ran and its outcome. **Not run** means there is no result yet.

## Acq Settings

### Acquisition

![Acquisition in Global Settings](../assets/settings/acquisition.png){ width="511" }

**Acquisition Mode** — **Continuous** keeps the stimulus playing during acquisition. **Bursted** sends it in separate acquisitions and supports coherent time averaging.

**HW Buffer Size** — Sets the sample count per buffer. Larger buffers separate closely spaced FFT bins at the cost of longer updates. At 48 ksps, 64k samples span about 1.37 seconds and bins are about 0.73 Hz apart.

### Averaging

![Averaging in Global Settings](../assets/settings/averaging.png){ width="511" }

**TD Averaging Mode** — **Coherent** averages aligned waveforms before the FFT. Use it with a repeatable signal in bursted mode. **Off** bypasses this step.

**TD Averages** — Number of captures in each time-domain group. Quant remembers the count when the mode is off.

**FD Averaging Mode** — **Power** preserves noise power, **Magnitude** averages amplitudes and **Complex** can suppress incoherent noise through phase cancellation. See [Averaging](average.md).

**FD Averages** — Number of groups combined in the frequency domain. Two TD captures per group and four FD groups use eight captures for a full average.

### Processing

![Processing in Global Settings](../assets/settings/processing.png){ width="511" }

**Preferred Window** — Selects the default FFT window. The window affects how energy spreads around a tone and the width needed to integrate it.

**Snap Frequencies To Bin Centers** — Moves discrete generator frequencies to the nearest FFT bin during acquisition. The saved request stays unchanged. Clear this if the exact requested frequency matters.

### Bursted Settings

![Bursted Settings in Global Settings](../assets/settings/bursted-settings.png){ width="511" }

**Pre Buffer (ms)** — Allows time for input latency before the main capture. Increase it for a longer signal path delay.

**Pause Between Bursts (ms)** — Adds a wait after a burst completes and before the next starts. Zero adds no intentional pause.

**Show Pre/Post Buffer In Display** — Includes samples before and after the main buffer in the hardware trace. Use this to inspect timing at the edges.

### Autorange

![Autorange in Global Settings](../assets/settings/autorange.png){ width="511" }

**AR Probe Duration (ms)** — Target length of the temporary capture used to select the full-scale input range (FSI). A longer probe includes more cycles of a low tone.

**AR Retrigger (dB)** — Change in signal level from the last reference level required to run another probe.

**AR Hysteresis (dB)** — Ignores small fluctuations around the reference when reconsidering the preferred range. This helps prevent repeated range changes.

**AR Skip Below (dBV)** — Below this threshold Quant chooses the minimum FSI instead of optimizing the range.

**AR Retrigger on Frequency Change (1%)** — Requests a new probe before a burst when the tone changes by at least 1% from the last accepted capture. Leave it off to avoid extra probes during sweeps.

## Measurement

### General

![General in Global Settings](../assets/settings/general.png){ width="511" }

**Display Measurement Regions** — Overlays colored regions on the spectrum. Red marks exclusions for THD+N and residual RMS, blue marks the fundamental and amber marks selected harmonics.

**Small Measurement Tiles** — Reduces tiles to 70% size in graphs, separate windows and SVG exports to leave more room for the plot.

### Measurement Band

![Measurement Band in Global Settings](../assets/settings/measurement-band.png){ width="511" }

**Measurement Start Frequency** — Lower bound for band-limited results such as RMS and THD+N. Raise it to exclude low-frequency content.

**Measurement Stop Frequency** — Upper bound for these calculations. Use the same band when comparing results because a wider band can include more noise.

### Harmonics

![Harmonics in Global Settings](../assets/settings/harmonics.png){ width="511" }

**Selection** — Include all in-band harmonics from H2 upward or choose **First N harmonics** to limit the THD calculation.

**Harmonic Count for THD** — Counts harmonics excluding the fundamental. Five means H2 through H6. The measurement stop frequency and Nyquist limit still apply.

**Harmonic Count for Summary** — Controls the individual harmonic rows shown from H2 upward. Zero hides those rows without changing the THD count.

### Fundamental Detection

![Fundamental Detection in Global Settings](../assets/settings/fundamental-detection.png){ width="511" }

**Fundamental Detection Strategy** — **Use Peak** follows the strongest tone. Choose **Specify Frequency** when a different peak could be mistaken for the fundamental.

**Specified Fundamental Frequency** — Enter the expected tone frequency for **Specify Frequency**. For example, enter 1 kHz for a 1 kHz distortion test.

**Tone/Harmonic Amplitude Method** — Controls how Quant measures spectral peaks, the fundamental and harmonics. **Integrated Tone Power** sums power across a band of bins, including noise in those bins. Weak harmonics can be noise-limited.

**Integration Half-Width** — Number of bins on each side of each tone. ±7 includes the center for 15 bins total. **Auto** follows the window. The indicated Hz span depends on sample rate and FFT size.

**Notch Width** — Width in octaves of the rejection band around the fundamental for THD+N. A wider notch also excludes more nearby noise.

**Show Fundamental Marker** — Places the F marker on the detected fundamental. Check its position before interpreting distortion.

### Reference and Offsets

![Reference and Offsets in Global Settings](../assets/settings/reference-and-offsets.png){ width="511" }

**Link Input Offsets** — Uses the left correction for both channels. Clear it for different signal paths.

**Left Input Offset (dB)** — Adjusts the measured left level for external gain or attenuation. For example, compensate a 20 dB attenuator with +20 dB.

**Right Input Offset (dB)** — Independent right correction when offsets are unlinked.

**Output Offset (dB)** — Adjusts the generator reference used in gain calculations. Use it to account for a level change between the generator and the device input.

### Miscellaneous

![Miscellaneous in Global Settings](../assets/settings/miscellaneous.png){ width="511" }

**Default Load Impedance** — Load in ohms used for power calculations and tests that do not specify another load. For example, 2 V RMS across 4 Ω is 1 W. Enter the actual load value.

## Default Units

![Default Units in Global Settings](../assets/settings/default-units.png){ width="511" }

**Y Axis Units** — Sets the starting unit for graph levels. Choose dBV for voltage relative to 1 V RMS.

**Default Distortion Units** — Choose how distortion is reported. For example, a ratio of 0.001 is 0.1% or −60 dB.

**0 dBr = (dBV)** — Sets the reference for graphs using global dBr. At the pictured −10 dBV setting, a −16 dBV signal reads −6 dBr. See [Setting a dBr reference](../measurements/dbr.md).

**Mic Sensitivity (dBV/Pa)** — Voltage produced by the microphone at 1 Pa, expressed in dBV. Quant uses this value for dBSPL. Check the microphone calibration and account for preamp gain only once.

## Monitor

![Monitor in Global Settings](../assets/settings/monitor.png){ width="511" }

**Monitor analyzer input on PC** — Plays the primary analyzer input, including autorange probes and retries. Playback follows the analyzer sample rate and is silent between bursts. Select **Apply** to start or stop. Master Mute also silences monitoring.

**Monitor DAC device** — Select the listening device. Choose a different device from the PC test DAC for simultaneous monitoring and generation.

**Monitor gain (dB)** — Adjusts listening level from −50 to +50 dB. At 0 dB, 1 V peak at the calibrated input corresponds to digital full scale. Start with low gain.

**Startup buffers** — Number of ADC buffers collected before playback. More buffers help smooth irregular delivery but increase delay.

**Status** — **Ready** means Quant has opened the output stream. **Not Ready** is normal when monitoring is off. Otherwise check the playback device and sample rate.

## Generator

### Generator Selection

![Generator Selection in Global Settings](../assets/settings/generator-selection.png){ width="511" }

**Waveform tabs** — Use **Sine**, **Multitone**, **Noise** or **Chirp** across the top to inspect parameters. Opening a tab alone does not select that waveform for output.

**Generator Selection** — Choose the active signal with the buttons below the tabs. The highlighted button shows the source. The globe opens **DAC Routing**.

### Sine

![Sine in Global Settings](../assets/settings/sine.png){ width="511" }

**Enable** — Tone 1 stays on while Sine is selected. Enable tones 2–4 individually to add them to the same signal.

**Frequency (Hz)** — Sets the frequency of this tone. Use the calculator to enter Hz or kHz. Bin snapping can shift the frequency during generation.

**Amplitude** — Sets the level of this tone alone. When adding tones, allow headroom for their combined peaks.

**Phase (deg)** — Sets the starting phase of this tone. Changing the relative phases changes the shape and peak level of the combined waveform.

### Tone 2

![Tone 2 in Global Settings](../assets/settings/tone-2.png){ width="511" }

**Tone 2** — For a two-tone signal, enable this row and enter a second frequency, amplitude and phase. Disabled fields retain the displayed values.

### Tone 3

![Tone 3 in Global Settings](../assets/settings/tone-3.png){ width="511" }

**Tone 3** — Adds a third independent sine. The example shows 3 kHz stored but disabled.

### Tone 4

![Tone 4 in Global Settings](../assets/settings/tone-4.png){ width="511" }

**Tone 4** — Adds the fourth sine. For many regularly spaced tones, use **Multitone** instead.

### Multitone

![Multitone in Global Settings](../assets/settings/multitone.png){ width="511" }

**Start Frequency (Hz)** — Lower end of the tone series.

**Tones per Octave** — Sets spacing. Three tones per octave divides each frequency doubling into three equal logarithmic steps.

**Stop Frequency (Hz)** — Upper limit of the tone series.

**Total RMS** — Target level for all tones combined. Increasing the count shares that level across more tones.

### Noise

![Noise in Global Settings](../assets/settings/noise.png){ width="511" }

**Distribution** — **Uniform** produces bounded amplitudes. **Gaussian** produces normally distributed samples with occasional larger peaks.

**Amplitude** — RMS level of the noise. Leave headroom for peaks when switching distributions.

### Chirp

![Chirp in Global Settings](../assets/settings/chirp.png){ width="511" }

**Amplitude** — RMS level of the logarithmic sweep.

**Start Frequency (Hz)** — Frequency at which the sweep begins.

**Stop Frequency (Hz)** — Frequency at which the sweep ends.

**Buffer Usage (%)** — Fraction of the hardware buffer occupied by the chirp. At 40%, the remaining 60% is silence. Use at least 32k samples at 48 ksps, 64k at 96 ksps or 128k at 192 ksps.

**Pre-Silence (ms)** — Places silence before the sweep begins. Allow enough unused buffer time to accommodate it.

## DAC Routing

![DAC Routing in Global Settings](../assets/settings/dac-routing.png){ width="752" }

**Reading the diagram** — Follow the white signal path from left to right. Click a switch box to cycle through its positions. The diagram shows logical routes. Check your analyzer’s physical connectors and **I/O Control** before connecting cables.

**Generator Source** — Cycles through the available waveforms. This is the same choice as **Generator Selection**.

**Muting** — Changes the mute switch in the signal path before the output branches.

**Analog Output Select** — Cycles between balanced, ground and unbalanced positions in the diagram.

**Digital Output Select** — Cycles through the digital paths labeled I2S, S/PDIF and COAX. Available hardware connections depend on the model.

**PC Source** — Selects what feeds the PC DAC. Follow the line to the generator, **N/C** (disconnected) or **ADC Monitor**. Set listening gain on the Monitor tab.

## Other

### Logging

![Logging in Global Settings](../assets/settings/logging.png){ width="511" }

**Maximum file size (MB)** — Limits each log file separately. Operational and development files have independent limits.

**At size limit** — Stop writing to disk or rotate to another file. The viewer continues receiving messages in either case.

**Retained files (total)** — Includes the current file. With three retained files, rotation keeps the current file and up to two older ones per log type.

**Viewer history (messages)** — Number of recent messages kept in memory before viewer filters are applied. Changing this does not alter disk retention.

**Status** — Shows recording state, current size and rotation count.

**File** — Shows the active log path. The folder icon opens its directory and the copy icon copies the path.

[← Back to the toolbar overview](../index.md#settings)


