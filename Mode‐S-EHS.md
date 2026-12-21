# Mode-S EHS (Autopilot, Upper-Air Weather & ACAS/TCAS)

## Overview

**Mode-S EHS** (`Receive -> Mode-S EHS`) is a 1090 MHz Mode-S Enhanced Surveillance (EHS), Comm-B, and ACAS/TCAS receiver for PortaPack Mayhem. Unlike standard ADS-B receivers that mainly focus on position and callsign, this app decodes radar-interrogated **Comm-B registers**, **ADS-B Target State & Status**, and **ACAS/TCAS** frames to extract:

- **Autopilot intent:** MCP/FCU & FMS selected altitude, altimeter QNH setting, selected heading, and active autopilot modes (`AP`, `VNAV`, `LNAV`, `ALT HOLD`, `APP`).
- **Flight kinematics:** Ground Speed (`GS`), True Airspeed (`TAS`), Indicated Airspeed (`IAS`), Mach number, True Track, Magnetic Heading, Roll angle, and Barometric/Inertial Vertical Rate.
- **Upper-air weather (Meteorology):** Outside/Static Air Temperature (`OAT`), ISA temperature deviation, and upper-air wind vector (direction FROM and speed in knots) — either directly from **BDS 4,4** or derived in real time from **BDS 5,0 + BDS 6,0**, aggregated into a live multi-layer **Upper-Air Sounding Profile**.
- **ACAS / TCAS surveillance:** Sensitivity Level (`SL`), TCAS operating mode (`RI`), and live **Resolution Advisory (RA)** alerts with maneuver sense and threat identification.

It reuses the standard `PADR` (`ADS-B RX`) 1090 MHz baseband processor (2.0 MSPS, 2.5 MHz bandwidth) with 24-bit ICAO address validation via AP/CRC cross-checking.

---

## Supported Downlink Formats & Registers

| Format / Register | Description | Decoded Data |
| :--- | :--- | :--- |
| **DF 17 / 18** (`TC 1–4, 9–18, 19`) | ADS-B Extended Squitter | Verified ICAO24, Callsign, Barometric Altitude, Ground Speed, True Track, Vertical Rate |
| **DF 17 / 18** (`TC 29, Subtype 1`) | ADS-B Target State & Status | MCP/FMS Selected Altitude, QNH (hPa), Selected Heading, `AP`/`VNAV`/`LNAV`/`ALT`/`APP`/`TCAS` flags |
| **DF 17 / 18** (`TC 28, Subtype 2`) | 1090ES ACAS RA Broadcast | Active TCAS Resolution Advisory (`ARA`, `RAC`, `RAT`, `MTE`, Threat ICAO or Range/Bearing) |
| **DF 11** | Mode-S All-Call Reply | Verified ICAO24 registration |
| **DF 20 / 21 — BDS 2,0** | Aircraft Identification | 8-character Callsign |
| **DF 20 / 21 — BDS 4,0** | Selected Vertical Intention | MCP/FCU & FMS Selected Altitude, Barometric QNH, `VNAV`/`ALT`/`APP` modes, Target Source |
| **DF 20 / 21 — BDS 5,0** | Track and Turn Report | Roll Angle, True Track, Ground Speed (`GS`), Track Rate, True Airspeed (`TAS`) |
| **DF 20 / 21 — BDS 6,0** | Heading and Speed Report | Magnetic Heading (`HDG`), Indicated Airspeed (`IAS`), Mach Number, Baro & Inertial Vertical Rate |
| **DF 20 / 21 — BDS 4,4** | Meteo Routine Air Report (MRAR) | Direct Wind Speed/Direction, Static Air Temp (`OAT`), Static Pressure, Turbulence, Humidity |
| **DF 20 / 21 — BDS 3,0** | ACAS Active Resolution Advisory | Active TCAS RA (`ARA`, `RAC`, `RAT`, `MTE`, Threat ID) |
| **DF 0 / DF 16** | Air-to-Air ACAS Surveillance | ACAS Sensitivity Level (`SL 0–7`), Reply Info (`RI`), Altitude, and `DF 16` `VDS 3,0` RA |

