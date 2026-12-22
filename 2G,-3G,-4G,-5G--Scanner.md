# Cellular Scanners (2G GSM / 3G UMTS / 4G LTE / 5G NR)

PortaPack Mayhem includes four dedicated passive cellular broadcast receiver and scanner applications under **Receive**:

* **GSM Scan** (2G GSM BCCH)
* **3G UMTS Scan** (3G WCDMA / UMTS)
* **LTE Scan** (4G LTE FDD/TDD)
* **5G NR Scan** (5G NR FR1 Sub-6 GHz SSB)

All four applications are **100% passive, receive-only cell scanners** that decode unencrypted base-station broadcast synchronization and system information channels directly on the Cortex-M4 baseband DSP. They do **not** transmit, decode voice/data traffic, or inspect subscriber identities (IMSI/TMSI).

---

## At-a-Glance Comparison

| App (`Receive -> ...`) | Tech | Baseband Tag | Sample Rate / BW | Decoded Channels | Main Decoded Identifiers & Metrics | CSV Log File | Settings File |
|------------------------|------|--------------|------------------|------------------|------------------------------------|--------------|---------------|
| [**GSM Scan**](GSM-Scan) | 2G GSM | `PGSM` | 2.167 MSPS / 1.75 MHz | FCCH, SCH, BCCH (SI3, SI4, SI2/2bis/2ter) | ARFCN, MCC, MNC, LAC, Cell ID, BSIC (NCC/BCC), FN, Neighbors, RXLEV/TXPWR, GPRS/CBCH, RSSI, SNR, CFO | `/LOGS/GSM_SCAN.CSV` | `rx_gsm.ini` |
| [**3G UMTS Scan**](3G-UMTS-Scan) | 3G WCDMA | `PUMT` | 7.68 MSPS / 5.0 MHz | PSCH, SSCH, CPICH, P-CCPCH (BCH MIB/SIB1/SIB3) | UARFCN, PSC, SCG, MCC, MNC, LAC, RAC, Cell ID, SFN, STTD, RSCP, Ec/Io, RSSI, SNR, CFO | `/LOGS/UMTS_SCAN.CSV` | `rx_umts.ini` |
| [**LTE Scan**](LTE-Scan) | 4G LTE | `PLTE` | 1.92 MSPS / 1.75 MHz | PSS, SSS, CRS, PBCH (MIB) | EARFCN, PCI (NID1/NID2), FDD/TDD, CP, BW (1.4–20 MHz), TX Ant, PHICH, SFN, RSRP, RSRQ, RSSI, SNR, CFO | `/LOGS/LTE_SCAN.CSV` | `rx_lte.ini` |
| [**5G NR Scan**](5G-NR-Scan) | 5G NR FR1 | `PNR5` | 3.84 MSPS (15 kHz) / 7.68 MSPS (30 kHz) | SSB: PSS, SSS, PBCH DMRS, Polar-decoded MIB | GSCN, NR-ARFCN, PCI, SSB/Common SCS, SSB Index, SFN, k_SSB, CORESET#0, SS#0, Access Flags, RSRP, RSRQ, SINR, CFO | `/LOGS/NR_SCAN.CSV` | `rx_nr.ini` |

---

## Shared Workflow & Controls

All four cellular apps follow the same UI workflow:

1. **Top Row — Mode / Band / RF Controls**
   * **Mode (`Scan` / `Man`)** *(or **Scan / Stop** toggle on 3G UMTS)*: Switch between automatic band sweep and manual tuning.
   * **Band:** Pick a specific cellular band or `ALL` to sweep every supported band in sequence.
   * **RF Amp (`A`), LNA (`L`), VGA (`V`):** Standard HackRF gain controls.
   * **SQ (Squelch, dBm):** Fast RSSI pre-squelch threshold. During auto-scan, empty channels below `SQ` are skipped rapidly, while active carriers dwell long enough to lock sync and decode broadcast blocks.
2. **Channel & Frequency Sync (Row 2)**
   * Editing the channel number (`ARFCN` / `UARFCN` / `EARFCN` / `GSCN`) automatically updates the downlink frequency and paired uplink frequency (and vice versa). Manual tuning automatically pauses scanning.
