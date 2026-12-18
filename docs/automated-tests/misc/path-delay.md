# Path Delay

Open **Automated Tests → Misc** and double-click **Path Delay**. Quant sends the same repeatable burst of noise to both outputs, records both inputs and finds delayed copies of the burst by correlation. One run uses a single, unaveraged capture.

## Choose a mode before wiring { #modes }

| Question | Mode | Timing reference |
| --- | --- | --- |
| How much latency does this processor introduce? | **Single arrival** | Right loopback. Reports the strongest path, which can arrive later than the first. |
| How far apart are the repeats from a delay pedal? | **Multiple arrivals** (default) | Right loopback. Lists distinct arrivals in time order. |
| How long after the left output does the right output respond? | **Stereo (relative)** | Earliest detected arrival on either input. |

### Single arrival and Multiple arrivals

![Left analyzer output passes through the device to the left input. The right output connects directly to the right input.](../assets/path-loopback.svg)

Use the right channel as a timing reference. It records the original burst through the analyzer. Quant compares the left response against that recording. To check the setup, temporarily replace the device with a cable. With two direct paths, expect a delay close to zero.

### Stereo (relative)

![Both channels pass through the stereo device to their respective analyzer inputs.](../assets/path-stereo.svg)

Connect both channels through the device. Quant compares each input with the generated burst. If the left side arrives first and the right follows 25 ms later, the table shows **L at 0 ms** and **R at 25 ms**. There is no independent loopback for measuring absolute device latency. Both outputs carry identical bursts, so a cross-channel echo cannot be traced to a particular output.

#### Stereo example { #stereo-example }

<div style="position:relative;overflow:hidden;aspect-ratio:1564/906;max-width:1564px">
<img src="../assets/stereo-plots.png" alt="Stereo capture and correlation above seven pairs of arrival levels. Blue marks the left channel and orange the right." style="position:absolute;max-width:none;width:101.98209719%;height:auto;left:-0.95907928%;top:-2.86975717%">
</div>

**Stereo Capture** (upper left) shows the recorded voltages. **Stereo Correlation** (upper right) makes the repeat spacing easier to see. The blue left-channel peaks are about **150 ms** apart. The orange right-channel peaks are about **40 ms** apart.

**Stereo Arrival Levels** pairs arrivals by number within each channel. The second pair is nearly equal in level (−2.65 dB left and −2.62 dB right), even though the two arrivals occur at different times. Each channel uses its own first arrival as 0 dB.

## Measure a delay pedal

1. Connect one analyzer using the loopback diagram. Select **Bursted**, enable analog output and unmute it. In [I/O Control](../../guide/io.md), choose a **manual** input range that accommodates both the device output and the direct loopback.
2. Set the pedal to a repeat interval near **250 ms**. Start fully wet so the original dry signal is absent. Let earlier echoes fade.
3. Choose **Multiple arrivals**. At 48 kHz, try **256K**, a **20 ms** burst, **5 ms** minimum separation and a **−45 dB** threshold. Start at a low burst level appropriate for the device. The default is **−20 dBV** (100 mV RMS).
4. Set **Max Processing Delay** to **0 ms** for this fully wet example. Choose a different graph slot for each result. A [four-pane layout](../../guide/layout.md) lets you see all four at once.
5. Check **Max Path Delay** and select **Apply** to run. When the table opens, compare **Interval** with the pedal setting. The first arrival can include processing latency as well as the intended delay.
6. Press <kbd>F3</kbd> in the main window to reopen the last run. Change one setting and repeat. For example, increase feedback and check whether the level falls more slowly with each repeat.

## Set the capture length

**Buffer Size** starts from the analyzer’s current setting and applies only to this test capture. **Use Current Values** picks up the analyzer’s buffer size again. F3 recalls the previous run’s choice. Quant uses the current sample rate and reserves 10 ms of silence at each end.

**Max Path Delay** ≈ buffer samples ÷ sample rate − burst duration − 20 ms.

| Buffer at 48 kHz | Capture duration | Max Path Delay with a 20 ms burst |
| --- | ---: | ---: |
| 64K | 1.365 s | 1.325 s |
| 256K | 5.461 s | 5.421 s |

A 64K record can catch echoes near 0.5 s and 1.0 s but misses one at 1.5 s. Allow for processing delay even in Stereo, where the displayed times start at the earliest arrival.

## Adjust detection

| Setting | Default and range | How to use it |
| --- | --- | --- |
| **Burst Level** | −20 dBV · −80 to 0 dBV | RMS level on each output. Check for clipping on both inputs. |
| **Burst Duration** | 20 ms · 5 to 500 ms | A longer burst can help in noise. It leaves less time for late arrivals. |
| **Threshold** | −45 dB · −90 to 0 dB | Relative to the strongest peak. Quant uses the higher of this threshold and its background estimate. A quieter echo can fall below either limit. |
| **Min Separation** | 5 ms · 0.1 to 30,000 ms | Must fit within Max Path Delay. Increase it to group ringing around one arrival. Reduce it to resolve closely spaced repeats. |
| **Max Arrivals** | 20 · 2 to 100 | Quant retains the strongest distinct peaks up to this limit, then sorts them by time. |
| **Max Processing Delay** | 10 ms · 0 to 30,000 ms | In Multiple arrivals, earlier peaks are **Processing**. The first peak at or beyond this time is **Echo 1**. Zero includes every arrival as an echo. |

