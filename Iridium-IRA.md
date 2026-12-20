# Introduction

**Iridium IRA** is an external receiver app that decodes **IRA (Iridium Ring Alert)** frames broadcast by Iridium satellites in the **1626 MHz L-band**. These are the unencrypted paging/ring-alert messages the constellation sends in the clear, and they carry the transmitting satellite's identity and the geographic position of its spot beams.

> [!NOTE]
> This decodes only the clear IRA ring-alert channel — it does not decode voice, data or any encrypted Iridium traffic. Reception is passive.

# Controls

* **Channel** — selects which frame type / channel to listen on: **IRA** (the ring-alert channel, 1626.270833 MHz, default) or **BC1–BC4** (broadcast channels).
* **Frequency** — the tuned frequency; follows the channel selection and can be fine-tuned.
* **AMP / LNA / VGA** — gain controls.
* **Squelch** — signal threshold below which bursts are ignored.
* **Sort** — order the decoded list.
* **Log** — write the decoded frames to the SD card.
* **Clear** — empty the list.

# Display

Each decoded IRA frame appears as a list entry showing the **satellite ID (SAT)**, the **beam (BM)**, a position/flag column and the access gain. Selecting an entry shows its details, including the broadcast cell position where present.

# How it works

Iridium satellites transmit IRA frames that announce the satellite and beam and include the beam-centre position. Because Iridium is a low-earth-orbit constellation, satellites pass quickly overhead, so decodes come in bursts as a satellite rises and sets. A clear sky view and an antenna for ~1.6 GHz help considerably.

# Legal

Reception is passive and only the clear ring-alert channel is decoded. Local rules on receiving satellite transmissions still apply — check what is permitted where you are.

# Further reading

* [Iridium satellite constellation (Wikipedia)](https://en.wikipedia.org/wiki/Iridium_satellite_constellation)