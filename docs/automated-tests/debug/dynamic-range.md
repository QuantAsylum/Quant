# Debug · Input Dynamic Range vs FSI

Compare clipping threshold and grounded-input noise across ranges. Quant fixes each input range in turn, steps the level near full scale to find clipping and measures the noise floor with the input grounded.

## Set up the test

1. Check the [Debug setup](overview.md) and select the running figure in the main window.
2. Choose **Debug** and double-click **Input Dynamic Range vs FSI**.
3. Check **Frequency**, **Start Below FSI**, **Stop Above FSI** and **Increment**. The **THD Jump** setting controls how the test identifies a change in distortion near clipping.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Compare the clipping level with the noise floor for the same range. Their separation in dB describes the usable dynamic range under the test conditions. A smaller increment gives finer detail near the transition.

[Browse Debug tests](tests.md) · [Run options](../overview.md#run-options)
