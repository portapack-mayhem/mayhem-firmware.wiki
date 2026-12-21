# Introduction

**GSM Scan** is an external receiver app that scans **GSM downlink** channels, locks onto a base station's broadcast control channel (BCCH) and decodes the system information it carries. It builds a live list of the cells it finds and can log them to the SD card.

*See also: [Cellular Scanners overview (2G/3G/4G/5G)](2G,-3G,-4G,-5G--Scanner) — a side-by-side comparison of the GSM, UMTS, LTE and NR scanners.*

> [!NOTE]
> This is a passive receiver for the GSM **broadcast** control channels. It does not decode calls or user traffic.

# Controls

* **Mode / Band** — choose which band to work on: **EGSM900** (default), **GSM850**, **DCS1800**, **PCS1900**, or scan all bands.
* **Scan / Lock** — start scanning for cells, or lock onto the current one.
* **Sort** — order the cell list (e.g. by signal or ARFCN).
* **Log:N / Log:Y** — toggle CSV logging of the decoded cells to the SD card.
* **Clear** — empty the cell list.

While searching, the sync state is shown as it progresses: **SRCH → FCCH → SCH → BCCH**.

# Cell information

For each cell the app decodes from the BCCH / system information:

* **ARFCN** and **band**
* **MCC** / **MNC** — country and network operator codes
* **LAC** — location area code
* **CID** — cell ID
* **BSIC** — base station identity code
* **RXMIN** — minimum access level
* **GPRS**, **CBCH**, **ATT** — capability / flag indicators
* **Neighbours (NB)** — the neighbour ARFCNs the cell announces
* **RSSI** and **CFO** (carrier frequency offset)

In the detail view you can pick a neighbour ARFCN (**Jump NB** / **Tune NB**) to retune to it, **Log CSV** the single cell, or **Unlock** to resume scanning.

# How it works

GSM base stations continuously transmit a broadcast control channel. The app synchronises to the frequency correction (FCCH) and synchronisation (SCH) bursts, then reads the BCCH, where the network periodically broadcasts system information messages describing the cell and its neighbours.

# Legal

Reception of cellular signals is regulated in many countries, and in some it is restricted even when purely passive. Make sure scanning GSM is permitted where you are before using this app.

# Further reading

* [GSM (Wikipedia)](https://en.wikipedia.org/wiki/GSM)
* [ARFCN](https://en.wikipedia.org/wiki/Absolute_radio-frequency_channel_number)