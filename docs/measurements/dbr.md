# Setting a dBr reference

Use dBr to see the difference between a measured level and a target. For example, if your target is 100 mV RMS, you can make that level read **0 dBr**.

## Set the global reference

1. Open **Global Settings** and select **Default Units**.
2. In **0 dBr = (dBV)**, enter **−20** for a 100 mV RMS target.
3. Apply the settings. On the graph, select **dBr** and choose **Global** as the reference mode.

## Read the difference

Quant subtracts the reference level from the measured level. With a reference of −20 dBV, a signal at −17 dBV reads **+3 dBr**.

!!! note "If the graph still shows the old value"
    Check the graph's reference mode. The global setting applies to graphs that use the **Global** reference.

See [Reading dBV](dbv.md) for other target voltages.
