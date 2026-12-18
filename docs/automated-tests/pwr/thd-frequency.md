# Pwr · Power THD vs Frequency

Compare THD or THD+N with actual power across frequency. Quant uses a single gain probe to set drive for the requested output power. It measures distortion and reports power error as frequency changes.

## Set up the test

1. Check the [Pwr setup](overview.md) and select the running figure in the main window.
2. Choose **Pwr** and double-click **Power THD vs Frequency**.
3. Check the load and target power, choose THD or THD+N and set the sweep range. Use matching settings for a comparison with [Power Frequency Response](frequency-response.md).
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Check the power error wherever distortion changes sharply. A point below the target power represents a lighter operating condition. Compare points at similar measured powers before drawing conclusions about frequency dependence.

[Browse Pwr tests](tests.md) · [Run options](../overview.md#run-options)
