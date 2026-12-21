# Tetra RX (Tetra Scan)

The **Tetra** application (`Receive -> Tetra`, view title **Tetra Scan**) is a TETRA (Terrestrial Trunked Radio, ETSI EN 300 392-2) downlink receiver, band scanner, and signaling decoder for the PortaPack Mayhem firmware.

It demodulates π/4-DQPSK TMO (Trunked Mode Operation) base-station downlinks (18 ksym/s, 36 kbps, 25 kHz channel spacing), automatically scans standard TETRA frequency bands, decodes broadcast synchronization and MAC/SYSINFO data, and monitors unencrypted CMCE call/SDS signaling in real time.

> **Note:** This app decodes TETRA downlink control and clear-text signaling metadata only. It does **not** decode voice audio (ACELP) and cannot decrypt air-interface encrypted (TEA) traffic.

---



![Tetra RX App](https://private-user-images.githubusercontent.com/1985796/618255515-ae7fc206-677c-46d4-9b76-dab1b26ee2ae.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3ODM1OTAwNjEsIm5iZiI6MTc4MzU4OTc2MSwicGF0aCI6Ii8xOTg1Nzk2LzYxODI1NTUxNS1hZTdmYzIwNi02NzdjLTQ2ZDQtOWI3Ni1kYWIxYjI2ZWUyYWUucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI2MDcwOSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNjA3MDlUMDkzNjAxWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTZmMTJkNzYzYWFkMzc3MjE0NjYwNDRiMzAxNzZiYzVlOTlkZjA0ZmYzZGZjM2ZmOWZjMGRhZTNhYmM0MTEyZiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmcmVzcG9uc2UtY29udGVudC10eXBlPWltYWdlJTJGcG5nIn0.jp36udqO4g_RSeNvLjbNRLLLKLn2zSZQ-fAo26uYJSY)

## Quick Start

1. Attach an antenna suitable for the target band (typically 380–470 MHz UHF or 850 MHz).
2. Open **Receive -> Tetra**.
3. Select a target **Band** (e.g., `E390` for European public safety / BOS / EDR, or `C420` for commercial TETRA) and **Step** raster (`12.5` covers both standard and +12.5 kHz offset channels).
4. Set **Mode** to `Scan` (or press **Scan**), adjust **LNA / VGA** and **SQ** (squelch threshold) for your noise floor, and wait for active base stations to populate the list.
5. Select any discovered cell in the list to lock onto its frequency and open the **Cell Detail View** with live counters, signal meter, and CMCE traffic console.

---

## Supported Bands & Channel Rasters

| Band | Downlink (MHz) | Uplink (MHz) | Duplex | Typical Allocation |
|------|----------------|--------------|--------|--------------------|
| `E390` | 390.0000 – 395.0000 | 380.0000 – 385.0000 | -10 MHz | European Emergency / Public Safety (BOS, EDR, Airwave) |
| `E395` | 395.0000 – 400.0000 | 385.0000 – 390.0000 | -10 MHz | Public Safety / Government Extension |
| `C420` | 420.0000 – 430.0000 | 410.0000 – 420.0000 | -10 MHz | Civil / Commercial TETRA (rail, airports, utilities) |
| `C460` | 460.0000 – 470.0000 | 450.0000 – 460.0000 | -10 MHz | UHF Commercial TETRA |
| `T850` | 851.0000 – 870.0000 | 806.0000 – 825.0000 | -45 MHz | 800 MHz TETRA |
| `ALL` | Sweeps `E390` -> `E395` -> `C420` -> `C460` | — | — | Multi-band UHF sweep |

### Step / Raster Options

| Option | Step | Offset | Channel Centers |
|--------|------|--------|-----------------|
| `25k` | 25 kHz | 0 kHz | `.0000`, `.0250`, `.0500`, `.0750` MHz |
| `25+` | 25 kHz | +12.5 kHz | `.0125`, `.0375`, `.0625`, `.0875` MHz (common European ETSI raster) |
| `12.5` | 12.5 kHz | 0 kHz | Scans both `25k` and `25+` channel centers (default) |

---

## Main Scanner View Controls

### Header Rows

* **Row 1 — Mode, Band & RF Controls**
  * **Mode (`Scan` / `Man`):** Switches between automatic band scanning and manual tuning.
  * **Band (`E390` / `E395` / `C420` / `C460` / `T850` / `ALL`):** Selects the frequency band to sweep.
  * **RF Amp (`A`):** Enables or disables the HackRF 14 dB RF preamplifier.
  * **LNA (`L`):** IF/LNA gain (0–40 dB in 8 dB steps).
  * **VGA (`V`):** Baseband gain (0–62 dB in 2 dB steps).
  * **SQ:** Channel-power pre-squelch threshold in dBFS (`-90` to `-5` dB, default `-48` dB). During `Scan`, channels below `SQ` are skipped quickly (~200 ms), while active carriers dwell long enough to acquire TETRA sync and `LA`.
* **Row 2 — Frequency & Lock**
  * **Frequency Field:** Displays the active downlink frequency and allows direct manual tuning (automatically switches to `Man` mode when edited).
  * **Uplink / Band Readout (`U:xxx.xx BAND`):** Shows the paired uplink frequency and band name (or `Manual Band` if tuned outside predefined bands).
  * **Lock / Scan Button:** Toggles between active scanning (`Lock` stops on the current frequency) and resuming the sweep (`Scan`).
* **Row 3 — List & Logging Tools**
  * **Sort (`Age` / `Lvl` / `Frq`):** Sorts discovered cells by most recently seen, strongest channel level (`DB`), or frequency.
  * **Step (`25k` / `25+` / `12.5`):** Sets both the scanner raster and the manual frequency tuning step.
  * **Log (`Log:N` / `Log:Y`):** Enables/disables automatic CSV logging to SD card whenever a new cell is discovered or its Location Area (`LA`) is decoded.
  * **Clear:** Clears the current discovered-cells list.
  * **Cell Counter (`C:N`):** Number of discovered TETRA channels currently in the list (up to 32 entries).
* **Row 4 — Live Status & Signal Meter**
  * **Status Text:** Shows mode (`SC` = scanning, `LK` = locked), current channel power (`dB`), band, valid sync count (`S:`), or active `SYNC MCC-MNC` when locked onto a carrier.
  * **Signal Bar:** Real-time channel power bar (`-96` to `0` dBFS) with peak-hold marker.

### Discovered Cells Table

| Column | Description |
|--------|-------------|
| `FREQ` | Downlink carrier frequency in MHz (4 decimal places, e.g., `390.0125`) |
| `MCC` | Mobile Country Code (10-bit, decoded from BSCH `SCH/S`) |
| `MNC` | Mobile Network Code (14-bit, decoded from BSCH `SCH/S`) |
| `LA` | Location Area code (14-bit, decoded from `SYSINFO/BCAST` on `SCH/H` or `DNB`) |
| `DB` | Channel signal level in dBFS (`-96` to `0`) |
| `AG` | Age since the cell was last seen (`s` / `m`) |

**Row Color Coding:**
* **Green:** Seen within the last 20 seconds and full broadcast info (`SCH/H` / `LA`) decoded.
* **Cyan:** Seen within the last 20 seconds with `SCH/S` sync (`MCC` / `MNC` / `BCC`) decoded.
* **Grey:** Not seen for more than 60 seconds.

---

## Cell Detail / Lock View

Selecting any row from the list stops the scanner, tunes and locks onto that channel, resets the baseband PLL/sync state, and opens the **Cell Detail View** (RF controls remain accessible on the top bar):

* **Header:** Downlink frequency (MHz), paired Uplink frequency (MHz), and Band.
* **Network Line:** `MCC`, `MNC`, and **BCC** (Base Station Color Code, 6-bit).
* **Cell / Frame Line:** `LA` (Location Area), `TS` (Timeslot 0–3), `FN` (TDMA Frame Number 1–18), and `ENC` (`Y` = air-interface encryption enabled, `N` = clear).
* **PDU / Level Line:** Latest decoded MAC PDU type (`MAC-RESOURCE`, `MAC-FRAG`, `SYSINFO/BCAST`, `MAC-U-SIGNAL`) and live channel level (`DB`).
* **Counters Line:**
  * `Syn:` Total synchronization burst candidates received from baseband
  * `V:` Valid `SCH/S` (BSCH) blocks passing CRC-16
  * `H:` Valid `SCH/H` half-slot blocks passing CRC-16
  * `D:` Downlink Normal Bursts (`DNB`) received
  * `E:` Sync training sequence bit errors on the latest burst
* **Live Signal Bar:** Full-width `-96` to `0` dBFS bar with peak hold.
* **Live CMCE Traffic Console:** Scrolling log of unencrypted **CMCE** signaling PDUs decoded from `DNB` (`SCH/F` and `SCH/HD`) bursts, including:
  * Call control events: `SETUP`, `CALL PROCEEDING`, `ALERTING`, `CONNECT`, `CONNECT ACK`, `TX GRANTED`, `TX CEASED`, `TX WAIT`, `TX CONTINUE`, `TX INTERRUPT`, `DISCONNECT`, `RELEASE`, `INFO`, `STATUS`, `SDS DATA`, `FACILITY`, `CALL RESTORE`.
  * Associated **Call ID** (`ID:`) and **Calling SSI** (`SSI:`) when present in unencrypted `MAC-RESOURCE` PDUs.
* **Action Buttons:**
  * **Log CSV:** Appends the currently locked cell snapshot to `/LOGS/TETRA_SCAN.CSV`.
  * **Unlock:** Returns to the main list and immediately resumes scanning on the next channel.
  * **Back:** Returns to the main list while remaining locked in manual mode.

---

## Logging & Persistent Settings

### CSV Log File

When logging is enabled (`Log:Y`) or **Log CSV** is pressed in Detail View, entries are appended to:

```text
/LOGS/TETRA_SCAN.CSV
```

CSV header format:

```csv
timestamp,band,freq_mhz,ul_mhz,mcc,mnc,bcc,la,enc,pdu,db
```

### Saved Settings

User preferences (`mode`, `band`, `step`, `sort`, `log`) are saved automatically via `SettingsManager` under `rx_tetra` (`SETTINGS/rx_tetra.ini` on SD card).

---

## Technical Pipeline

* **Baseband (Cortex-M4, image tag `PTET`):**
  * Sampling rate: `3.072 MSPS` -> two-stage decimation (`taps_25k0_tetra_decim_0` / `taps_25k0_tetra_decim_1`, Fs/4-shifted) -> `48 kSPS` channel IQ.
  * Symbol timing recovery: Gardner timing error detector locked to `18,000 sym/s` (36 kbps).
  * Demodulation: Differential π/4-DQPSK with carrier PLL and automatic sync/PLL reset on channel change.
  * Burst detection: Extended synchronization training sequence (`Y` sync, 38 bits) for Downlink Synchronization Bursts (`BSCH` / `SCH/S` + `SCH/H`) and normal/extended training sequences (`N` / `P`, 22 bits) for Downlink Normal Bursts (`DNB`).
* **Protocol Decoding (Cortex-M0):**
  * TETRA LFSR descrambling (`SCRAMB_INIT_BSCH` for sync bursts; `MCC`/`MNC`/`BCC`-derived seed for DNB).
  * Block de-interleaving (`a = 11`, `101`, `103`), RCPC 2/3 depuncturing, Viterbi decoding, and ITU-T CRC-16 verification.

---

## Reception Tips

* **Set `SQ` just above your noise floor:** Watch the live `dB` value on an empty frequency (typically `-65` to `-55` dB) and set `SQ` ~6–10 dB higher (e.g., `-50` to `-45` dB) so empty channels skip at ~5 channels/sec while real towers hold for sync.
* **Speed up European sweeps:** Most European public safety TETRA networks (BOS, EDR, Airwave) use the +12.5 kHz raster (`25+`). Selecting `25+` doubles scan speed compared to `12.5` once you know your local raster.
* **Avoid RF overload:** In urban areas with strong nearby transmitters, leave **RF Amp OFF** and keep `LNA` around `16–32 dB` and `VGA` around `16–32 dB` for clean π/4-DQPSK constellation lock.
