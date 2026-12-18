# Debug · Input Range THD/THD+N vs Level

Compare distortion across supported input ranges. Quant selects each supported full-scale input range and measures THD and THD+N as the generator level changes.

## Set up the test

1. Check the [Debug setup](overview.md) and select the running figure in the main window.
2. Choose **Debug** and double-click **Input Range THD/THD+N vs Level**.
3. Choose the start and stop levels, increment and frequency span. Check the level above FSI limit and choose the target graph and channels.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Compare ranges at the same measured input level. A crossover between two THD+N curves can indicate where changing range reduces the combined contribution of distortion and noise.

[Browse Debug tests](tests.md) · [Run options](../overview.md#run-options)
