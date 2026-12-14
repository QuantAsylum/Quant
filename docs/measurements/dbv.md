# Reading dBV

A reading of **0 dBV** means **1 V RMS**. Negative readings indicate a voltage below 1 V RMS.

## Common levels

| Level | Voltage (RMS) |
| ---: | ---: |
| +6.02 dBV | 2 V |
| 0 dBV | 1 V |
| −6.02 dBV | 500 mV |
| −20 dBV | 100 mV |
| −40 dBV | 10 mV |
| −60 dBV | 1 mV |

## Convert a reading to volts

Divide the dBV reading by 20, then raise 10 to that power. The result is the RMS voltage in volts.

??? example "What does −12 dBV mean?"
    Divide −12 by 20 to get −0.6. Raising 10 to the power of −0.6 gives about 0.251 V RMS, or **251 mV RMS**.

To compare a signal with a target voltage, [set a dBr reference](dbr.md).
