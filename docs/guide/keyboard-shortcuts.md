# Keyboard Shortcuts

Use these shortcuts in Quant’s main window.

| Shortcut | Action |
| --- | --- |
| <kbd>Space</kbd> | [Start or stop acquisition](run.md) using the selected acquisition mode. |
| <kbd>Ctrl</kbd> + <kbd>Space</kbd> | Run [one acquisition cycle](run.md#single-cycle) in **Bursted** mode. Stop any running acquisition first. |
| <kbd>C</kbd> | Open [Capture Graphs](#capture-graphs). Choose which rows of graphs to copy to the clipboard. |
| <kbd>F3</kbd> | Reopen the [last automated test](tests.md#last-test) with its previous options. You can review the settings before running it. If the test is unavailable or you haven’t run one yet, Quant opens the [test browser](../automated-tests/overview.md). |

## Take a single measurement

With acquisition stopped and **Bursted** selected, hold <kbd>Ctrl</kbd>, press <kbd>Space</kbd>, then release both keys. Quant runs one cycle and stops. Change a test condition and repeat the shortcut to update the graphs when you’re ready.

Quant acts when you release <kbd>Space</kbd>. Holding it down won’t trigger extra cycles.

## Capture Graphs { #capture-graphs }

Press <kbd>C</kbd> in the main window to copy one or more rows of graphs as a single image. The capture includes the graph area and leaves out the main toolbar, sidebar and status bar.

![Capture Graphs dialog with Top row, SVG and Dark background selected](../assets/graphs/capture-graphs.png)

### Graphs

Choose how many rows to include, starting at the top of the [graph layout](layout.md). Quant offers up to three rows, depending on the current layout.

| Option | What gets copied |
| --- | --- |
| **Top row** | Every graph in the first row. In the [home page example](../index.md#graphs), this includes Time Domain and Harmonic Levels side by side. |
| **Top 2 rows** | The first two rows. In the same example, this also includes the wide spectrum below them. |
| **Top 3 rows** | The first three rows in a layout with at least three rows. |

To copy just one graph, right-click its plot and choose [Copy as PNG or Copy as SVG](graphs.md#inspect-a-trace).

### Format

- **PNG** copies a bitmap of the selected area. Choose it for email, chat or an application that accepts pasted images.
- **SVG** copies scalable artwork. Choose it when you want to enlarge a graph in a report without blurring lines and labels. Quant tries to place SVG on the Windows clipboard and falls back to SVG text if that fails. If pasting produces text, try **PNG**.

### Theme

- **Dark background** works well on dark slides or screens.
- **Light background** works well on a white document page or a printed report.

Quant temporarily switches to the selected theme while rendering the capture, then restores your application theme.

Select **Copy** to put the result on the clipboard and remember your choices for next time. Paste it into the destination application. **Cancel** closes the dialog without changing the clipboard or saving the new choices.

## If a shortcut doesn’t respond

While a text field, numeric field or drop-down list has focus, Quant leaves <kbd>Space</kbd>, <kbd>Ctrl</kbd> + <kbd>Space</kbd> and <kbd>C</kbd> available to that control. Click inside a graph and try again. This also helps if <kbd>C</kbd> doesn’t respond while the Run button has focus.
