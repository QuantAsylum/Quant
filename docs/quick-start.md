# Quick Start

Choose your analyzer and wiring to make your first loopback measurement. This is a [direct electrical measurement](theory/direct-and-acoustic.md).

=== "QA403"

    Send a 1 kHz sine wave out of your QA403 and measure it on the way back in. This is a **loopback** test. You’ll check both channels without connecting an amplifier or speakers.

    !!! tip "What to look for"
        With the generator set to **−20 dBV**, each channel should read close to **−20 dBV (100 mV RMS)**. If you have a spectrum open, look for a peak at **1 kHz**.

    ## 1. Connect the QA403

    Connect the QA403 to your computer over USB. Open Quant and look for the analyzer in [Trace Pool](guide/pool.md). Stop acquisition before wiring. Disconnect any other equipment from the analyzer’s analog inputs and outputs.

    === "Balanced"

        ![QA403 balanced loopback with four BNC cables. Each left and right output connects to the input of the same channel and polarity.](assets/qa403-balanced.svg)

        Use four BNC-to-BNC cables. Follow the **red** arcs across the top row and the **blue** arcs across the bottom row. No shorting blocks are needed.

        | Channel | Top row | Bottom row |
        | --- | --- | --- |
        | Left | L+ OUT → L+ IN | L− OUT → L− IN |
        | Right | R+ OUT → R+ IN | R− OUT → R− IN |

        In **I/O Control**, set **Input** and **Output** to **Balanced**.

    === "Unbalanced"

        ![QA403 single-ended loopback with L+ and R+ connected to their matching inputs and shorting blocks on both negative inputs.](assets/qa403-single-ended.svg)

        Connect **L+ OUT → L+ IN** and **R+ OUT → R+ IN**. Fit BNC shorting blocks to **L− IN** and **R− IN**. Leave both negative outputs open.

        In **I/O Control**, set **Input** and **Output** to **Unbalanced**.

    ## 2. Set the range and tone

    1. Check that the sidebar **Status** panel shows the analyzer for both input and output. If it shows PC audio, check **Global Settings → Routing**.
    2. Open [I/O Control](guide/io.md). Confirm the connection settings match the diagram you chose. Under **Manual**, select **0 dBV** for full-scale input (FSI).
    3. Open [Generators](guide/generators.md) and select **Sine**. Open the active generator settings and set the first tone to **1000 Hz** at **−20 dBV**. Turn off any additional tones and select **Apply**.
    4. Check **DAC Routing** to make sure the sine feeds both left and right analyzer outputs. Leave **Averaging** off for this test.

    ## 3. Show both readings

    If your graph already shows **L RMS (Time)** and **R RMS (Time)**, skip to the next step.

    Use a **Time Domain** graph for this step. If you only see a spectrum, select the gear inside a graph, set **Domain** to **Time Domain (TD)** and select **Apply**.

    1. Select **+** at the upper right of that graph to open **Add Measurements**.
    2. On the **Time** tab, select **RMS (Time)** for both **L** and **R**.
    3. Select **Apply**. Look for the two [measurement tiles](guide/tiles.md) above the plot.

    ## 4. Run and check the result

    Make sure **MUTE** is off. Use the arrow beside the triangle to choose **Normal Acq**, then press the triangle to start.

    | Check | Expected result |
    | --- | --- |
    | Left and right RMS | Both close to −20 dBV, or 0.100 V RMS |
    | Time Domain, if displayed | A smooth sine wave with one cycle every 1 ms |
    | Spectrum, if displayed | A dominant peak at 1 kHz |

    **Try a level change.** Lower the generator to **−26 dBV**. Both readings should drop by about 6 dB, to roughly **50 mV RMS**. The frequency should stay at 1 kHz. Press the Run/Stop control again to finish.

    ## If the result looks different

    - **Both channels are quiet.** Check MUTE, the generator routing and the acquisition state. If the graph shows **FRZ** as active, release it.
    - **Only one channel responds.** Check that channel’s cables and verify that its RMS tile uses the correct analyzer input.
    - **The level is about 6 dB off.** Compare the wiring with the selected output mode. Balanced voltage is measured across both legs. A single leg carries half that voltage.
    - **A tile stays at 0 dBV.** Check its name. **FSI** reports the selected range. **RMS (Time)** reports the measured voltage.

    Next, [measure an RC low-pass filter](recipes/rc-low-pass.md), explore the [Quant window](index.md#app-overview) or learn how to [convert dBV to volts](measurements/dbv.md).

=== "QA404"

    === "Balanced"

        <!-- QA404 balanced walkthrough -->

    === "Unbalanced"

        <!-- QA404 unbalanced walkthrough -->
