**Wi-Fi Scanner** (in-app title **Wi-Fi RX**) is an external receive app that passively scans the 2.4 GHz Wi-Fi band and lists the access points it hears, decoded from their beacon frames.

# Where to find it

**Receive → Wi-Fi Scanner**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3509](https://github.com/portapack-mayhem/mayhem-firmware/pull/3509)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Quick start

1. Fit a 2.4 GHz antenna.
2. Open **Receive → Wi-Fi Scanner**. It starts hopping across channels 1–13 automatically.
3. Access points appear as they are heard. Press **Stop** to hold on the current channel, or pick a channel manually.
4. Select an entry to see full details.

# Controls

* **Channel:** **ALL** (auto-hop 1–13) or a fixed channel.
* **AMP / LNA / VGA:** Gain.
* **Scan / Stop:** Start channel hopping or lock to the current channel.
* **Sort:** Order the list by Level, Channel or Age.
* **Log:** Toggle CSV logging on or off.
* **Clear:** Empty the list.

# Access-point list

Columns: **CH**, **SSID**, **SEC** (security), **DB** (signal), **AG** (age). Up to 40 access points. Hidden networks are shown as `<Hidden SSID>`.

# Detail view

Per access point: SSID, BSSID, channel and frequency, 802.11 generation flags (b / n / ac / ax), security (Open, WEP, WPA, WPA2, WPA2-Enterprise, WPA/WPA2, WPA2/WPA3, WPA3-SAE) with WPS and probe flags, beacon interval and RSSI, with a signal-strength bar.

# Logging

With **Log** set to **Y**, each access point is written to `/LOGS/WIFI_BEACON.CSV` (timestamp, channel, frequency, BSSID, SSID, security, RSSI, beacon interval).

# Notes

* The app is a passive scanner: it only receives and decodes 802.11b (1 Mbps DSSS) beacon frames to discover access points. It does not capture traffic, handshakes or clients, and it does not transmit.
* 2.4 GHz only (channels 1–13); it does not cover the 5 GHz band.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [External apps informations](External-apps-informations)
* [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues)