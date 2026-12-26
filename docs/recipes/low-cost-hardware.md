# Low Cost Hardware

We ran Quant on a fanless **2 GB Raspberry Pi 5** running **Raspberry Pi OS (64-bit, Trixie)** with the desktop. The Pi powered the QA403 directly over USB.

This recipe assumes the desktop is up and running. For initial setup, see the [Raspberry Pi getting started guide](https://www.raspberrypi.com/documentation/computers/getting-started.html).

!!! note "Quant for Raspberry Pi"
    The Linux **ARM64** build is planned for **Quant 0.91**. Check [Quant Releases](https://github.com/QuantAsylum/Quant/releases), including pre-releases, for that build before you start. The Linux `amd64` and `x86_64` packages target Intel and AMD computers and won't run natively on the Pi.

## 1. Check the OS and USB power

To check your system against the one we tested, run these commands in a terminal.

```sh
grep '^VERSION_CODENAME=' /etc/os-release
dpkg --print-architecture
```

On our Pi, the first command returned `VERSION_CODENAME=trixie` and the second returned `arm64`.

**Plan your USB connections.** The [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/) has four USB ports (two USB 3.0 and two USB 2.0). Use one for the QA403 and one for the device under test (DUT). An optional touchscreen uses a third USB port for touch input. That leaves one port free for a wireless keyboard receiver or another accessory.

**Choose the power supply carefully.** We recommend the Raspberry Pi 27 W USB-C supply. When the Pi 5 detects a 5 V, 5 A supply, its USB ports can share **1.6 A**. With a 3 A supply the default limit is **600 mA** across all ports. The QA403 alone drew **879 mA** in the example below. Allow for other USB devices too. See [Raspberry Pi power requirements](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#power-supply).

**Using a powered USB hub?** Connect the hub to its own power supply and plug the QA403 into the hub. The hub supplies the analyzer's current, so that load doesn't count against the Pi's shared USB power budget. The Pi's USB current limit applies only to power drawn from its own ports. Check that the hub can supply enough current on the analyzer's port and across all connected devices. A USB hub without its own external power supply draws power from the Pi and therefore remains subject to the Pi’s USB current limits.

## 2. Install Quant and connect the QA403

1. On the Pi, expand **Assets** on the [Quant release](https://github.com/QuantAsylum/Quant/releases) and download the **Linux ARM64** build. Follow the installation instructions for that package in the release notes.
2. Launch Quant and connect the QA403 directly to a USB port on the Pi. Look for **QA403_1** in [Trace Pool](../guide/pool.md).
3. If Linux denies USB access, choose **☰ → Help → Linux Script to Add or Remove Devices**. Quant copies the script to the clipboard. Review it, run the installation commands in a terminal, then unplug and reconnect the QA403.
4. Follow [Quick Start](../quick-start.md) using **QA403 → Unbalanced**. Check for a 1 kHz peak on both channels, then start continuous acquisition.

## 3. Choose between 2 GB and 4 GB

**For a dedicated factory test station, start with a 2 GB Pi 5 and a 64k Quant buffer.** That combination gives excellent coverage for typical production tests. Factory tests rarely need the largest **1024k (1M)** buffer.

**For development, choose a 4 GB Pi 5** if you regularly use 1M buffers and switch between Quant and other applications. The extra RAM gives the desktop more room to keep those applications ready to use.

On our 2 GB Pi, moving from 1k to **64k** added about **100 MiB** to Quant's working set. The largest buffer more than doubled memory use compared with 64k.

| Quant buffer | Status bar memory reading | Test |
| --- | ---: | --- |
| 1k | 401M | Continuous run shown below |
| **64k** | **About 500M** | Typical factory test configuration |
| 1024k (1M) | 1183M | Large buffer shown below |

### Check memory with a large buffer

To see why the difference matters, select **1024k** at **48 kHz** and run `free -h` in a terminal while Quant is acquiring. Compare **Mem** in Quant's bottom status bar with the system totals in the terminal.

[![Quant acquiring with a 1024k buffer and a terminal showing 329 MiB free and 372 MiB available](assets/pi5-memory.png)](assets/pi5-memory.png)

Quant's status bar shows **1183M** (about **1.1 GiB**) for the application's working set, the memory it currently holds in physical RAM. Across the whole Pi, Linux reports **372 MiB available** and **323 MiB of swap in use**.

By default, Raspberry Pi OS Trixie uses [zram](https://forums.raspberrypi.com/viewtopic.php?t=390708) for swap. When a large buffer puts pressure on memory, Linux can compress less active memory pages and keep them in RAM. Switching back to another application can feel slower because Linux has to decompress those pages before the application can use them again.

To check your own Pi, run `swapon --show` and look for `/dev/zram0`. The swap figure in `free -h` tells you how much data has been swapped. Run `zramctl` to see how much RAM the compressed data occupies.

## 4. Check a continuous run

For this run we switched to a **1k** buffer at **48 kHz** and a **1 kHz** sine wave at **−2 dBV**. Both channels read **−2.00 dBV**. Select the screenshot to inspect the desktop and Quant status bars at full size.

[![Fanless Pi 5 running Quant with a QA403 after 6,362 acquisitions, showing 71 °C and 4.81 V USB power](assets/pi5-running.png)](assets/pi5-running.png)

| Where to look | Close-up | What it tells you |
| --- | --- | --- |
| Quant, bottom center | <svg width="216" height="66" viewBox="749 1021 135 41" overflow="hidden" role="img" aria-label="Quant memory 401M"><image href="assets/pi5-running.png" width="1920" height="1080"/></svg><br> **401M** | With the **1k** buffer, Quant’s working set was **401 MiB**, down from **1183 MiB** in the 1024k example. At **64k** we saw about **500 MiB**. |
| Quant, lower left | <svg width="206" height="66" viewBox="20 1021 129 41" overflow="hidden" role="img" aria-label="Acquisition count 6362"><image href="assets/pi5-running.png" width="1920" height="1080"/></svg><br> **[6362]** | The acquisition counter shows 6,362 total acquisitions. This will advance as more acquisitions run |
| Pi desktop, upper right | <svg width="86" height="54" viewBox="1865 1 54 34" overflow="hidden" role="img" aria-label="Pi temperature 71 degrees Celsius"><image href="assets/pi5-running.png" width="1920" height="1080"/></svg><br> **71 °C** | The Pi reached 71 °C during this fanless run. To display the temperature on the Trixie desktop, add the temperature widget under **Preferences → Control Center → Widgets**. Check it again after the system has warmed up in your enclosure. |
| Quant, bottom USB readout | <svg width="187" height="66" viewBox="1112 1021 117 41" overflow="hidden" role="img" aria-label="QA403 USB 4.81 V and 879 mA"><image href="assets/pi5-running.png" width="1920" height="1080"/></svg><br> **4.81 V, 879 mA** | The QA403 reports the voltage and current at the analyzer while drawing power directly from the Pi. The **25.0 °C** beside the voltage belongs to the analyzer. |

If the analyzer disconnects during acquisition, check the supply, USB cable and other devices sharing the Pi's USB power budget.

## 5. Mount the Pi behind the display

We used the monitor's VESA mounting holes to keep the Pi off the bench. A **passive heatsink** on the main processor and an open mounting plate kept the Pi cool enough to run Quant without a fan in this installation.

[![Raspberry Pi 5 behind the monitor with a finned heatsink on the processor and a gap behind the board](assets/pi5-mounted.png)](assets/pi5-mounted.png)

The four holes on the left of the drawing attach the plate to the display. The four **6 mm standoffs** on the right hold the Pi away from the plate so air can circulate beneath the board. Keep cables clear of that gap and the heatsink fins.

[![3D view of the VESA plate showing four monitor mounting holes and four raised Pi standoffs](assets/pi5-plate.png)](assets/pi5-plate.png)

### Check cooling under load

The desktop showed **71 °C** during the continuous run. According to [Raspberry Pi's thermal guidance](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#frequency-management-and-thermal-control), the CPU progressively slows between **80 °C and 85 °C**. At **85 °C**, both the CPU and GPU slow down.

Run your usual test sequence with the monitor on and the Pi in its final position. Watch the temperature until it settles. If it approaches **80 °C**, improve airflow or add a fan.

## 6. Use Quant with a touchscreen

When Raspberry Pi OS Trixie detects a touchscreen, it offers an on-screen keyboard. On a test bench, you can use it for occasional text entry without keeping a physical keyboard beside the analyzer.

Try renaming a graph in Quant.

1. Tap the gear on the **Time Domain** graph, then tap the **Graph Title** field.
2. If the keyboard is hidden, tap the **keyboard icon** in the Pi desktop panel. In this setup it’s at the upper right, between the clock and the temperature widget.
3. Enter the new title. Tap **123** to include numbers, such as a test station ID.
4. Tap the keyboard icon again to hide the keyboard and reveal the controls at the bottom of the dialog. Tap **Apply**.

[![Quant’s Graph Title field above the Trixie on-screen keyboard, with the blue keyboard icon beside the clock at the upper right](assets/pi5-touchscreen.png)](assets/pi5-touchscreen.png)

The keyboard covers the lower third of this display. For fields near the bottom of a dialog, select the field before opening the keyboard.
