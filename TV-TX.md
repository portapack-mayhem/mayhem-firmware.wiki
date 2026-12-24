**TV TX** is an external transmit app that broadcasts a still image as an analogue television signal (PAL or NTSC). It can send a loaded BMP picture or a standard EBU colour-bar test pattern on a chosen TV channel.

> [!WARNING]
> Broadcasting on television channels is regulated. Transmit only into a cable / shielded setup or on frequencies you are licensed to use, and know your local laws.

# Where to find it

**Transmit → TV TX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3514](https://github.com/portapack-mayhem/mayhem-firmware/pull/3514)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Quick start

1. Connect an antenna or cable for the target channel.
2. Open **Transmit → TV TX**.
3. Choose **Std** (PAL/NTSC), **Band** (UHF/VHF) and **Ch** — the frequency is set automatically (or enter **Freq** by hand).
4. Press **Color Bars** for the test pattern, or **Load BMP** to pick an image.
5. Press **START** and tune your TV / receiver to the same channel.

# Controls

* **Std:** PAL or NTSC.
* **Band / Ch:** UHF or VHF band and channel number. Ranges depend on the standard (PAL UHF 21–69, PAL VHF 2–12, NTSC UHF 14–69, NTSC VHF 2–13). **Freq** follows the channel, or can be set manually.
* **Col:** Colour (ON) or black & white.
* **TX / AMP:** Transmit gain and RF amplifier.
* **Load BMP / Color Bars:** Choose the picture source. The preview shows what will be sent.
* **START / STOP.**

# Notes

* Images are scaled to the TV raster and sent as a composite video signal at 10 MSPS. Colour quality depends on the receiver.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [SSTV](SSTV)
* [Spectrum Painter](Spectrum-Painter)
* [External apps informations](External-apps-informations)