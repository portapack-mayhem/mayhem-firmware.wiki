Receives and decodes telemetry from meteorological radiosondes — weather balloons that transmit GPS position, temperature, humidity, and other atmospheric data as they ascend.

# UI Overview

![image](https://github.com/user-attachments/assets/22ba8419-4d88-41a8-a9ad-0a9092142af1)

## Settings

* **Frequency**: The frequency to monitor. Default is **402.7 MHz**, which is the primary international radiosonde downlink band. Adjustable via the encoder knob or on-screen numpad.
* **RF Amp** (0 or 1): Enables/disables the internal RF amplifier.
* **LNA gain** (0–40): Low-noise amplifier gain. See [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues#gain-settings).
* **VGA gain** (0–62): Variable-gain amplifier gain. See [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues#gain-settings).
* **RSSI**: Signal strength indicator.
* **Volume**: Audio output volume.

## Decoded Fields

The app displays a common set of fields for all sonde types. Fields that are not available for a given sonde type are shown as `...`. Vertical speed is calculated by the app from successive GPS altitude readings and packet timestamps.

| Field | Meteomodem M10 | Meteomodem M20 | Meteomodem M2K2 | Vaisala RS41-SG | Meteo-Radiy MRZ-N1 / MP3-H1 | Meisei iMS-100 | GRAW DFM-09 / DFM-17 |
|-------|:--------------:|:--------------:|:---------------:|:---------------:|:---------------------------:|:--------------:|:--------------------:|
| Type | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| ID / Serial | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ |
| DateTime | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Battery voltage | ✓ | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Frame number | — | ✓ | — | ✓ | — | ✓ | ✓ |
| Temperature | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ |
| Humidity | ✓ | ✓ | — | ✓ | ✓ | ✓ | — |
| Pressure | — | ✓ | — | — | — | — | — |
| GPS (Lat / Lon / Alt) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Vertical speed | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

> **Note:** The Meteo-Radiy MRZ-N1 / MP3-H1 (shown as `Meteo-Radiy MRZ`) transmits around 403 MHz and was added in [#3388](https://github.com/portapack-mayhem/mayhem-firmware/pull/3388) (issue [#3309](https://github.com/portapack-mayhem/mayhem-firmware/issues/3309), October 2026). Until the next release it is only in the nightly builds. It has no running frame counter, so the frame-number field stays empty; the GPS time of day stands in for it internally.

> **Note:** The Meisei iMS-100 (shown as `Meisei iMS-100`, flown in Japan in the 400–406 MHz band) and the GRAW DFM-09 / DFM-17 (shown as e.g. `GRAW DFM-17`) were added in [#3464](https://github.com/portapack-mayhem/mayhem-firmware/pull/3464) (issues [#3461](https://github.com/portapack-mayhem/mayhem-firmware/issues/3461) and [#1303](https://github.com/portapack-mayhem/mayhem-firmware/issues/1303), December 2026). Until the next release they are only in the nightly builds. Both spread their serial number and calibration over several frames, so the ID, temperature, humidity (iMS-100) and battery voltage (DFM) appear up to about half a minute after the first frame. The iMS-100 sends its position and its temperature / humidity in alternate 0.5 s frames. The Meisei RS-11G uses the same signal as the iMS-100 but is not decoded. The DFM has no running frame counter, so the frame-number field shows the GPS time of day in seconds. Older DFM-06 sondes have not been tested.

> **Note:** The Vaisala RS41 decoder now also handles the newer ("modern") RS41 frame format used by current-production sondes, in addition to the classic format ([#3498](https://github.com/portapack-mayhem/mayhem-firmware/pull/3498), December 2026). No setting is needed — both formats decode automatically.

## Checkboxes

* **Log**: Logs received packets to the SD card. A new timestamped file is created each time the app is opened: `LOGS/SONDE_YYYYMMDD_HHMMSS.TXT`. The log contains raw packet bit data and a reception timestamp.
* **CRC**: Enables CRC checking. When active, packets that fail their checksum are discarded rather than displayed. CRC is supported for M10, M20, RS41-SG, MRZ-N1 / MP3-H1, iMS-100 and DFM; M2K2 does not have a CRC implementation. The iMS-100 check is its BCH error correction on every block plus the GPS checksum. The DFM has no CRC: the check is that its Hamming error correction could decode every block.

## Beep on Packet

The app emits an RSSI-level-dependent audio beep when a packet is received. The beep pitch corresponds to signal strength. This behaviour is controlled by the global **Beep on packets** setting in [Settings → Radio](Settings#radio), not by a per-app checkbox.

## Map Buttons

* **See QR**: Generates a `geo:latitude,longitude` QR code for the last received GPS fix. Scanning the code on a smartphone opens its map application at those coordinates.
* **See on map**: Opens the built-in world map view centred on the last received GPS fix. Requires `world_map.bin` to be present in the `/ADSB/` folder on the SD card.

## Settings Persistence

The Log and CRC checkbox states are saved to `rx_sonde.ini` on the SD card when **App Settings** is enabled in the global [Settings](Settings#app-settings) menu.