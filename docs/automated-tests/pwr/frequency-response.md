# Pwr · Power Frequency Response

Measure gain across frequency at a drive chosen from a target power. Quant probes gain near 1 kHz and calculates the generator amplitude needed to approach the requested power. It then sweeps frequency at that fixed amplitude.

## Set up the test

1. Check the [Pwr setup](overview.md) and select the running figure in the main window.
2. Choose **Pwr** and double-click **Power Frequency Response**.
3. Check the target power and load resistance. Choose a frequency span and step spacing that resolve the region of interest. Verify the probe result before interpreting the sweep.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Read gain relative to the midband. A 3 dB drop in gain at fixed drive means about half the output power into the same resistance. Compare with [Power THD vs Frequency](thd-frequency.md) to see how distortion changes.

[Browse Pwr tests](tests.md) · [Run options](../overview.md#run-options)
