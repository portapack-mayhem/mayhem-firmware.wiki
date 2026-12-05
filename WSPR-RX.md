# Introduction

[WSPR](https://en.wikipedia.org/wiki/WSPR_(amateur_radio_software)) (Weak Signal Propagation Reporter, pronounced "whisper") is a low-power amateur-radio beacon mode created by Joe Taylor, K1JT, for studying radio propagation. Each transmission lasts just under two minutes and carries only three things: the sender's **callsign**, their **Maidenhead grid locator** and their **transmit power in dBm**. The signal is extremely narrow and can be decoded far below the noise floor, so even a few milliwatts can be heard across the world. Reports are normally uploaded to [WSPRnet](https://www.wsprnet.org/).

The WSPR RX app receives one amateur band at a time, decodes the WSPR beacons heard in that two-minute window and lists the stations with their grid, power and signal-to-noise ratio.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# Controls

* **Band:** A drop-down of the amateur WSPR bands (see the table below). Selecting one tunes the receiver to that band's standard WSPR dial frequency; `---` means no band is selected.
* **Frequency:** The dial frequency. It follows the band selector but can also be set by hand.
* **AMP / LNA / VGA:** Gain controls, with an RSSI/channel meter at the top right of the radio row.
* **RX RESTART:** Starts a fresh capture session on the baseband (use it after changing band or antenna, or to resync).
* **CLEAR LIST:** Empties the station list.

# Bands

| Band | Dial frequency |
|------|----------------|
| 160 m | 1.836600 MHz |
| 80 m | 3.568600 MHz |
| 60 m | 5.287200 MHz |
| 40 m | 7.038600 MHz |
| 30 m | 10.138700 MHz |
| 20 m | 14.095600 MHz |
| 17 m | 18.104600 MHz |
| 15 m | 21.094600 MHz |
| 12 m | 24.924600 MHz |
| 10 m | 28.124600 MHz |
| 6 m | 50.293000 MHz |

These are the standard WSPR dial (USB) frequencies; the WSPR audio sub-band sits about 1.4–1.6 kHz above the dial. 20 m (14.0956 MHz) is usually the most active.

# Display

A status line shows **WAIT** between transmission windows and **DECODING** while a window is being processed. Each decoded beacon adds or updates a row in the station table:

| Column | Meaning |
|--------|---------|
| CALL | Sender's callsign |
| N | Number of times this station has been heard this session |
| GRID | Maidenhead grid locator (e.g. `JO53`) |
| PWR | Reported transmit power in dBm |
| SNR | Signal-to-noise ratio of the decode (dB) |

The most recent decode is also shown on a `LAST <call> <grid> <power>dBm` line; until the first report arrives the list shows **No reports yet**.

# Timing and clock

WSPR transmissions are strictly aligned to even UTC minutes and each lasts ~110.6 s, so the decoder works in two-minute windows. For reliable decoding the PortaPack's **clock must be set accurately** (via GPS or by hand) — if the clock is off by more than a second or two, windows will not line up and nothing decodes.

# Protocol details

WSPR is a 4-FSK mode at ~1.4648 baud with ~5.86 Hz tone spacing, occupying only about 6 Hz of bandwidth inside a 200 Hz sub-band. A message packs the callsign, 4-character grid and power into 50 bits, adds convolutional FEC and is sent over 162 symbols in one two-minute slot. The app runs the radio at a wide sample rate and lets the baseband narrow down to the 1.4–1.6 kHz WSPR sub-band for the decoder.

# Settings persistence

The band, frequency and gain settings are saved to `SETTINGS/rx_wspr.ini` on the SD card when **App Settings** is enabled in the global [Settings](Settings#app-settings) menu.

# Further reading

* [WSPR — Wikipedia](https://en.wikipedia.org/wiki/WSPR_(amateur_radio_software))
* [WSPRnet — report database and map](https://www.wsprnet.org/)