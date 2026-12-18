# Status panel

<span class="q-zoom" aria-hidden="true" style="width:213px;aspect-ratio:237/163;background-size:810.126582278481% auto;background-position:2.4955436720142603% 25.627044711014175%"></span>

The green **Status** panel at the top of the sidebar summarizes the current setup. Check it after loading a workspace or applying Quick Setup.

| Field | Example | Meaning |
| --- | --- | --- |
| BUFFER | 64k | Samples in the buffer |
| FSI | 0 dBV / Opt THD | Input range and autoranging strategy |
| INPUT / OUTPUT | ANALYZER (UNBAL) | Unbalanced analyzer connections |
| MODE | Bursted | Acquisition mode used for this setup |
| SR | 48k OUT / 48k IN | Output and input sample rates in samples per second |
| WINDOW | HFT144D | Window used for spectral analysis |

## Check a surprising result

If the generator looks correct but the graph is quiet, compare **INPUT** and **OUTPUT** with the physical signal path. Then check the source in [Trace Pool](pool.md). For connection activity and acquisition state, read the [bottom status bar](status.md).

---

[← Back to Status panel on the home page](../index.md#sidebar-status)
