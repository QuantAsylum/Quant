# Amp · Gain and Distortion versus Amplitude

Find the input level where gain starts to fall or distortion rises. Quant holds frequency constant and steps the generator amplitude. This separates level-dependent behavior from changes in frequency response.

## Set up the test

1. Check the [Amp setup](overview.md) and select the running figure in the main window.
2. Choose **Amp** and double-click **Gain and Distortion versus Amplitude**.
3. Choose **Test Frequency**, then **Start Level**, **Stop Level** and **Increment**. Select **Plot Gain**, **Plot THD**, **Plot THD+N** or the individual second and third harmonic plots. Use smaller increments around a suspected transition.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Look for a downward bend in gain as input increases. Compare that point with the rise in THD. If THD+N is higher than THD at low levels, noise may dominate. Check for analyzer overload before attributing a sudden change to the device.

[Find the input overload point](../../recipes/input-overload.md) walks through a measured sweep and shows where to place the THD cursor.

[Browse Amp tests](tests.md) · [Run options](../overview.md#run-options)