Single arrival uses only the strongest peak and disables the repeat detection controls. Stereo applies detection independently to each input and disables **Max Processing Delay**.

## Match the graphs to the table

| Default slot | Result | How to read it |
| --- | --- | --- |
| Graph 1 | **Time Domain** | Both recorded voltages against capture time. Check for a missing channel or overload. |
| Graph 2 | **Delay Profile** | Peaks mark likely arrivals. The **strongest** peak is 0 dB. The search uses every sample even when the graph shows a reduced set of points. |
| Graph 3 | **Arrival Levels** | In Multiple and Stereo, the **first** arrival is 0 dB. A stronger later arrival has a positive level. |
| Graph 4 | **Repeat Interval** | In Multiple and Stereo, each bar gives the gap to the previous arrival on that channel. |

**Delay** is the time from the loopback reference. **Samples** expresses that time in sample periods. Quant interpolates the peak, so fractional values are expected. **Interval** and **Change** compare consecutive arrivals. **Level** uses the first arrival as its reference.

- **Single arrival** reports **Polarity**. A plus or minus sign gives the sign of the strongest correlation peak relative to the loopback. Filtering can reshape the peak, so check a direct loopback before diagnosing a wiring inversion.
- **Multiple arrivals** shows **Path**. Processing rows remain in the table. Changing the processing threshold changes the labels and which intervals enter the feedback estimate. It leaves the measured times intact.
- **Stereo** shows **Channel** and **Rel. delay**. The table interleaves both channels by time. Arrival numbers, levels and intervals are calculated separately for each side. The capture graph retains the original recording time.

## Work through a repeat estimate { #work-through-a-repeat-estimate }

### Mono example · Multiple arrivals { #mono-example }

This measurement uses the left channel for the pedal and the right channel for the loopback. The pedal repeats about every 150 ms. **Max Processing Delay** is set to **6 ms** for this run.

<div style="position:relative;overflow:hidden;aspect-ratio:1564/906;max-width:1564px">
<img src="../assets/mono-plots.png" alt="Mono Path Delay capture, seven numbered correlation peaks and arrival levels from 0 to −35.27 dB." style="position:absolute;max-width:none;width:102.74936061%;height:auto;left:-1.98209719%;top:-5.07726269%">
</div>

In **Capture**, orange shows the right loopback and blue shows the left response. In **Correlation**, the orange markers identify seven arrivals. Match each marker number to the corresponding bar in **Arrival Levels** and the row in the summary below. Arrival #7 is the sixth echo, **35.27 dB below the first arrival**.

![Path Delay summary with one processing arrival followed by six echoes. Quant reports a mean interval of 149.9 ms and estimated feedback of 47.32%.](../assets/mono-summary.png)

**Why is the first echo arrival #2?** The strongest signal arrives at **4.911 ms**, below the 6 ms cutoff. Quant labels it **Processing** and uses it as the table’s 0 dB reference. The next arrival at **154.8 ms** is **Echo 1**. The initial −2.77 dB change is excluded from the feedback estimate.

**How does Quant get 47.32% feedback?** Follow Echo 1 through Echo 6. Six echoes give five intervals.

| Quantity | Calculation from the table |
| --- | --- |
| Mean interval | (904.5 − 154.8) / 5 ≈ **149.9 ms** |
| Mean change | (−35.27 − (−2.77)) / 5 = **−6.50 dB per repeat** |
| Estimated feedback | 100 × 10^(−6.50/20) ≈ **47.32%** of the previous echo’s amplitude |
| Estimated T60 | (60 / 6.50) × 0.1499 ≈ **1.384 s** |

T60 projects how long the repeats would take to fall by 60 dB at this rate. That is why the estimate extends beyond the last detected echo at 904.5 ms. For decay in a room, see [acoustic RT60](../../guide/transfer.md#rt60).

## Troubleshoot the result

- **No feedback estimate.** Multiple arrivals needs at least two echoes after processing rows are excluded. Each interval must be within 5% of the mean or 0.1 ms, whichever tolerance is larger. Check for missed peaks or modulation. T60 also needs a falling level.
- **Stereo shows fewer repeats than expected.** Quant skips the first level change on each side because it can include dry signal. Each side needs at least three arrivals for feedback. With alternating echoes, compare adjacent table times across channels to find the left-to-right gap.
- **Late echoes disappear.** Check the capture length first. Then inspect the profile against the detection threshold and check **Max Arrivals**. Filtering, clipping and changes in repeat shape can bias the estimated feedback.

[Back to Misc tests](tests.md) · [Browse all groups](../overview.md)
