# Automated Tests

Select the **running figure** on the main toolbar to open the test browser. Choose a group on the left, then select a test in the middle. The graph on the right previews a typical result. Double-click the test name to open its settings.

![Automated Tests browser showing Amp, Frequency Response, its representative graph and both restore options](assets/browser.png)

**Want to repeat a test?** Press <kbd>F3</kbd> in the main window to reopen the last test you ran with its previous options. If Quant has no previous test available, F3 opens the browser shown above. You can review the settings before starting a run.

## Choose a group

| Group | What are you measuring? | Guides |
| --- | --- | --- |
| [Amp](amp/overview.md) | Amplifiers and filters | [2 tests](amp/tests.md) |
| [Dac](dac/overview.md) | Digital-to-analog converters | [1 test](dac/tests.md) |
| [Misc](misc/overview.md) | Delay, reverb and compression | [3 tests](misc/tests.md) |
| [Pwr](pwr/overview.md) | Power amplifier measurements | [2 tests](pwr/tests.md) |
| [Spkr](spkr/overview.md) | Loudspeaker measurements | [Related guides](spkr/tests.md) |
| [Debug](debug/overview.md) | Analyzer characterization (debug builds only) | [2 tests](debug/tests.md) |

For example, choose **Amp** to find a filter’s corner frequency, **Pwr** to evaluate an amplifier at a target power, or [Misc → Path Delay](misc/path-delay.md) to measure a delay pedal’s repeat interval and feedback.

## Run Options

Choose what Quant should restore after the test finishes, is cancelled or fails. The two checkboxes work independently.

- **Restore Generator Settings After Run** returns the generator to its pre-test settings.
- **Restore Acquisition, Measurement and Routing After Run** returns the acquisition, measurement and signal routing settings to their pre-test values.

Enable both when you want to resume a manual measurement after the test. See [Run Automated Tests](../guide/tests.md) for current settings, defaults and saved presets.

## Find the results

A sweep can plot each measured point as a [Result Series](../guide/results.md). Path Delay produces a [table and graphs](misc/path-delay.md#match-the-graphs-to-the-table) from one capture. If a result is missing, check the target graph and the number of visible panes in [Graph Layout](../guide/layout.md).
