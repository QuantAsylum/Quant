# Compressor

Open **Automated Tests → Misc** and double-click **Compressor**. Use this test to answer two questions about a pedal or processor. **Static** measures how gain changes as you turn up the input. **Dynamic** measures how quickly the gain changes when the input suddenly gets louder or quieter.

## Read a complete run { #example }

[![Six compressor plots. Transfer, gain reduction and local ratio appear above aligned envelopes, attack and release, and the recorded voltages.](../assets/compressor.png)](../assets/compressor.png)

*Select the image to open the full-resolution capture.*

In this example, gain reduction begins near **−12 dBV** and reaches about **5 dB** at **0 dBV** input. The timing panel reports **9.007 ms attack** and **145.2 ms release**. The processor takes about 16 times as long to recover as it takes to reduce the gain.

## Connect and run

![Analyzer left output through the compressor to the left input, with the right output looped directly to the right input.](../assets/path-loopback.svg)

1. Use one analyzer in **Bursted** mode. Connect **left output → compressor → left input**. Connect **right output → right input** with a direct cable. Quant sends the same stepped sine to both outputs and uses the right loopback to measure the drive level and timing.
2. Enable the analog outputs and unmute them. In [I/O Control](../../guide/io.md), match the connections and select a **manual** input range. Allow headroom for makeup gain and the brief output peak before compression takes effect. The screenshot shows 6 dBV FSI. Choose the range for your device.
3. Enable the compressor. Record its threshold, ratio, attack, release and makeup gain settings. Disable any gate that cuts off the low-level tone.
4. Choose a [six-pane layout](../../guide/layout.md) to see all six plots. Assign a different target graph to each enabled result.
5. Start with **Static + Dynamic** at **1 kHz**. Check that the sweep levels suit your device before selecting **Apply**. Press <kbd>F3</kbd> after the run to reopen the test and change one setting at a time.

The default static sweep stops at **−10 dBV**. The illustrated run extends to **0 dBV** and holds the high step for about **400 ms**. A sweep that stops just as compression begins can miss most of the knee. Extend the range only if the processor and analyzer have enough headroom.

## Phase 1 · Static transfer { #static }

Quant holds each level for the dwell time and measures the fundamental during the final part of that interval. Read the top row from left to right.

### 1. Transfer

The horizontal axis is the measured input level from the right loopback. The vertical axis is the compressor output level. Both are in dBV. The straight **Uncompressed** line projects the low-level gain across the sweep. The measured curve bends away from it as compression increases.

In the example, the processor adds roughly 3.5 dB at low levels. At 0 dBV input, that gain would produce about +3.5 dBV output. The actual output is about −1.5 dBV. The **5 dB gap** is the gain reduction. This explains why the reduction can be larger than the difference between the input and output readings.

### 2. Gain reduction

Read the gap directly in dB. The flat section near zero shows where the processor maintains its low-level gain. Follow the curve to the right to see where reduction starts and how much is available for the dynamic test.

When the data supports a fit, Quant estimates a threshold, knee width and ratio. A soft knee spreads the transition over several dB. Compression starts near the fitted threshold minus half the knee width. The first visible bend can therefore occur below the reported threshold.

### 3. Local ratio

A **2:1** ratio means an additional 2 dB of input produces 1 dB more output. Quant estimates the slope over up to five neighboring points and takes its reciprocal. The example rises from 1:1 to nearly 2:1, then falls toward 1.6:1. The summary ratio describes the fitted region above the knee. It can differ from the highest local value.

A flat or falling output curve has no finite positive local ratio. Check the transfer graph for limiting or clipping if the ratio disappears.

### Static settings

| Control | Default | How to use it |
| --- | --- | --- |
| **Frequency** | 1,000 Hz | Shared by both phases. Choose 50 Hz to 20 kHz, limited to one quarter of the sample rate. At 48 kHz the upper limit is 12 kHz. |
| **Start Level / Stop Level** | −50 / −10 dBV | Choose ascending limits between −90 and 0 dBV. Include steady gain below the knee and clear compression above it. |
| **Level Step** | 1 dB | Use 0.1 to 20 dB. Plan for 5 to 401 levels. Smaller steps reveal a narrow knee. |
| **Dwell Time** | 500 ms | Hold each level for 10 to 5,000 ms. Increase this if the compressor is still adjusting when Quant measures it. |
| **Measurement Window** | 100 ms | The final 2 to 2,000 ms of each dwell. Include at least four cycles and use at most 80% of the dwell time. |
| **Direction** | Increasing | Choose **Decreasing** or **Both** to see whether the result depends on the previous level. Repeat with a longer dwell before interpreting a difference as hysteresis. |