> **Note:** Comm-B replies (`DF 20 / 21`) are **Ground-Initiated Comm-B (GICB)** — aircraft transmit them when interrogated by a Mode-S EHS ground radar (widely active across Europe and busy terminal areas). `DF 17` `TC 29` autopilot broadcasts do not require radar interrogation. Direct `BDS 4,4` weather reports are only transmitted in regions where ATC radars specifically interrogate `BDS 4,4`.

---

## Controls & Main Screen

### Header Controls
- **Row 0:**
  - **`LNA` / `VGA` / `AMP`:** RF gain controls (RF Amp defaults to **ON** on first launch for optimal 1090 MHz reception).
  - **`RSSI` bar:** Live 1090 MHz signal level.
  - **Activity dots (right):** Top dot flashes on any valid Mode-S frame; bottom (cyan) dot flashes when an EHS / Comm-B / TC 29 / ACAS frame is decoded.
- **Row 1:**
  - **Status counter:** `AC:<total> EHS:<with EHS> WX:<with weather>`. Turns **red** (`AC:<n> RA:<n> WX:<n>`) if any aircraft reports an active ACAS/TCAS Resolution Advisory.
  - **`MV:` (`-30` to `+30`, default `+5`):** Local **Magnetic Variation (Declination)** in degrees (East positive, West negative). Set this to your local magnetic declination so Magnetic Heading (`BDS 6,0`) is accurately converted to True Heading for wind vector calculation.
- **Row 2:**
  - **Sort selector (`EHS` / `ALT` / `AGE`):**
    - `EHS`: Prioritizes Active RA -> Weather -> EHS -> ADS-B only, then newest.
    - `ALT`: Highest altitude first.
    - `AGE`: Most recently updated first.
  - **`WX Prof`:** Opens the **Upper-Air Sounding** view.
  - **`Log:N` / `Log:Y`:** Toggles automatic CSV logging to SD card.
  - **`Clear`:** Clears all tracked aircraft and counters.

### Aircraft List Columns

| Column | Meaning |
| :--- | :--- |
| **`CALL/ID`** | Aircraft callsign (or 6-digit hex ICAO24 if callsign not yet received) |
| **`FL`** | Current barometric Flight Level (hundreds of feet, e.g. `360` = 36,000 ft) |
| **`MCP`** | Autopilot MCP/FCU selected Flight Level (compare with `FL` to spot climbs/descents) |
| **`OAT`** | Outside / Static Air Temperature in °C |
| **`WIND`** | Wind direction **FROM** (degrees true) / speed in knots (e.g. `275/48`) |
| **`AG`** | Seconds since last received frame (entries expire after `180 s`) |

**Row Color Coding:**
- **Red:** Active ACAS/TCAS Resolution Advisory (`RA`).
- **Green:** Upper-air weather (`OAT` and/or `WIND`) decoded.
- **Cyan:** Mode-S EHS / Autopilot / Comm-B data received.
- **White:** ADS-B / Mode-S basic frame received (waiting for Comm-B).
- **Grey:** Stale (`> 30 s` without update).

---

## Aircraft Detail View

Select any aircraft from the main list to open its live cockpit & weather dashboard:

- **Header:** Callsign, 24-bit ICAO hex, Squawk (`SQ:`), received register badges (`BDS: 40 50 60 44 ACAS T29`), and EHS packet count (`H:`).
- **`AUTOPILOT (BDS40/TC29)`:**
  - `ALT`, `MCP`, and `F:` (FMS target FL).
  - `QNH` (barometric altimeter setting in `hPa`) and `SHDG` (selected heading).
  - `MD:` active modes (`AP`, `VN` = VNAV, `LN` = LNAV, `ALT` = Altitude Hold, `APP` = Approach, `TCAS`) and target source (`S: UNK / A/C / MCP / FMS`).
- **`FLIGHT (BDS50/BDS60)`:**
  - `GS`, `TAS`, `IAS` (kt), and `M` (Mach number).
  - `TK` (True Track), `HD` (Magnetic Heading), `R` (Roll angle in degrees, `+` right / `-` left), and `VR` (Vertical Rate in ft/min).
