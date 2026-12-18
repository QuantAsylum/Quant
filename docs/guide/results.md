# Result Series

**Result Series** displays the output of [Automated Tests](../automated-tests/overview.md). Each point on the graph pairs a test setting with the result measured at that step. For example, a level sweep plots the generator level on the horizontal axis and the measured distortion on the vertical axis.

![Illustrative THD versus output level sweep](../assets/graphs/results.svg)

## Read a level sweep

In this illustration the test holds frequency constant and increases output level. The horizontal axis is **dBV**. The vertical axis is **THD in dB**. More negative values mean less distortion.

Start at the right and follow the curve toward lower levels. The steep rise at the high end tells you where to repeat the test with smaller level increments. Check the analyzer input range before attributing the increase to the device.

## Compare with a spectrum

A [spectrum](spectrum.md) shows the components present in one capture. This result series shows how a single reading changes across many captures. Inspect the spectrum at a point of interest to see which harmonics contributed.

Use the graph menu’s **Export Series…** to keep the data for later analysis. Use **Copy as PNG** or **Copy as SVG** when you only need the picture.

[← Choose another graph](graphs.md#pick-a-view)
