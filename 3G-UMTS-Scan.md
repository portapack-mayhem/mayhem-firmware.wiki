# Introduction

**3G UMTS Scan** is an external receiver app that scans **UMTS / 3G (W-CDMA) downlink** channels, detects base-station cells and lists their identity and signal strength. It is a passive cell scanner — it does not decode calls or user data.

*See also: [Cellular Scanners overview (2G/3G/4G/5G)](2G,-3G,-4G,-5G--Scanner) — a side-by-side comparison of the GSM, UMTS, LTE and NR scanners.*

# Controls

* **Band** — which UMTS band to scan: **B1** (2100 MHz, default), **B2**, **B4**, **B5**, **B8**.
* **UARFCN** — tune a specific downlink channel number directly.
* **Scan / Lock** — start scanning the band, or lock onto the current cell.
* **Step** — channel step used while scanning.
* **Sort** — order the cell list.
* **AMP / LNA / VGA** — gain controls.
* **Squelch** — detection threshold.
* **Log** — write the decoded cells to the SD card.
* **Clear** — empty the list.
* **Unlock** (detail view) — resume scanning.

# Cell list

Each detected cell is shown with:

* **UARFCN** — the UMTS downlink channel number
* **PSC** — primary scrambling code (identifies the cell on the carrier)
* **PLMN** — the network's MCC/MNC (country + operator)
* **LAC** — location area code
* **RSCP** — received signal code power (signal level)

# How it works

UMTS base stations continuously transmit synchronisation and common pilot channels. From these the app recovers the primary scrambling code and reads the broadcast information (PLMN, LAC), while measuring RSCP as the signal-strength indicator.

# Legal

Reception of cellular signals is regulated in many countries and may be restricted even when purely passive. Make sure scanning UMTS is permitted where you are before using this app.

# Further reading

* [UMTS (Wikipedia)](https://en.wikipedia.org/wiki/UMTS)
* [UARFCN](https://en.wikipedia.org/wiki/UARFCN)