- **`UPPER-AIR WEATHER`:**
  - `OAT` (°C), **ISA deviation** (`ISA+x.x` / `ISA-x.x`), and source tag (`[EHS]` derived vs `[B44]` direct sensor).
  - `WIND` (blowing FROM deg / kt) and source tag.
  - Static Pressure (`P: hPa`), Turbulence (`TURB: NIL / LGT / MOD / SEV`), and Humidity (`HUM: %`) when `BDS 4,4` is available.
- **ACAS / TCAS Status Line:**
  - **Normal (cyan):** `ACAS SL:<0..7>` with operating mode (`STBY`, `TA-ONLY`, `V-RA`, `VH-RA`) or `ACAS: TCAS OP` (from `TC 29`).
  - **Active RA (red):** `RA:` maneuver (`CLMB`, `DESC`, `!CLM`, `!DSC`, `+` increased rate, `REV` reversal, `X` crossing, `MULTI`), complements (`!BLW`, `!ABV`), and threat identity (`T:<ICAO24>` or `R:<NM> B:<deg>`).
  - **Cleared RA (yellow):** `ACAS RA: CLEAR` (`RAT = 1`).
- **Buttons:** `Log CSV` (writes an immediate snapshot of the selected aircraft) and `Back`.

---

## Upper-Air Sounding View (`WX Prof`)

Press **`WX Prof`** to view a live vertical atmospheric sounding aggregated from all recent aircraft (`age <= 90 s`):

- **`SFC QNH`:** Mean QNH (`hPa`) reported by low-altitude aircraft (`< 12,000 ft`), plus the total count of aircraft contributing weather data (`WX:`).
- **6 Altitude Layers:** `FL00-09`, `FL10-17`, `FL18-25`, `FL26-31`, `FL32-36`, `FL37+`.
- For each layer, displays mean **`OAT`** (°C), mean **`ISA`** deviation, vector-averaged **`WIND`** (`FROM deg/kt`), and aircraft sample count **`N`**.

---

## How Upper-Air Weather Is Derived (EHS Physics)

When direct `BDS 4,4` reports are not broadcast, the app computes weather from paired **BDS 5,0** and **BDS 6,0** replies received within 20 seconds of each other:

1. **Static Air Temperature (`OAT`):** Computed from the local speed of sound `a = TAS / M`:
   ```text
   T_K = (TAS / (38.968 * M))^2
   OAT = T_K - 273.15 °C
   ```
   *(Calculated when `TAS >= 140 kt` and `Mach >= 0.28`.)*
2. **Wind Vector:** Computed from the velocity triangle `W = V_GS - V_TAS` using True Track (`BDS 5,0` or `TC 19`) and True Heading (`HDG_mag + MV` from `BDS 6,0`), filtered to wings-level flight (`|Roll| <= 5°`) to avoid turn-induced heading bias.

---

## CSV Logging

When enabled (`Log:Y`) or triggered via **`Log CSV`** in the Detail View, observations are appended to:

```text
/LOGS/EHS_WX.CSV
```

Columns:
```text
timestamp,icao,callsign,alt_ft,mcp_ft,qnh_hpa,gs_kt,tas_kt,ias_kt,mach,hdg,trk,roll,vr_fpm,oat_c,wind_dir,wind_kt,src,acas_sl,acas_ara,acas_thr
```

---

## Tips for Best Results

- **Antenna:** Use a dedicated **1090 MHz** antenna (or a telescopic whip set to ~6.5 cm) with clear sky visibility.
- **Gain:** Keep `AMP` enabled and adjust `LNA` / `VGA` (typically `LNA 32`, `VGA 32–40`) so nearby aircraft do not saturate the receiver.
- **Set `MV:` for your location:** Look up your local magnetic declination (e.g. `+5` for Central Europe, `0` for UK/Western Europe, `-14` for US East Coast, `+13` for US West Coast) — an inaccurate `MV` introduces a false crosswind component proportional to airspeed.
- **Settings persistence:** `LNA`, `VGA`, `AMP`, `MV`, sort order, and logging state are saved automatically in `SETTINGS/rx_ehs.ini`.
