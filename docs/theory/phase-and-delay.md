# Phase and delay

**Which part of the delay do you want to measure?** A filter, a digital processor and the distance between a speaker and a microphone can all shift the phase you see. A timing estimate alone cannot tell you how much of that shift belongs to each one.

## How a timing correction changes the phase plot

We measured a 3.3 kΩ resistor and 33 nF capacitor wired as a low-pass filter. A QA403 captured the filter output on the left and the input reference on the right at 48 kHz. The gain fell 3 dB below the passband near **1.45 kHz**, where the measured phase was about **−45°**. Both agree closely with the expected response.

![Measured RC phase falls toward minus 90 degrees. Advancing the same data by one sample causes the curve to turn upward and cross zero near 11 kHz.](../assets/graphs/rc-phase.svg)

The solid curve comes from the simultaneous channel measurements. The dashed curve shows the calculated effect of advancing the phase by one sample period (20.833 µs). Both curves have identical gain.

At 48 kHz, one sample lasts 20.833 µs. Removing that time advances phase by **360° × frequency in Hz × delay in seconds**. At higher frequencies the same time shift accounts for a larger fraction of a cycle.

| Frequency | Measured phase | Phase advance for 20.833 µs | Result |
| --- | ---: | ---: | ---: |
| 3.464 kHz | −67.36° | +25.98° | −41.38° |
| 10 kHz | −81.74° | +75.00° | −6.74° |

The filter itself shifts the peak of the impulse response. Treating that shift as a separate travel time makes the corrected curve turn upward. To characterize this circuit, preserve the measured timing.

[Build and measure this RC filter](../recipes/rc-low-pass.md) with a QA403.

## When to remove delay

**Analog electronics.** For a filter or amplifier, start with the full input-to-output phase. A direct loopback measurement can help identify any delay contributed by the test setup.

**Digital signal processing.** A processor with 2 ms of fixed latency adds 20 full rotations of phase lag at 10 kHz. Removing a known 2 ms makes the filter response easier to inspect. Keep the latency when comparing signal paths for synchronization.

**Acoustics.** Sound takes about 2.9 ms to travel one meter through air at room temperature. Removing travel time can make a single loudspeaker’s phase easier to interpret. When aligning a woofer and tweeter, keep the microphone fixed and use a common timing reference. Removing each driver’s delay independently can hide the arrival-time difference you need to measure.

[Choose the phase timing settings for a transfer function →](../guide/transfer.md#phase-timing)
