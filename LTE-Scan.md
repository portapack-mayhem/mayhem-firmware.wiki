# Introduction

**LTE Scan** is an external receiver app that scans **LTE downlink** channels, detects base-station cells and lists their identity and signal strength. It is a passive cell scanner — it does not decode user data.

*See also: [Cellular Scanners overview (2G/3G/4G/5G)](2G,-3G,-4G,-5G--Scanner) — a side-by-side comparison of the GSM, UMTS, LTE and NR scanners.*

> [!NOTE]
> The app reads the cell's synchronisation and broadcast signals to identify it. Calls and user traffic are not decoded.

# Controls

* **Mode / Band** — select the band to scan: **B1, B2, B3, B4, B5, B7, B8, B12, B20** (default), **B28**, or sweep all bands.
* **Scan / Lock** — start scanning, or lock onto the current cell.
* **Sort** — order the cell list.
* **Log CSV** — write the decoded cells to the SD card.

# Cell list

Each detected cell is shown with:

* **EARFCN** — the LTE downlink channel number
* **PCI** — physical cell ID
* **RSRP** — reference signal received power (signal level)

Select a cell to open its details, where you can **Log CSV** the entry or **Unlock** to resume scanning. The app keeps up to 32 cells in the list.

# How it works

LTE base stations transmit synchronisation signals (PSS/SSS) and a broadcast channel. From these the app recovers the physical cell ID and measures the reference signal power, which together with the EARFCN identify the cell and how strong it is.

# Legal

As with any cellular reception, local rules apply and reception may be restricted in your country even when passive. Check what is permitted before scanning.

# Further reading

* [LTE (Wikipedia)](https://en.wikipedia.org/wiki/LTE_(telecommunication))
* [E-UTRA bands / EARFCN](https://en.wikipedia.org/wiki/E-UTRA)