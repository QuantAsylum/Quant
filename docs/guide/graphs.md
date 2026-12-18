# Graphs

To see **when** something happened, use a time graph. To find **which frequencies** are present, use a spectrum. To learn **what changed between two points** in a signal path, use a transfer function.

[Explore the controls](#anatomy) · [Choose a graph type](#pick-a-view) · [Compare two captures](#compare)

## Anatomy of a graph { #anatomy }

Select a number to jump to the matching control. This time-domain graph shows a 1 kHz tone and three measurement tiles. In this unbalanced QA403 loopback, the left input reads −30.00 dBV, matching the generator setting.

<div class="graph-tour">
<img src="../assets/graphs/pane.png" alt="Quant time-domain pane with three measurement tiles, a cyan sine wave and graph controls." width="777" height="448">
<svg viewBox="0 0 777 448" aria-hidden="true" style="position:absolute;inset:0;width:100%;height:100%;pointer-events:none" stroke="#ffcf48" stroke-width="1.5"><path d="M350 95L350 77"/><path d="M57 99L25 116"/><path d="M722 15L759 15"/><path d="M722 39L759 39"/><path d="M722 63L759 63"/><path d="M489 111L445 111"/><path d="M324 151L248 151"/><path d="M69 263L38 263"/><path d="M22 395L22 427"/><path d="M60 395L60 427"/><path d="M329 425L355 425"/></svg>
<a href="#part-1" aria-label="Measurement tiles" title="Measurement tiles" style="left:45.05%;top:21.21%">1</a>
<a href="#part-2" aria-label="Graph settings" title="Graph settings" style="left:7.34%;top:22.10%">2</a>
<a href="#part-3" aria-label="Add a measurement" title="Add a measurement" style="left:92.92%;top:3.35%">3</a>
<a href="#part-4" aria-label="Swap panes" title="Swap panes" style="left:92.92%;top:8.71%">4</a>
<a href="#part-5" aria-label="Pop out" title="Pop out" style="left:92.92%;top:14.06%">5</a>
<a href="#part-6" aria-label="Title" title="Title" style="left:62.93%;top:24.78%">6</a>
<a href="#part-7" aria-label="Legend" title="Legend" style="left:41.70%;top:33.71%">7</a>
<a href="#part-8" aria-label="Vertical axis" title="Vertical axis" style="left:8.88%;top:58.71%">8</a>
<a href="#part-9" aria-label="Pane and domain" title="Pane and domain" style="left:2.83%;top:88.17%">9</a>
<a href="#part-10" aria-label="Freeze" title="Freeze" style="left:7.72%;top:88.17%">10</a>
<a href="#part-11" aria-label="Horizontal axis" title="Horizontal axis" style="left:42.34%;top:94.87%">11</a>
</div>

[Open the unmarked graph at full size](../assets/graphs/pane.png)

<span id="part-1" class="graph-key">1</span> **Measurement tiles** — Read the values above the plot. **FSI** and **Buffer Size** describe the setup. **L RMS (Time)** measures the left input.

<span id="part-2" class="graph-key">2</span> **Graph settings** — Select the gear inside the pane to change its **Domain**, traces and axes. The toolbar gear opens [Global Settings](settings.md).

<span id="part-3" class="graph-key">3</span> **Add a measurement** — Select **+** to choose [measurement tiles](tiles.md) for this graph. Available measurements depend on its domain.

<span id="part-4" class="graph-key">4</span> **Swap panes** — Drag the dotted handle onto another graph to exchange their positions. To change the number of panes, use [Graph Layout](layout.md).

<span id="part-5" class="graph-key">5</span> **Pop out** — Use the magnifying glass to open the graph in a separate window. This gives a detailed view without rearranging the other panes.

<span id="part-6" class="graph-key">6</span> **Title** — Identifies the plot. Check the domain badge when a custom title leaves the graph type unclear.

<span id="part-7" class="graph-key">7</span> **Legend** — Match each color to a source and channel. Select a legend entry to toggle visibility. Right-click it for actions specific to that series.

<span id="part-8" class="graph-key">8</span> **Vertical axis** — Read the quantity and units before comparing heights. Here the peaks reach about ±0.045 V. The RMS tile expresses the same signal in dBV.

<span id="part-9" class="graph-key">9</span> **Pane and domain** — **1 TD** means the first graph is in the time domain. **FD** identifies a spectrum and **VIZ** a visualizer.

<span id="part-10" class="graph-key">10</span> **Freeze** — Select **FRZ** to hold this graph while the others continue updating. Select it again to resume.

<span id="part-11" class="graph-key">11</span> **Horizontal axis** — Check the scale and units. Here 0.300 to 0.310 seconds spans 10 ms. Ten cycles in that interval correspond to 1 kHz.

## Pick a view

Select the **gear inside the graph**, choose **Domain**, review the source and channel, then select **Apply**. Changing the view changes how you examine the data. A different domain may need a different signal or reference.

### Time Domain (TD)

[![A 1 kHz sine wave over ten milliseconds](../assets/graphs/time.png)](time.md)

**Is the waveform clipping?** Look at voltage versus time. Flat peaks, brief glitches and delays are easier to locate here than in a spectrum. [Read a waveform →](time.md)

### Frequency Domain (FD)

[![Spectrum with a dominant line at 1 kHz above the noise floor](../assets/graphs/spectrum.png)](spectrum.md)

**Where is the energy?** The ten cycles above appear as a single dominant peak at 1 kHz. Look for harmonics at multiples of that frequency and other tones between them. [Read a spectrum →](spectrum.md)

### Transfer Function

[![Illustrative gain response with a flat middle and roll-off at both ends](../assets/graphs/transfer.svg)](transfer.md)

**How does a device change the signal?** Compare the response with a reference. A lower output at 20 Hz could mean less gain or simply a weaker input. Measuring both tells you which. [Understand the reference and results →](transfer.md) · [Choose phase timing →](transfer.md#phase-timing)

### Visualizer

[![Harmonic Levels shown by the THD Bargraph visualizer](../assets/graphs/harmonics.png)](visualizers.md)

**Which harmonic dominates?** Select **Visualizer → THD Bargraph** for the example above. **Harmonic Levels** is the title of this particular plot. The same domain also offers **Oscilloscope** and **Chirp Harmonics / THD**. [Compare visualizers →](visualizers.md)

### Result Series

[![Illustrative distortion measurements at successive output levels](../assets/graphs/results.svg)](results.md)

**Result Series** displays the output of [Automated Tests](tests.md). In this example, the test increases the output level in steps and measures THD at each step. Follow the curve to see where distortion starts to rise. [Read a result series →](results.md)

## Inspect a trace

| Task | Action |
| --- | --- |
| Zoom in or out | Place the pointer over the feature and turn the mouse wheel. |
| Pan | Drag inside the plot with the left mouse button. |
| Examine a region | Drag a rectangle with the middle mouse button. |
| Recover the full view | Right-click the plot and choose **Autoscale**. |
| Locate a value | Right-click a supported legend entry and choose **Add X Cursor**. Drag the cursor along the trace. |
| Compare positions | With two cursors, read **dX** and **dY** in the summary. On a time axis, **1/dX** gives frequency when the cursors span one cycle. |
| Copy the graph | Right-click the plot and choose **Copy as PNG** for a bitmap or **Copy as SVG** for scalable artwork. |
| Copy rows of graphs | Press <kbd>C</kbd> to open [Capture Graphs](keyboard-shortcuts.md#capture-graphs). Select the rows to copy and confirm to place the image on the clipboard. |

The **F** marker in a spectrum identifies the detected fundamental. A cursor is a position you choose yourself. Available menu commands depend on the graph and series.

## Compare two captures { #compare }

To keep one trace on screen while the next measurement arrives, take a snapshot.

1. Right-click the live legend entry and choose **Snapshot Series**. To keep every visible series, right-click the plot and choose **Snapshot Visible Series**.
2. Leave **FRZ** off. Change one test condition and compare the live trace with the saved curve.
3. Right-click the snapshot to hide, rename or export it. **Clear Snapshots** removes the graph’s saved comparisons.

A snapshot preserves existing data without starting a capture. Use **FRZ** instead when you want the entire pane to stay still while you inspect it.

[← Back to the app overview](../index.md#graphs)