3. **List Tools & Status Bar (Rows 3–4)**
   * **Sort:** Re-orders the discovered cells list (e.g., by `Age`, signal level, or channel number).
   * **Log (`Log:N` / `Log:Y`):** Enables/disables automatic CSV logging to `/LOGS/` on the SD card.
   * **Clear:** Clears the current discovered-cells list.
   * **Status Bar & Signal Meter:** Live sync stage (`SRCH`, lock stage, live signal level, CFO/PCI), paired with a peak-hold signal bar.
4. **Discovered Cells List (`RecentEntriesView`)**
   * Shows up to 32 discovered cells, updated in-place when re-seen.
   * **Color Coding:**
     * **Green:** Recently seen (≤ 15 s) with full broadcast decode (SI3/SI4 or MIB).
     * **Cyan:** Recently seen (≤ 15 s) with physical sync lock (`SCH` / `SSS` / `PSC`).
     * **Grey:** Stale entry (> 60 s since last update).
5. **Cell Detail / Lock View**
   * Selecting any row locks onto that cell's frequency, pauses scanning, and displays all decoded parameters plus a live signal meter for direction finding.
   * **Log CSV:** Manually appends the currently locked cell to the SD card CSV log.
   * **Unlock / Scan:** Returns to the list and immediately resumes scanning.
   * **Back:** Returns to the list while staying in manual mode.

---

## 2G GSM — `GSM Scan`

Decodes GSM 04.08 Layer 1/2/3 broadcast control channels (**FCCH -> SCH -> BCCH**) using GMSK demodulation, 16-state ($K=5$) Viterbi decoding, and 40-bit Fire code CRC verification.

### Supported Bands

| Band | ARFCN Range | Downlink (MHz) | Uplink (MHz) |
|------|-------------|----------------|--------------|
| `E900` (E-GSM 900) | 0–124, 975–1023 | 925.2 – 960.0 | 880.2 – 915.0 |
| `D1800` (DCS 1800) | 512–885 | 1805.2 – 1879.8 | 1710.2 – 1784.8 |
| `G850` (GSM 850) | 128–251 | 869.2 – 893.8 | 824.2 – 848.8 |
| `P1900` (PCS 1900) | 512–810 | 1930.2 – 1989.8 | 1850.2 – 1909.8 |
| `ALL` | All of the above | — | — |

### Specific Controls & Features
* **Dwell (`Dw 1–9s`):** Maximum dwell time on an active BCCH carrier before advancing to the next ARFCN.
* **Automatic Neighbor Queue:** Neighbor ARFCNs decoded from **SI2 / SI2bis / SI2ter** are automatically prioritized during auto-scan so nearby cells are found faster.
* **Main List Columns:** `CH` (ARFCN) | `PLMN` (`MCC-MNC`) | `LAC` | `CID` (Cell ID) | `RSSI` | `AG` (Age).
* **Detail View:**
  * Band, ARFCN, Downlink & Uplink MHz
  * `MCC`, `MNC`, `LAC`, `Cell ID (CI)`
  * `BSIC` (`NCC` / `BCC`), live TDMA **Frame Number (`FN`)**
  * `RSSI`, `SNR`, `CFO` (Hz / ppm)
  * Cell parameters: `RXLEV-ACCESS-MIN`, `MS-TXPWR-MAX-CCH`, `GPRS`, `CBCH`, `ATT`, `PWRC` flags
  * **Neighbor ARFCN List + `Jump NB` -> `Tune`:** Pick any decoded neighbor cell and jump directly to it.

### CSV Log (`/LOGS/GSM_SCAN.CSV`)
```csv
timestamp,band,arfcn,freq_mhz,mcc,mnc,lac,cid,bsic,rssi_dbm
```

---

## 3G UMTS / WCDMA — `3G UMTS Scan`

Captures 3.84 Mcps WCDMA FDD downlinks at 7.68 MSPS (2 samples/chip), runs **PSCH** slot synchronization, **SSCH** frame & scrambling-code-group sync, **CPICH** Primary Scrambling Code (PSC 0–511) search, and **P-CCPCH (BCH)** convolutional decoding for **MIB**, **SIB1**, and **SIB3**.

### Supported Bands

| Band | UARFCN Range | Downlink (MHz) | Uplink (MHz) |
|------|--------------|----------------|--------------|
| `B1` (2100) | 10562 – 10838 | 2112.4 – 2167.6 | 1922.4 – 1977.6 |
| `B8` (900) | 2937 – 3088 | 927.4 – 957.6 | 882.4 – 912.6 |
| `B2` (1900) | 9662 – 9938 | 1932.4 – 1987.6 | 1852.4 – 1907.6 |
| `B5` (850) | 4357 – 4458 | 871.4 – 891.6 | 826.4 – 846.6 |
| `B4` (1700/2100) | 1537 – 1738 | 2112.4 – 2152.6 | 1712.4 – 1752.6 |
| `ALL` | All of the above | — | — |