Quant flags a point as unsettled when the measured output level changes by more than 0.25 dB between the two halves of the measurement window. Long sweeps may span several bursts, allowing the compressor to recover between blocks.

## Phase 2 · Dynamic response { #dynamic }

Quant plays one continuous sine at a low level, steps up to a high level, then returns to the original low level. All three lower graphs come from that same recording.

### 4. Aligned envelopes

Orange shows the measured input and blue shows the processor output. Quant estimates path delay from the start of the tone and aligns the envelopes. The upward step occurs at 0 ms. The blue trace briefly rises above its settled level while the compressor reacts. **Overshoot** is the difference between that peak and the settled high-level output.

When the input falls at about 400 ms in the example, the output initially falls below its starting level. The compressor is still applying gain reduction. Follow the blue trace as gain recovers.

### 5. Attack and release

This graph measures the loss of gain relative to the initial low-level segment. Quant uses the **measured** reduction for the timing thresholds. With a 5 dB plateau, the crossings are easy to identify.

| Reading | Measurement | Example |
| --- | --- | --- |
| **Attack** | From 10% to 90% of the reduction | 0.5 to 4.5 dB in about 9 ms |
| **Release** | From 90% to 10% remaining | 4.5 to 0.5 dB in about 145 ms |

The separate **63%** attack and **37% remaining** release readings start at the corresponding input step. Check which definition a manufacturer uses before comparing these results with a front-panel setting.

Quant estimates the envelope once per complete sine cycle using the positive and negative peaks. At 1 kHz that gives one estimate per millisecond. Interpolation can produce extra decimal places in the timing panel. Increase the tone frequency for finer time resolution, keeping in mind that the compressor may respond differently at another frequency.

### 6. Time domain

This view retains the individual voltage samples and the processor’s path delay. Zoom around **0 ms** to inspect attack or around **High Duration** to inspect release. Compare the orange input with the blue output to separate the time taken to pass through the device from the time taken to change gain.

### Dynamic settings

| Control | Default | How to use it |
| --- | --- | --- |
| **Level Selection** | Automatic | In **Static + Dynamic**, use the sweep to choose levels or select **Manual** for a repeatable pair. **Dynamic** alone always uses the manual levels. |
| **Target Reduction** | 6 dB | Automatic selects a measured drive near the requested 1 to 40 dB reduction. The high level stays within the sweep. If the largest measured reduction is 5 dB, a 6 dB target cannot be reached. |
| **Low Level / High Level** | −40 / −10 dBV | Manual levels range from −90 to 0 dBV. Keep the low level above noise and the high level within the compressed region. |
| **Initial Duration** | 250 ms | Allow 50 to 5,000 ms for the starting gain to settle. |
| **High Duration** | 500 ms | Hold the high level for 20 to 5,000 ms. Increase this if gain reduction never reaches a plateau. |
| **Release Duration** | 1,000 ms | Allow 20 to 10,000 ms for gain to recover. |

Automatic places the low level 15 dB below the estimated onset of compression, limited by the sweep start. If Quant cannot find a reliable knee, it uses the start level. For comparisons across several compressor settings, use the same manual levels and frequency.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No clear initial tone or alignment fails | Check the direct right loopback and left output. Both inputs must show the tone within 35 ms and within the first half of the initial segment. Raise the low level if a gate or noise masks it. |
| No clear knee | Check for bypass, extend the sweep below and above the transition, or reduce the step size. |
| Timing shows a dash | Quant needs at least 1 dB of measured reduction and a settled high segment. Allow enough time for the curve to cross both timing thresholds. |
| Gain has not recovered | Increase **Release Duration**. Quant checks whether the final gain returns to within 0.5 dB of the starting gain. |
| The sequence will not fit | Quant chooses a supported buffer for each capture. All three dynamic segments must fit in one buffer and each must contain at least four cycles. Shorten the durations or lower the sample rate. |

[Browse Misc tests](tests.md) · [Check for input overload](../../recipes/input-overload.md)
