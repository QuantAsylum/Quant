# Impulse response and windowing

A microphone picks up a loudspeaker twice. The direct sound arrives first. A quieter copy arrives 5 ms later after reflecting off a wall. **What does that second arrival do to the frequency response?** The three plots below follow the same simulated signal from the time domain to the frequency domain.

## 1. Find the two arrivals

An impulse response (IR) describes how a system responds to a very short pulse. A chirp lets you recover that information by sweeping through frequencies. In a process called **deconvolution**, the analyzer uses the known sweep or a recorded reference to separate the excitation from the system’s response.

![Two simulated impulses at 0 and 5 ms with amplitudes 1 and 0.5.](../assets/graphs/ir-arrivals.svg)

The horizontal axis gives time relative to the strongest peak. The vertical axis gives signed amplitude. In this idealized example, the direct pulse has amplitude 1 and the reflection has amplitude 0.5 with the same polarity. At 48 kHz the two peaks are 240 sample periods apart.

Real loudspeakers produce wider pulses and can ring. The strongest peak might even be a later arrival. Check the shape and timing of the earlier pulses before deciding which one is the direct sound.

## 2. Put a window over the response

A window assigns a weight to each point in time. Multiply each impulse response sample by the weight at the same instant. A weight of 1 keeps the full amplitude, 0.5 halves it and 0 excludes it. Tapered edges reduce the abrupt change that would occur if you cut through a nonzero signal.

![A tapered window has weight 1 at the direct pulse and reaches zero at 4 ms, before the reflection at 5 ms.](../assets/graphs/ir-window.svg)

The reflection is still visible because this plot shows the **original IR with the window superimposed**. The window reaches zero at 4 ms. After multiplication the direct pulse keeps its original value and the reflection contributes nothing.

The 4 ms cutoff is illustrative. Quant’s [IR + Window view](../guide/transfer.md#ir-window) shows the window associated with the response or a display overlay. The next plot uses a separate calculation to show the effect of applying the illustrated window.

## 3. Compare the frequency responses

We take the Fourier transform of the original IR, then repeat the calculation with the windowed IR. Both curves use the direct pulse alone as the 0 dB reference.

![The full response has dips at 100, 300, 500, 700 and 900 Hz. The windowed direct pulse has a flat response at 0 dB.](../assets/graphs/ir-frequency.svg)

- **At 100 Hz**, one cycle lasts 10 ms. The reflection arrives half a cycle late, so the two signals oppose each other. Their combined amplitude is 1 − 0.5 = 0.5, about **−6 dB**.
- **At 200 Hz**, one cycle lasts 5 ms. The reflection arrives a whole cycle late, so the amplitudes add to 1.5, about **+3.5 dB**.

The alternating peaks and dips are called **comb filtering**. Their spacing is the reciprocal of the arrival interval. Here, 1 / 0.005 s gives **200 Hz** between successive dips. A longer delay puts the dips closer together.

The windowed result is flat because our model uses an ideal direct pulse. A real loudspeaker retains its own frequency response after a reflection is excluded.

## How much time should you keep?

A shorter window can isolate an early arrival, but it also cuts off part of the system’s response. As a rule of thumb, a duration of T seconds gives frequency detail on the order of 1/T Hz. The exact resolution depends on the window shape. In 4 ms, a 1 kHz tone completes four cycles and a 100 Hz tone completes only 0.4 cycle. Treat low-frequency detail from such a short record cautiously.

| Measurement | What to keep |
| --- | --- |
| Analog filter | Retain the circuit’s own decay and ringing. Cutting them short can change the apparent bandwidth. |
| Loudspeaker direct sound | Keep the direct response and taper before the first unwanted reflection. Moving the speaker or microphone farther from reflecting surfaces can give you more time. |
| Room decay | Retain the reflections and late tail. Cutting them off early can make the room appear to decay too quickly. |

**Windowing and phase compensation answer different questions.** Applying a window changes which parts of the IR contribute to a new spectrum. [Phase compensation](phase-and-delay.md) rotates the phase at each frequency while leaving magnitude unchanged. It cannot remove the comb filtering shown above.

[Explore transfer function result options →](../guide/transfer.md#result-options)
