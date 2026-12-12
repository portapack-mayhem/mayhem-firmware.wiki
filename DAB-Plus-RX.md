# Introduction

[DAB and DAB+](https://en.wikipedia.org/wiki/Digital_audio_broadcasting) (Digital Audio Broadcasting) are the digital radio standards that have replaced much of analogue FM broadcasting across Europe and in many other regions. Stations are bundled into an **ensemble** (multiplex) transmitted on a single VHF Band III channel; one ensemble carries several audio services plus data services. **DAB+** uses efficient HE-AAC audio, while the older plain **DAB** uses MPEG-1 Layer II (MP2).

The DAB+ RX app tunes one Band III channel, decodes the ensemble found there, lists its services and plays the one you select.

> [!IMPORTANT]
> **Only DAB+ (AAC) services can be played.** Older plain-DAB (MP2) services are detected but not decoded — the app shows `DAB (MP2) not supported`.

> [!NOTE]
> **Hardware differences.** DAB+ RX runs on HackRF One (including the H4M PortaPack) as well as on HackRF Pro, but the HackRF One build is trimmed to fit its smaller M4 memory: **no station text (DLS)** and **no SBR**, so audio is the AAC-LC core layer only (narrower high-frequency range). The **HackRF Pro** build adds the DLS station text and SBR for full audio quality.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# Controls

* **Channel (block):** A drop-down of the Band III DAB channels (5A–13F). Selecting a block tunes the receiver to that channel; the default is **11C** (220.352 MHz). The frequency field follows the block selector.
* **Service:** Once an ensemble is locked, this drop-down lists the services (stations) found in it. Pick one to listen to it. Services this build cannot play are marked and skipped; data services (EPG) are hidden.
* **AMP / LNA / VGA:** Gain controls, with an RSSI meter at the top.
* **Volume:** Audio output volume.

# Display

* **Service list** — the stations decoded from the current ensemble.
* **Dynamic label (DLS)** — the scrolling text a station sends (programme name, "now playing", announcements). Shows `(no label)` when a service sends none. *(HackRF Pro builds only.)*
* **Status / quality line** — the current state of the decoder, e.g.:
  * `waiting for subchannel` / `waiting for label` — locking onto the selected service.
  * `Audio OK` — DAB+ audio is decoding.
  * `data service, no audio` — the selected service carries data, not audio.
  * `no audio, retrying` — audio could not be decoded yet.
  * `DAB (MP2) not supported` / `audio format not supported` — the service is plain DAB or an unsupported codec.

# How DAB works (in brief)

A DAB ensemble occupies a **1.536 MHz** channel in VHF **Band III** (174–240 MHz) and uses OFDM to carry many services at once. Each service's audio sits in a *subchannel* of the multiplex; the receiver first locks the ensemble, reads the service information to learn what subchannels exist, then decodes the chosen subchannel's audio. DAB+ wraps HE-AAC audio in Reed–Solomon error correction, which is what makes it far more robust and efficient than the original MP2-based DAB.

The app decodes **one service at a time**, up to **72 CU (~96 kbit/s)**; higher-rate services are marked as unplayable and skipped.

# Settings persistence

The channel, frequency, gain and volume settings are saved to `SETTINGS/rx_dab.ini` on the SD card when **App Settings** is enabled in the global [Settings](Settings#app-settings) menu.

# Legal notice

Receiving broadcast DAB is permitted in most places, but transmitting on these frequencies is not. Check the regulations that apply in your country.

# Further reading

* [Digital audio broadcasting — Wikipedia](https://en.wikipedia.org/wiki/Digital_audio_broadcasting)
* [WorldDAB — global DAB information](https://www.worlddab.org/)