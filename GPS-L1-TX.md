**GPS L1 TX** is an **experimental** external transmit app that generates a simulated GPS L1 C/A satellite signal at **1575.42 MHz**. It builds a small constellation (4 or 5 satellites) on the device from a position you enter, so that a GPS receiver under test computes that position. In other words, it is a GPS simulator / spoofer.

> [!WARNING]
> Transmitting GPS signals over the air is illegal in most countries and can disrupt navigation, timing and safety-of-life systems far beyond your bench. Only ever feed the signal directly into a receiver under test through a shielded cable and attenuator — never into an antenna. The app is experimental and, per the author, has not been tested against real GPS hardware. You alone are responsible for complying with all applicable laws.

# Where to find it

**Transmit → GPS L1 TX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3515](https://github.com/portapack-mayhem/mayhem-firmware/pull/3515)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Controls

* **TX / AMP:** Transmit gain (starts low) and RF amplifier.
* **SV:** Number of simulated satellites (4 or 5).
* **Position:** Enter latitude, longitude and altitude — the position the receiver should report.
* **Map:** Pick the location on a map instead of typing it.
* **Satellite table:** Shows each simulated satellite (PRN, elevation, azimuth, Doppler). While transmitting, the status line shows the GPS time-of-week and the current subframe.
* **START / STOP.**

# Notes

* The signal is computed on the device; no external files are needed (unlike **GPS Sim**, which replays pre-generated `.C8` files).
* Experimental and unverified against real receivers — results may vary or fail entirely.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [GPS Sim](GPS-Sim)
* [External apps informations](External-apps-informations)