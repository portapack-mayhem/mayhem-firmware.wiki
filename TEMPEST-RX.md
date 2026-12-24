**TEMPEST RX** is an experimental external receive app that tries to reconstruct the picture on a video display from the unintended radio emissions ("compromising emanations") that the display and its cable radiate — the effect known as *van Eck phreaking*. It is receive-only.

> [!WARNING]
> This app is experimental and hard to use. Getting a readable picture needs a suitable antenna, a nearby display and careful tuning, and the result depends strongly on the target device and the environment.

# Where to find it

**Receive → TEMPEST RX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3516](https://github.com/portapack-mayhem/mayhem-firmware/pull/3516)). Its `.ppma` file in `/APPS` must match the running firmware version.

# How it works

A display redraws its image at a fixed pixel clock, and that periodic signal leaks as weak RF with energy at the harmonics of the pixel clock. Tuned to one of those harmonics, the receiver samples the signal envelope and paints it line by line. When the sampling matches the display's timing, the screen content appears as a rough monochrome image.

# Controls

* **Frequency / LNA / VGA / AMP:** Tuning and gain.
* **Mode:** Video timing preset (see below). Sets the expected pixel clock and line rate.
* **Harm:** Which harmonic of the pixel clock to listen on (1–12).
* **Avg:** Frame averaging (1× to 16×) to pull a faint image out of the noise.
* **Palette:** Gray, Green, Amber or Inverted.
* **H / V:** Fine horizontal and vertical timing offset to stop the image rolling.
* **X / Y:** Shift the image into position.
* **Skew** (with **Step** 1 / 4 / 16 / 64): Correct a slanted image.
* **Scan Harm:** Sweep the harmonics of the current preset and keep the strongest.
* **Scan Band:** Sweep 100–800 MHz in 4 MHz steps and keep the strongest.
* **Zero:** Reset the offsets.

# Video presets

640×480@60, 800×600@60, 1024×768@60, 1280×720@60, 1366×768@60, 1280×1024, 1080p@60, 1080p@75, 1080p@144 and PAL 576i. Each preset carries a sensible default harmonic.

# Tips

* Start from the preset that matches the target display's resolution and refresh rate.
* Use **Scan Harm** or **Scan Band** to find where the signal is strongest, then fine-tune **H/V** and **Skew** until the image stops moving.
* Averaging helps a lot on weak signals, at the cost of a slower picture.
* A directional antenna and short range improve results.

# Notes

* Reception is passive: the app does not transmit and does not record to the SD card.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [External apps informations](External-apps-informations)
* [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues)