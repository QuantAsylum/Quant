# Run Automated Tests

<span class="q-zoom" aria-hidden="true" style="width:69px;aspect-ratio:46/46;background-size:4173.913043478261% auto;background-position:4.855923159018143% 0.19342359767891681%"></span>

Select the running figure to [browse the test groups](../automated-tests/overview.md). Choose a group and double-click a test to open its settings. For a worked example, see [Misc → Path Delay](../automated-tests/misc/path-delay.md).

## Reopen the last test { #last-test }

Press <kbd>F3</kbd> in the main window to reopen the last test you ran with its previous options. Quant waits for you to start the test. If there’s no previous test or it’s no longer available, the test browser opens instead.

[All keyboard shortcuts →](keyboard-shortcuts.md)

## Choose a starting point

- **Use Current Values** brings the current measurement setup into the test editor. Use it after checking a signal manually.
- **Default** resets the selected test's settings and run options.
- **Load** opens a saved `.quantAT` preset.

## Review the run

Check the channels, output levels and estimated duration. If the test offers **Restore acquisition and measurement settings**, enable it to return to the previous acquisition, measurement and routing settings after the run.

Use **Save** to keep the preset. Select **Apply** when ready for Quant to validate the settings and prepare the test. If validation fails, read the message in the estimate area.

## View the results

Use [Result Series](results.md) to see the output of an automated test. For example, a level sweep can show how distortion changes as the generator level increases.

---

[← Back to Run Automated Tests on the home page](../index.md#tests)
