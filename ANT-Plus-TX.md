**ANT+ TX** is an external transmit app that broadcasts simulated **ANT+** sensor data in the 2.4 GHz band. It lets the HackRF act as a fake fitness sensor (heart-rate strap, power meter, speed/cadence sensor and so on) to test bike computers, watches and training apps.

# Where to find it

**Transmit → ANT+ TX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3513](https://github.com/portapack-mayhem/mayhem-firmware/pull/3513)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Quick start

1. Fit a 2.4 GHz antenna.
2. Open **Transmit → ANT+ TX**.
3. Pick the sensor **Type** and set the values you want to broadcast.
4. Leave **RF** on 2457 MHz (standard ANT+) unless your receiver uses another channel.
5. Press **START** and pair the receiving device with the shown **Dev ID**.

# Controls

* **RF:** ANT+ RF channel — 2457 (default), 2450, 2466 or 2478 MHz.
* **TX / AMP:** Transmit gain (0–47) and RF amplifier.
* **Type:** Sensor profile — Heart Rate, Bike Power, Spd/Cad, Temp/Env or Footpod.
* **Mfr:** Manufacturer ID shown to the receiver (Garmin, Wahoo, Polar, Suunto, Stages, Tacx, Magene, Favero, Dynastream, Zwift).
* **Dev ID:** Device number (1–65535) the sensor announces.
* **The two value fields change with the Type:**
  * Heart Rate — HR (BPM) and battery (%)
  * Bike Power — power (W) and cadence (RPM)
  * Spd/Cad — speed (km/h) and cadence (RPM)
  * Temp/Env — temperature (°C) and battery (%)
  * Footpod — speed (km/h) and cadence (SPM)
* **START / STOP.**

# Notes

* The output is a simulated ANT+ broadcast (1 Mbps GFSK, about 4 messages per second), intended for testing your own equipment.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [ANT+ RX](ANT-Plus-RX)
* [External apps informations](External-apps-informations)