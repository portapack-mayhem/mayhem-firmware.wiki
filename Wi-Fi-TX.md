**Wi-Fi TX** is an external transmit app that broadcasts 802.11b Wi-Fi **beacon frames** on the 2.4 GHz band, advertising one or more network names (SSIDs). Nearby devices then list those names as available Wi-Fi networks. It is an SSID-spam / beacon generator.

> [!WARNING]
> Transmitting fake Wi-Fi beacons can disrupt other users and is regulated. Use it only on equipment and in an environment you are responsible for, and know your local laws.

# Where to find it

**Transmit → Wi-Fi TX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3512](https://github.com/portapack-mayhem/mayhem-firmware/pull/3512)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Controls

* **Channel:** A fixed 2.4 GHz channel (CH01–CH13) or **ALL** to hop across channels 1–13.
* **TX / AMP:** Transmit gain and RF amplifier.
* **Mode:** **Manual SSID** (a single name you type) or **File 1s Rot** (cycle through SSIDs from a `.TXT` file, one name per line, one per second).
* **Edit SSID:** Type the network name to broadcast (default `Mayhem-WiFi`).
* **Load TXT:** Pick a text file of SSIDs for File mode.
* **START / STOP.**

# Notes

* Beacons are sent as 802.11b (1 Mbps DSSS) with a random BSSID and are advertised as WPA2-PSK. The app only broadcasts beacons — it does not run a working access point, and devices cannot connect to it.
* It behaves the same on HackRF One and HackRF Pro.

# Related wiki pages

* [BLESpam](BLESpam)
* [Wi-Fi Scanner](Wi-Fi-Scanner)
* [External apps informations](External-apps-informations)