### Specific Controls & Features
* **Step (`0.2M` / `1.0M` / `5.0M`):** Sets the UARFCN scan step (`0.2 MHz` = 1 UARFCN, `1.0 MHz` = 5 UARFCNs, `5.0 MHz` = 25 UARFCNs). Using `1.0M` or `5.0M` speeds up wide band sweeps significantly.
* **Main List Columns:** `UARFC` (UARFCN) | `PSC` (0–511) | `PLMN` (`MCC-MNC`) | `LAC` | `RSCP` | `AG` (Age).
* **Detail View:**
  * Band, UARFCN, Downlink & Uplink MHz
  * `PSC` (Primary Scrambling Code) and `SCG` (Scrambling Code Group 0–63)
  * `MCC`, `MNC`, `LAC`, `RAC`, and 28-bit `Cell ID` (when BCH MIB/SIB1/SIB3 decode)
  * Live `SFN` (System Frame Number), `STTD` flag
  * `RSCP` (dBm), `Ec/Io` (dB), `RSSI` (dBm), `SNR` (dB), `CFO` (Hz)

### CSV Log (`/LOGS/UMTS_SCAN.CSV`)
```csv
TIME,BAND,UARFCN,DL_MHZ,UL_MHZ,PSC,SCG,MCC,MNC,LAC,RAC,CELL_ID,SFN,RSCP,ECIO,RSSI,CFO_HZ
```

---

## 4G LTE — `LTE Scan`

Captures the central 6 Resource Blocks (1.4 MHz core at 1.92 MSPS, 128-point FFT) of any 1.4–20 MHz LTE carrier, locks onto **PSS** and **SSS** (detecting FDD/TDD duplex mode, Normal/Extended CP, and PCI 0–503), measures **CRS** RSRP/RSRQ, and Viterbi-decodes **PBCH (MIB)** with 16-bit CRC antenna-mask detection (1/2/4 TX ports).

### Supported Bands

| Type | Bands |
|------|-------|
| **FDD** | `B1` (2100), `B2` (1900), `B3` (1800), `B4` (AWS), `B5` (850), `B7` (2600), `B8` (900), `B12` (700), `B13` (700), `B20` (800), `B28` (700) |
| **TDD** | `B38` (2600), `B40` (2300), `B41` (2500) |
| **Multi** | `ALL` (sweeps all 14 bands) |

### Specific Controls & Features
* **Step (`0.1M` / `0.2M` / `0.5M` / `1.0M`):** Sets the EARFCN sweep increment (1, 2, 5, or 10 EARFCNs). Most LTE carriers sit on 0.1 MHz or 0.5/1.0 MHz multiples; `0.5M` or `1.0M` provides a fast initial sweep.
* **Main List Columns:** `EARFC` (EARFCN) | `PCI` (0–503) | `BW` (`1.4`–`20M`) | `TX` (`1T`/`2T`/`4T`) | `RSRP` | `RQ` (RSRQ) | `AG` (Age).
* **Detail View:**
  * Band, EARFCN, Downlink & Uplink MHz (or `TDD`)
  * `PCI`, `NID1` (0–167), `NID2` (0–2)
  * Duplex mode (`FDD`/`TDD`) and Cyclic Prefix (`Normal`/`Extended`)
  * Channel Bandwidth (`1.4` / `3` / `5` / `10` / `15` / `20 MHz` + RB count) and TX Antenna count (`1` / `2` / `4`)
  * `PHICH` duration and `Ng` (`1/6`, `1/2`, `1`, `2`)
  * Live `SFN` (0–1023), `RSRP` (dBm), `RSRQ` (dB), `RSSI` (dBm), `SNR` (dB), `CFO` (Hz)

> **Scope Note:** Because HackRF/M4 captures the central 1.92 MSPS synchronization bandwidth rather than a full 10–20 MHz PDSCH channel, `LTE Scan` decodes PSS/SSS/CRS/PBCH-MIB (physical cell identity, bandwidth, antennas, SFN, RSRP/RSRQ) and does not decode SIB1/PLMN on wideband PDSCH.

