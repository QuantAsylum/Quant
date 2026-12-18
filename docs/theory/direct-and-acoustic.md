# Direct and acoustic measurements

**What feeds the analyzer input?** A cable from the device’s electrical output gives you a direct measurement. A microphone picks up sound at a particular position and gives you an acoustic measurement. Both can show a long delay or a reverberant tail.

## Direct measurements

![Analyzer output connected through a device to the analyzer input](../assets/theory/direct-path.svg)

In a wired measurement the analyzer reads the voltage at the device output. The [Quick Start loopback](../quick-start.md) is the simplest case. Replace the cable with a filter and you can measure how the filter changes amplitude and phase.

For example, to measure a filter’s gain, record the signal entering the filter on the right channel and its output on the left. Choose [Right Chan](../guide/transfer.md#right-chan) as the reference. This compares the two voltages at each frequency. Start with the measured phase intact so you can see the filter’s own phase shift.

## Acoustic measurements

![Analyzer output through an amplifier and speaker, across the room to a microphone and preamp, then back to the analyzer input](../assets/theory/acoustic-path.svg)

The microphone converts sound pressure into voltage. The measurement includes the loudspeaker, the path through the air, reflections and the microphone’s own response. To report sound pressure level in **dB SPL**, enter the microphone sensitivity in [Global Settings](../guide/settings.md) and account for preamp gain once. Without that calibration, you can still compare relative levels with the same setup.

Move the microphone one meter farther from the speaker and the direct sound arrives about 2.9 ms later at room temperature. Reflections can also change the shape of the frequency response. Keep the microphone in the same place when comparing two speaker settings.

## Direct measurement of DSP reverb { #dsp-reverb }

For a worked example, see [Arena reverb in stereo](../automated-tests/misc/rt60-etc.md#arena) in the RT60 and ETC automated test.

Suppose you want to check the **Hall** preset on a digital effects processor. Connect its line output directly to the analyzer. The DSP generates the early reflections and the decaying tail electronically. You can measure both with the loudspeaker switched off.

1. **Establish a baseline.** Capture the processor in bypass, then enable the preset. Keep the input level and routing the same. Bypass can use a different signal path, so compare the timing of the two captures.
2. **Isolate the effect.** If the processor offers a wet/dry mix, select fully wet to hear or measure the reverb alone. A strong dry signal can dominate the first peak. Leave enough recording time after the sweep for the tail to decay.
3. **Inspect the decay.** With a compatible [Generated Chirp](../guide/transfer.md#generated-chirp) capture, use [IR](../guide/transfer.md#ir) to locate the onset, [ETC](../guide/transfer.md#etc) to inspect early reflections and [RT60](../guide/transfer.md#rt60) to estimate the decay time. Avoid cutting the tail short when measuring decay.

If the result is **1.8 s**, that describes the decay produced by the preset. Play the same effect through a speaker and record it with a microphone, and the result includes the listening room as well. To measure the room itself, bypass the reverb.

## Choose what to preserve

| Measurement goal | Timing and windowing |
| --- | --- |
| Analog filter response | Preserve the measured phase and capture the filter’s full decay. |
| DSP latency or reverb pre-delay | Keep a timing reference. The centered IR peak alone cannot tell you the input-to-output delay. |
| Loudspeaker response | Consider compensating for travel time. A window can isolate the direct sound if it ends before the first unwanted reflection. |
| Room or simulated reverb decay | Keep the late reflections. The tail contains the information needed to estimate decay time. |

See [Phase and delay](phase-and-delay.md) for the effect of changing the timing reference and [Impulse response and windowing](impulse-response.md) for a worked reflection example.
