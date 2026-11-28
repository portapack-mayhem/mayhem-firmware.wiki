# Introduction

[Horus Binary](https://github.com/projecthorus/horusdemodlib/wiki) is a lightweight 4-FSK telemetry mode developed by [Project Horus](https://www.areg.org.au/archives/category/activities/project-horus) for high-altitude balloon (HAB) tracking. It is designed to be decodable at very low signal levels, and is used by amateur balloon launches and by trackers such as RS41 radiosondes reflashed with the [rs41ng / rs41-nfw](https://github.com/mikaelnousiainen/RS41ng) firmware. Decoded positions are commonly uploaded to [SondeHub-Amateur](https://amateur.sondehub.org/).

The Horus RX app receives and decodes Horus Binary telemetry and shows the payload's position and sensor data, with a button to view the last fix on the built-in map.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# Controls

* **Frequency:** The default is **437.600 MHz**, the common 70 cm Horus Binary frequency. Launches announce their exact frequency beforehand (typically in the 434–438 MHz band).
* **AMP / LNA / VGA:** Gain controls. An RSSI meter at the top shows live signal strength.
* **Map:** Appears once a packet with a GPS fix has been received; opens the last position on the built-in world map.

# Display

The status line shows **Searching** until the demodulator locks, then **Locked, idle** between packets; a counter on the right counts decoded packets. Each decoded packet fills in:

| Field | Meaning |
|-------|---------|
| Type | Horus Binary format of the payload (v1, v2 or v3) |
| ID | Payload ID (v1/v2) or callsign (v3) |
| Time | GPS time of the fix |
| Vbatt | Payload battery voltage |
| Frame | Sequence / frame counter |
| Temp | Temperature |
| Humidity | Relative humidity (when sent) |
| Pressure | Air pressure (when sent) |
| VSpeed | Vertical speed (climb/descent rate) |
| Signal | Demodulator SNR of the last packet |
| Position | Latitude, longitude and altitude (metres) and ground speed (km/h) |

Horus Binary **v3** payloads can carry up to two extra custom sensor fields, shown on their own line below the position. A packet history is kept in a small-font console at the bottom of the screen.

> The map view uses the built-in world map and requires `world_map.bin` in the `/ADSB/` folder on the SD card, the same as the other map-capable apps.

# Supported formats

| Format | Notes |
|--------|-------|
| Horus Binary v1 | Fixed 22-byte layout, Golay(23,12) FEC |
| Horus Binary v2 | Fixed layout, Golay(23,12) FEC |
| Horus Binary v3 | "Telemetry" type (ASN.1 unaligned PER), variable fields including up to two custom sensors |

The decoder tries both FSK tone orders, so an inverted signal is decoded the same as a normal one.

# Protocol details

Horus Binary is a **non-coherent 4-FSK** mode at **100 baud** with roughly **270 Hz** tone spacing. The frame decoding is ported from [horusdemodlib](https://github.com/projecthorus/horusdemodlib) (`horus_l2.c`, `golay23.c`). The app demodulates at a 3.072 MHz sample rate with a 1.75 MHz baseband bandwidth, decimated down to a narrow ±5.5 kHz channel for the FSK detector.

# Settings persistence

The frequency and gain settings are saved to `SETTINGS/rx_horus.ini` on the SD card when **App Settings** is enabled in the global [Settings](Settings#app-settings) menu.

# Legal notice

Horus Binary is an open amateur-radio telemetry mode and the balloon transmissions are intended to be received and reported. As always, check the regulations that apply to receiving and transmitting in your country before use.

# Further reading

* [horusdemodlib wiki — Project Horus](https://github.com/projecthorus/horusdemodlib/wiki)
* [SondeHub-Amateur tracker](https://amateur.sondehub.org/)
* [RS41ng firmware](https://github.com/mikaelnousiainen/RS41ng)