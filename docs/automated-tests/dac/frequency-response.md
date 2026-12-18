# Dac · Frequency Response

Measure analog output voltage versus frequency for a digital stimulus. Quant sends stepped sine tones to the selected PC DAC at 48 kS/s. The analyzer records the analog output at 48 or 96 kS/s.

## Set up the test

1. Check the [Dac setup](overview.md) and select the running figure in the main window.
2. Choose **Dac** and double-click **Frequency Response**.
3. Select the PC DAC and confirm the analyzer sample rate. Choose the frequency range and spacing, then set the sweep levels in dBFS. Start with one low level and check the channel routing before comparing levels.
4. Review the settings and estimated run time, then select **Apply**. Use <kbd>F3</kbd> to reopen the test after the run.

## Interpret the result

Read the output in calibrated voltage units. For example, −20 dBFS describes the digital stimulus. An output of −14 dBV at that setting is about 200 mV RMS. Compare frequencies at the same digital level and volume setting.

[Browse Dac tests](tests.md) · [Run options](../overview.md#run-options)
