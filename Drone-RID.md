# Introduction

**Drone RID** is an external receiver app that listens for **Open Drone ID / Remote ID** beacons that many drones broadcast to identify themselves. It receives the **Bluetooth LE** variant of Remote ID, decodes the broadcast messages and lists every drone it hears, with a detail view and a map.

> [!NOTE]
> This app receives the **Bluetooth LE** form of Remote ID only. Drones that broadcast Remote ID over Wi-Fi (Beacon / NAN) are not decoded. Reception is completely passive — nothing is transmitted.

# Controls

* **Channel** — the BLE advertising channel to listen on:
  * **Ch.37** (2402 MHz)
  * **Ch.38** (2426 MHz)
  * **Ch.39** (2480 MHz)
  * **Auto** — cycles through all three
* **RSSI** meter — shows the received signal strength.
* **Drone list** — every detected drone appears as an entry; select one to open its details.

# Detail view

For the selected drone the app shows what the beacon carried:

* **MAC** — Bluetooth address of the transmitter
* **UAS ID** and its type (serial number, CAA registration, UTM UUID, specific session, or none)
* **UA type** — aircraft type code
* **Operator ID**
* **Drone position** (latitude / longitude), **altitude**, **speed** and **heading**
* **Status** — operational status code
* **Operator position** (latitude / longitude) when transmitted
* **Channel**, **RSSI** (dBm) and **Hits** (how many messages were received)

Fields that a drone did not send are shown as `n/a` or `-`.

Buttons: **Save** writes the entry to `BLERX/DRONE/` on the SD card, **See on map** plots the drone, **Done** returns to the list.

# How Remote ID works

Remote ID is a regulatory requirement in several regions (e.g. FAA in the US, EU drone rules) that makes a drone broadcast its identity and position so it can be identified locally. The Bluetooth LE variant sends these messages as BLE advertising packets on the three advertising channels, which is what this app tunes and decodes.

# Legal

Receiving Remote ID broadcasts is passive and the information is intended to be publicly readable. Local rules still apply — check what is permitted where you are.

# Further reading

* [ASTM F3411 / ASD-STAN Remote ID](https://www.opendroneid.org/)