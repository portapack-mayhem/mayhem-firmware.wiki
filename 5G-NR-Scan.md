# Introduction

**5G NR Scan** is an external receiver app that scans **5G NR (FR1) downlink** channels, detects base-station cells from their synchronisation signal block (SSB) and lists each cell's identity and signal quality. It is a passive cell scanner — it does not decode user data.

*See also: [Cellular Scanners overview (2G/3G/4G/5G)](2G,-3G,-4G,-5G--Scanner) — a side-by-side comparison of the GSM, UMTS, LTE and NR scanners.*

> [!TIP]
> This app runs on all boards (HackRF One / H4M included); the 5G acquisition is DSP-intensive, so a good antenna for the chosen band and a clean signal make a real difference.

# Controls

* **Mode** — **Scan** (sweep the band) or **Man** (tune manually).
* **Band** — FR1 band to scan: **n78** (3.5 GHz, default), **n28**, **n1**, **n3**, **n7**, **n8**, **n20**, **n41**, **n77**, **n71**.
* **SCS** — subcarrier spacing of the SSB (15 or 30 kHz).
* **GSCN** — tune a specific SS block channel number directly.
* **Scan / Lock** — start scanning, or lock onto the current cell.
* **Sort** — order the cell list.
* **AMP / LNA / VGA** — gain controls.
* **Squelch** — detection threshold.
* **Log** — write the decoded cells to the SD card.
* **Clear** — empty the list.
* **Unlock** (detail view) — resume scanning.

# Cell list

Each detected cell is shown with:

* **GSCN** — global synchronisation channel number (where the SSB was found)
* **PCI** — physical cell ID
* **SC** — subcarrier spacing
* **SS** — SSB index / state
* **RSRP** — reference signal received power (signal level)
* **RQ** — reference signal received quality (RSRQ)

# How it works

5G NR cells transmit a Synchronisation Signal Block (PSS/SSS + PBCH). The app searches the GSCN raster for an SSB, recovers the physical cell ID and measures RSRP/RSRQ. Because the SSB can use different subcarrier spacings, the **SCS** setting selects which to look for.

# Legal

As with any cellular reception, local rules apply and reception may be restricted in your country even when passive. Check what is permitted before scanning.

# Further reading

* [5G NR (Wikipedia)](https://en.wikipedia.org/wiki/5G_NR)
* [gNodeB / SSB](https://en.wikipedia.org/wiki/5G_NR_frequency_bands)