### CSV Log (`/LOGS/LTE_SCAN.CSV`)
```csv
timestamp,band,earfcn,freq_mhz,pci,duplex,cp,bw_mhz,tx_ant,sfn,rsrp_dbm,rsrq_db,snr_db
```

---

## 5G NR — `5G NR Scan`

Sweeps the official 3GPP **GSCN** (Global Synchronization Channel Number) raster for **FR1 (Sub-6 GHz)** 5G NR cells (both SA and NSA deployments), detecting the **SS/PBCH Block (SSB)**: **PSS**, **SSS** (PCI 0–1007), **PBCH DMRS** (SSB beam index), and **Polar-decoded PBCH MIB** with 24-bit CRC verification.

### Supported Bands

| Type | Bands |
|------|-------|
| **TDD / Mid-band** | `n78` (3500, default), `n77` (3700), `n41` (2500), `n40` (2300) |
| **FDD / Low & Mid** | `n28` (700), `n20` (800), `n8` (900), `n5` (850), `n71` (600), `n1` (2100), `n2` (1900), `n3` (1800), `n7` (2600), `n66` (AWS) |
| **Multi** | `ALL` (sweeps all 14 FR1 bands) |

### Specific Controls & Features
* **SCS (`Auto` / `15k` / `30k`):** Selects SSB Subcarrier Spacing (`Auto` picks the standard SCS per band—e.g. `30 kHz` on `n78`/`n77`/`n41`, `15 kHz` on low/mid FDD bands—while `15k`/`30k` forces a specific spacing and sample rate).
* **Main List Columns:** `GSCN` | `PCI` (0–1007) | `SC` (`15k`/`30k`) | `SS` (SSB Index) | `RSRP` | `RQ` (RSRQ) | `AG` (Age).
* **Detail View:**
  * Band, `GSCN`, `NR-ARFCN`, Downlink MHz
  * `PCI`, `NID1` (0–335), `NID2` (0–2)
  * `SSB SCS` and `Common SCS` (`15`/`30 kHz`), `SSB Index` and `Lmax` (`4` or `8`)
  * `k_SSB`, `DMRS Type A` position (`2` or `3`)
  * `CORESET#0` (`0–15`) and `SearchSpace#0` (`0–15`)
  * Access flags: `Cell Barred`, `Intra-Freq Reselection`, `SIB1 Present`
  * Live `SFN` (0–1023) + Half-Frame bit, `RSRP` (dBm), `RSRQ` (dB), `RSSI` (dBm), `SINR` (dB), `CFO` (Hz)

> **Scope Note:** `5G NR Scan` operates on **FR1 Sub-6 GHz** SSBs (up to ~4 GHz within HackRF's RF range) and does not cover mmWave (FR2). Like LTE, it decodes the SSB/MIB broadcast block and does not decode wideband PDSCH SIB1/PLMN.

### CSV Log (`/LOGS/NR_SCAN.CSV`)
```csv
timestamp,band,gscn,freq_mhz,nrarfcn,pci,scs_khz,ssb_idx,sfn,k_ssb,coreset0,ss0,rsrp_dbm,rsrq_db,sinr_db
```

---

## Reception & Tuning Tips

* **Use a band-appropriate antenna:** Cellular signals span 600 MHz to 3.8 GHz. A wide-band telescopic whip tuned roughly to $\lambda/4$ for the target band (e.g., ~8–9 cm for 800–900 MHz, ~4 cm for 1800–2100 MHz, ~2 cm for 3.5 GHz `n78`) makes a dramatic difference compared to a mismatched antenna.
* **Watch RF overload:** Nearby cellular towers can easily saturate the HackRF front-end. Start with **RF Amp OFF**, `LNA = 24–32`, `VGA = 20–32`, and only enable RF Amp when scanning weak/distant bands (such as `n78` at 3.5 GHz indoors).
* **Tune `SQ` for fast sweeps:** Set `SQ` ~6–10 dB above your observed empty-channel `RSSI` so the scanner skips empty channels quickly without missing weaker towers.
* **Choose larger steps first (3G/4G):** On 3G (`1.0M`/`5.0M`) and 4G (`0.5M`/`1.0M`), start with a wider step to discover active operators quickly, then refine with smaller steps if needed. On 5G NR, the GSCN raster is already sparse, so scanning a single band like `n78` or `n28` is naturally fast.
