**FPV Video** is an external receive app that receives and displays **analogue 5.8 GHz FPV video** (as used by drones and racing quads) directly on the screen. It shows the live picture, not just the presence of a signal.

> [!NOTE]
> The app is included in the nightly builds after 3.0.0 ([#3522](https://github.com/portapack-mayhem/mayhem-firmware/pull/3522)). It is an external app — its `.ppma` file in `/APPS` must match the running firmware version. It replaces the older **FPV Detect** app.

# Where to find it

**Receive → FPV Video**

# Quick start

1. Fit a 5.8 GHz antenna.
2. Open **Receive → FPV Video**.
3. Pick a channel (e.g. F3 = 5780 MHz) or press **Scan** to find the active one.
4. Adjust LNA / VGA gain until the picture locks — the status line then shows **NTSC** or **PAL**.
5. Press **Full screen (turn sideways)** for a larger, rotated image.

# Controls

* **Channel:** the 40 analogue 5.8 GHz channels, grouped in the usual bands A, B, E, F and R (or "--" for a free frequency).
* **Frequency:** tune manually; the channel field follows it and shows "--" when off-channel.
* **AMP / LNA / VGA:** RF amplifier and gain. An RSSI meter is shown top right.
* **Polarity:** Auto, Norm or Inv — corrects an inverted picture.
* **Scan:** sweeps every channel and stops on the strongest one that actually carries video.
* **Full screen (turn sideways):** shows the picture rotated to fill the display.
* **Status line:** NTSC / PAL / "No sync", the line-lock percentage, "inv" if inverted, and frames per second; a second line shows the M4 decoder load and any dropped frames.

# Notes

* Reception is passive; the app only receives.
* It behaves the same on HackRF One, PortaPack H4M and HackRF Pro — there is no model-specific code. Reception quality depends on the antenna and front-end.

# Related wiki pages

* [External apps informations](External-apps-informations)
* [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues)