**ANT+ RX** is an external receive app that listens for **ANT+** sensor broadcasts in the 2.4 GHz band and lists the sensors it finds, with their live values and signal strength.

# Where to find it

**Receive → ANT+ RX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3507](https://github.com/portapack-mayhem/mayhem-firmware/pull/3507)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Quick start

1. Fit a 2.4 GHz antenna.
2. Open **Receive → ANT+ RX**.
3. Leave the channel on **CH57** (2457 MHz) — the standard ANT+ frequency that most sensors use.
4. Activate an ANT+ sensor nearby (put on a heart-rate strap, spin a bike sensor, etc.).
5. Sensors appear in the list. Select one to see full details.

# Channels

The app listens on one channel at a time and does not scan. Pick the channel to match the sensor:

* **CH57** — 2457 MHz (ANT+ default, most sensors)
* **CH50** — 2450 MHz
* **CH66** — 2466 MHz
* **CH78** — 2478 MHz

# Controls

* **Channel / AMP / LNA / VGA:** Channel select and gain.
* **SQ:** Squelch threshold (−90 to −5 dB).
* **Sort:** Order the list by Age, Level or ID.
* **Log:** Toggle CSV logging on or off.
* **Clear:** Empty the list.

# Sensor list

Columns: **TYPE**, **ID**, **VALUE**, **DB** (signal), **AG** (age in seconds). Up to 32 sensors.

Recognised device types: HRM (heart rate), PWR (power), BSC (bike speed & cadence), CAD (cadence), SPD (speed), SDM (footpod / stride), ENV (environment / temperature), FEC (fitness equipment), RDR (bike radar), LGT (bike light), SHF (shifting), WGT (scale), LEV (e-bike), MO2 (muscle oxygen), CTL (control).

Manufacturer IDs are named where known (Garmin, Dynastream, Suunto, Wahoo, Stages, Tacx, Magene, Polar, Zwift, Favero).

# Detail view

Selecting a sensor shows its decoded values, depending on type: heart rate (BPM, beat count, R-R interval); power with cadence, pedal balance and speed; temperature with 24-hour low/high; radar targets and threat level; or speed and cadence. It also shows the manufacturer, model, battery (percent and voltage), RF data (frequency, channel, dB, hit count) and the raw page bytes, with a signal-strength bar.

# Logging

With **Log** set to **Y**, each decoded sensor page is appended to `/LOGS/ANTPLUS.CSV` (timestamp, frequency, channel, device ID, device type, type name, transmission type, page, value, dB, raw hex).

# Notes

* Reception is passive: the app only listens and decodes ANT+ broadcast pages (1 Mbps GFSK, CRC-16).
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [External apps informations](External-apps-informations)
* [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues)