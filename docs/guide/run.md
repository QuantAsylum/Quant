# Run and stop

<span class="q-zoom" aria-hidden="true" style="width:90px;aspect-ratio:60/46;background-size:3200% auto;background-position:10.483870967741936% 0.19342359767891681%"></span>

The triangle starts acquisition. Use the arrow beside it to select the mode first. You can also press <kbd>Space</kbd> to start or stop acquisition.

![Acquisition options with Normal Acq selected](../assets/flyouts/run.png)

The dot marks the selected mode. The arrow opens the menu without starting a capture. Stop acquisition before changing a locked selection. **Triggered Acq** requires hardware that supports triggering.

This menu chooses how acquisition starts. The separate **Bursted** and **Continuous** settings in [Acq Settings](settings.md#acq-settings) control how the stimulus plays.

## Normal Acq

Use this mode to follow a signal as it changes. Select the triangle, watch the graphs update, then select the same control again to stop. Check the [status bar](status.md) for the acquisition state.

## Triggered Acq

Use this mode to capture an event, such as the start of a tone. Monitor the input, set the threshold in dBFS and arm the trigger. Watch the indicated trigger channel and capture time.

If Quant is waiting for the level to fall, the input is already above the threshold. Check the channel and threshold against the monitored signal.

## Keep one result on screen { #single-cycle }

To take a single measurement, use [Ctrl + Space](keyboard-shortcuts.md) while acquisition is stopped in **Bursted** mode. Quant runs one cycle when you release the space bar.

Use **FRZ** on a [graph](graphs.md) to hold its display. Use [MUTE](mute.md) to silence generated audio while continuing to measure.

---

[← Back to Run and stop on the home page](../index.md#run)
