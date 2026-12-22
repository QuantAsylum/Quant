# Quant Help

## Installing

Open [Quant Releases on GitHub](https://github.com/QuantAsylum/Quant/releases) to see all published versions, including pre-releases.

1. Check the release dates to find the newest build. **Pre-release** marks a preview such as an alpha. If you prefer a stable build, look for **Latest**. If all releases are previews, a stable build isn't available yet.
2. Read the release notes, then expand **Assets** if the files are hidden. Skip the **Source code** archives.
3. Choose your operating system below to find the right download.

=== "Windows"

    On **64-bit Windows (x64)**, download the file ending in `-win-x64-Setup.exe`. Run the installer and follow the prompts. Open Quant and look for your analyzer in **Trace Pool**.

=== "Linux"

    Choose the package for your **64-bit Intel or AMD** system. Open a terminal in the download folder and replace `FILENAME` with the downloaded file's full name, including the extension.

    | Distribution | Download | Install |
    | --- | --- | --- |
    | Ubuntu or Debian | `_amd64.deb` | `sudo apt install ./FILENAME` |
    | Fedora | `.x86_64.rpm` | `sudo dnf install ./FILENAME` |

    Open Quant. If your analyzer is missing from **Trace Pool**, see [Linux USB access](guide/installing.md#linux).

=== "macOS"

    On a **Mac with Apple silicon**, download the file ending in `-osx-arm64.dmg`. Open the disk image, drag **Quant** to **Applications**, then launch it from there. Look for your analyzer in **Trace Pool**.

[Check your installation →](guide/installing.md)

## Quick Start

**Ready to measure?** Connect your analyzer in loopback and check both channels with a 1 kHz test tone.

[Make your first measurement →](quick-start.md){ .md-button .md-button--primary }

## App overview

The top bar controls the measurement. The left sidebar shows the setup, the graphs show the results, and the bottom bar reports the state of the system.

<div class="q-map">
<img src="assets/quant-window.png" alt="Quant with a QA403, two upper plots for voltage and harmonics, and a spectrum spanning the lower half." width="1920" height="1080">
<a href="#menu" title="Menu" aria-label="Menu" style="left:0%;top:0%;width:3.3333333333333335%;height:5%"></a>
<a href="#tests" title="Automated tests" aria-label="Automated tests" style="left:4.6875%;top:0%;width:2.604166666666667%;height:5%"></a>
<a href="#quick" title="Quick Setup" aria-label="Quick Setup" style="left:7.291666666666667%;top:0%;width:2.604166666666667%;height:5%"></a>
<a href="#run" title="Run or stop" aria-label="Run or stop" style="left:9.895833333333334%;top:0%;width:3.6458333333333335%;height:5%"></a>
<a href="#settings" title="Global Settings" aria-label="Global Settings" style="left:13.541666666666668%;top:0%;width:2.916666666666667%;height:5%"></a>
<a href="#mute" title="Mute" aria-label="Mute" style="left:16.822916666666668%;top:0%;width:5.833333333333334%;height:5%"></a>
<a href="#io" title="I/O Control" aria-label="I/O Control" style="left:23.229166666666668%;top:0%;width:7.96875%;height:5%"></a>
<a href="#average" title="Averaging" aria-label="Averaging" style="left:31.25%;top:0%;width:6.979166666666667%;height:5%"></a>
<a href="#generators" title="Generators" aria-label="Generators" style="left:38.28125%;top:0%;width:9.479166666666668%;height:5%"></a>
<a href="#sidebar" title="Sidebar" aria-label="Sidebar" style="left:0.78125%;top:6.018518518518518%;width:15.208333333333334%;height:86.1111111111111%"></a>
<a href="#tiles" title="Measurement tiles" aria-label="Measurement tiles" style="left:17.395833333333336%;top:7.592592592592592%;width:27.34375%;height:6.944444444444444%"></a>
<a href="#graphs" title="Graph area" aria-label="Graph area" style="left:17.083333333333336%;top:15.185185185185183%;width:81.51041666666667%;height:76.1111111111111%"></a>
<a href="#status" title="Status bar" aria-label="Status bar" style="left:0%;top:92.96296296296296%;width:100%;height:7.037037037037036%"></a>
</div>

Select an area in the picture to jump to its description, or [open the full-size screenshot](assets/quant-window.png).

### Menu and toolbar

<div class="q-row" id="menu" markdown>
<span class="q-zoom" aria-hidden="true" style="width:74px;aspect-ratio:49/46;background-size:3918.3673469387754% auto;background-position:0.16034206306787813% 0.19342359767891681%"></span>
<div markdown>

**Main menu**

Select the three lines in the upper left to reveal **File** and **Help**. Use **File** to save or load a setup. **Help** includes system tests, the log window and **About**.

[Save and reload a workspace →](guide/menu.md)

</div>
</div>

<div class="q-row" id="tests" markdown>
<span class="q-zoom" aria-hidden="true" style="width:69px;aspect-ratio:46/46;background-size:4173.913043478261% auto;background-position:4.855923159018143% 0.19342359767891681%"></span>
<div markdown>

**Run Automated Tests**

The running figure opens the automated test window. Use it when you want to run a test procedure. To watch a live signal instead, use the triangle.

[Prepare a repeatable test →](guide/tests.md)

</div>
</div>

<div class="q-row" id="quick" markdown>
<span class="q-zoom" aria-hidden="true" style="width:69px;aspect-ratio:46/46;background-size:4173.913043478261% auto;background-position:7.577374599786553% 0.19342359767891681%"></span>
<div markdown>

**Quick Setup**

The lightning bolt opens a list of measurement setups. Pick a starting configuration for the task, then adjust the individual settings as needed.

[Choose a starting configuration →](guide/quick.md)

</div>
</div>

<div class="q-row" id="run" markdown>
<span class="q-zoom" aria-hidden="true" style="width:90px;aspect-ratio:60/46;background-size:3200% auto;background-position:10.483870967741936% 0.19342359767891681%"></span>
<div markdown>

**Run or stop acquisition**

Select the triangle to start acquiring data. Select the same control again to stop. The arrow beside it lets you choose **Normal Acq** or **Triggered Acq**.

[Choose an acquisition mode →](guide/run.md)

</div>
</div>

<div class="q-row" id="settings" markdown>
<span class="q-zoom" aria-hidden="true" style="width:69px;aspect-ratio:46/46;background-size:4173.913043478261% auto;background-position:13.713980789754535% 0.19342359767891681%"></span>
<div markdown>

**Global Settings**

The gear on the top bar sets application-wide defaults, including [reference levels](measurements/dbr.md). The gear inside a graph changes that graph.

[Find an application-wide setting →](guide/settings.md)

</div>
</div>

<div class="q-row" id="mute" markdown>
<span class="q-zoom" aria-hidden="true" style="width:117px;aspect-ratio:78/46;background-size:2461.5384615384614% auto;background-position:18.458197611292075% 0.19342359767891681%"></span>
<div markdown>

**Mute generated audio**

**MUTE** silences analog, digital and PC audio outputs while retaining the generator settings. Acquisition can continue with zero output. Select **MUTE** again to restore the previous output levels.

[Measure with the output muted →](guide/mute.md)

</div>
</div>

### I/O, averaging and generators

Each flyout shows a summary even when closed. Select its name or arrow to change the settings.

<div class="q-row" id="io" markdown>
<span class="q-zoom" aria-hidden="true" style="width:184px;aspect-ratio:139/46;background-size:1381.294964028777% auto;background-position:25.49129702414374% 0.19342359767891681%"></span>
<div markdown>

**I/O Control**

**FSI** is the full-scale input range. Here, the range is **0 dBV** and autoranging is set to **Opt THD**. Choose **Opt THD+N** to account for noise as well as distortion. Selecting a fixed range under **Manual** turns autoranging off. For this QA403 loopback, **Input** and **Output** are both set to **Unbalanced**.

[Choose the input range →](guide/io.md)

</div>
</div>

<div class="q-row" id="average" markdown>
<span class="q-zoom" aria-hidden="true" style="width:152px;aspect-ratio:113/46;background-size:1699.1150442477876% auto;background-position:33.81294964028777% 0.19342359767891681%"></span>
<div markdown>

**Averaging**

**TD** averages aligned waveforms before the FFT in bursted mode. **FD** averages successive spectra. Both are off here. You can override the global settings for an individual trace.

[Choose where to average →](guide/average.md)

</div>
</div>

<div class="q-row" id="generators" markdown>
<span class="q-zoom" aria-hidden="true" style="width:205px;aspect-ratio:166/46;background-size:1156.6265060240964% auto;background-position:42.47434435575827% 0.19342359767891681%"></span>
<div markdown>

**Generators**

The example uses a **1 kHz sine wave at −30 dBV**. Open the flyout to choose sine, multitone, noise or chirp, adjust the active waveform and route it to an output.

[Choose and route a test signal →](guide/generators.md)

</div>
</div>

### Left sidebar { #sidebar }

<div class="q-row" id="sidebar-status" markdown>
<span class="q-zoom" aria-hidden="true" style="width:213px;aspect-ratio:237/163;background-size:810.126582278481% auto;background-position:2.4955436720142603% 25.627044711014175%"></span>
<div markdown>

**Status**

Read the active buffer size, input range, input and output paths, acquisition mode, sample rates and FFT window here. In this example, both paths use unbalanced analyzer connections at 48 kHz.

[Check the active configuration →](guide/sidebar-status.md)

</div>
</div>

<div class="q-row" id="layout" markdown>
<span class="q-zoom" aria-hidden="true" style="width:210px;aspect-ratio:221/110;background-size:868.7782805429864% auto;background-position:2.766333137139494% 49.07216494845361%"></span>
<div markdown>

**Graph Layout**

Choose a diagram to arrange the graph panes. The blue selection matches this screenshot, with two graphs across the top and one wide graph below.

[Arrange the graph panes →](guide/layout.md)

</div>
</div>

<div class="q-row" id="pool" markdown>
<span class="q-zoom" aria-hidden="true" style="width:214px;aspect-ratio:241/88;background-size:796.6804979253112% auto;background-position:2.3823704586063132% 66.33064516129032%"></span>
<div markdown>

**Trace Pool**

This is where you find the sources available to your graphs. **QA403_1** identifies the analyzer in this session. Use the gear beside a source to inspect its settings.

[Identify the source behind a reading →](guide/pool.md)

</div>
</div>

### Measurement tiles { #tiles }

<span class="q-zoom" aria-hidden="true" style="width:640px;aspect-ratio:530/81;background-size:362.2641509433962% auto;background-position:23.81294964028777% 7.907907907907908%"></span>

Tiles put numerical results above a graph. Here, **FSI** and **Buffer Size** describe the setup. **L RMS (Time)** reads −30.00 [dBV](measurements/dbv.md), matching the generator level. The source label below the value identifies the signal being measured.

[Add a reading to a graph →](guide/tiles.md)

### Graphs { #graphs }

<div class="q-row" id="time" markdown>
<span class="q-zoom" aria-hidden="true" style="width:185px;aspect-ratio:255/256;background-size:752.9411764705883% auto;background-position:23.543543543543542% 26.09223300970874%"></span>
<div markdown>

**Time Domain · upper left**

Read voltage vertically and time horizontally. The example spans 10 ms and shows ten cycles of a 1 kHz sine wave. Use this view to check the shape of a waveform.

[Read a waveform →](guide/time.md)

</div>
</div>

<div class="q-row" id="harmonics" markdown>
<span class="q-zoom" aria-hidden="true" style="width:185px;aspect-ratio:325/339;background-size:590.7692307692307% auto;background-position:73.47962382445141% 20.3778677462888%"></span>
<div markdown>

**Harmonic Levels · upper right**

The first bar is the fundamental. The remaining bars show harmonics relative to it in dBc. The third harmonic is 113.8 dB below the fundamental.

[Compare harmonics with the fundamental →](guide/harmonics.md)

</div>
</div>

<div class="q-row" id="spectrum" markdown>
<span class="q-zoom" aria-hidden="true" style="width:164px;aspect-ratio:236/292;background-size:813.5593220338983% auto;background-position:64.4893111638955% 85.40609137055837%"></span>
<div markdown>

**Left Channel Spectrum · bottom**

Read frequency from left to right. The tall peak at 1 kHz is the test tone. The **THD** and **THD+N** tiles above the plot summarize distortion alone and distortion plus noise.

[Locate tones and noise →](guide/spectrum.md)

</div>
</div>

[Explore the graph controls](guide/graphs.md) or learn about [visualizers](guide/visualizers.md) and [transfer functions](guide/transfer.md).

Use **FRZ** at the lower left of a graph to freeze its display while you inspect a result.

### Status bar { #status }

<span class="q-zoom" aria-hidden="true" style="width:605px;aspect-ratio:556/65;background-size:345.32374100719426% auto;background-position:0.8797653958944281% 99.3103448275862%"></span>

Check the lower left for acquisition state and REST service status. **Idle** means Quant is waiting. The middle of the bar reports calibration, CPU and memory usage, and USB voltage and current.

<span class="q-zoom" aria-hidden="true" style="width:532px;aspect-ratio:434/65;background-size:442.3963133640553% auto;background-position:98.92328398384926% 99.3103448275862%"></span>

The indicators on the right show connection and audio activity. Check the **PC**, **Analyzer** and **Monitor** rows to see which paths are active.

[Check acquisition and connection activity →](guide/status.md)
