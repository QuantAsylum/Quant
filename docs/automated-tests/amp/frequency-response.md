# Amp · Frequency Response

Find bandwidth, passband variation and filter corners. Quant steps the sine frequency, finds the measured peak and records RMS voltage around it. Each drive level produces a separate sweep.

## Set up the test

1. Check the [Amp setup](overview.md) and select the running figure in the main window.
2. Choose **Amp** and double-click **Frequency Response**.
3. Set **Start Frequency** and **Stop Frequency**. Choose **Points Per Octave** for proportional spacing across a wide band, or **Hz Per Step** for equal frequency steps. Set **Start Level** and **Stop Level** equal for one sweep. Use **Increment** to compare several levels.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Choose a point in the flat passband as your reference. If the output reads −10 dBV there, look for −13 dBV to find a 3 dB corner. A change in curve shape at higher drive can indicate level-dependent behavior. For phase as well as magnitude, see [Transfer Function](../../guide/transfer.md).

[Browse Amp tests](tests.md) · [Run options](../overview.md#run-options)
