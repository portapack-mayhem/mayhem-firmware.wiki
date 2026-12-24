<img width="800" height="564" alt="meteor-m2en" src="https://github.com/user-attachments/assets/6e6710e5-e036-4a98-98cd-fea26e48b5d5" />

**Meteor LRPT** (menu name **LRPT RX**) is an external receive app for the **Meteor-M N2-3** and **N2-4** weather satellites. It decodes their **LRPT** (Low Rate Picture Transmission) downlink near **137 MHz**, shows the image live on the screen and can save it as a full-size BMP on the SD card.

# Where to find it

**Receive → LRPT RX**

> [!NOTE]
> The app is included since firmware **3.0.0** ([#3421](https://github.com/portapack-mayhem/mayhem-firmware/pull/3421)). Its `.ppma` file in `/APPS` must match the running firmware version.

# Quick start

1. Connect a 137 MHz antenna and check the pass time and the current downlink frequency of the satellite.
2. Open **Receive → LRPT RX** and select **137.900** or **137.100** MHz.
3. Leave the mode on **72k** unless the satellite is currently transmitting in 80k.
4. Press **Start** to record. The live image is shown with or without recording.
5. Adjust the gain until **CAR**, **VIT** and **SYN** turn green.
6. Press **Stop** at the end of the pass.

# Controls

* **Frequency:** 137.900 or 137.100 MHz.
* **AMP / LNA / VGA:** Gain controls. See [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues).
* **Start / Stop:** Starts and stops the BMP recording.
* **Composite:** Selects which image channels are shown as red, green and blue. The choice is saved.
  * **221**, **321**, **123:** Three-channel composites, digits in the order red, green, blue.
  * **Ch 1 – Ch 6:** A single channel in greyscale.
* **Mode:** **72k** (default at every start) or **80k** (experimental, see below).

# Status display

| Indicator | Meaning |
|---|---|
| **CAR** | Carrier lock |
| **VIT** | Viterbi (code) lock |
| **SYN** | Frame lock |
| **MRK** | Interleaver markers found (80k only) |
| **Hz** | Frequency offset, including Doppler shift |
| **BER** | Bit error rate in percent |
| **F** | Frames received |
| **C** | Frames with errors that were corrected |
| **X** | Frames that could not be corrected and were dropped |
| **O** | Frames dropped because no buffer was free |
| **S** | Blocks lost because the SD card was too slow (80k only) |
| **B** | Fill level of the deinterleaver in percent (80k only) |

The indicators turn green when locked. A constellation diagram is shown on the right.

The image is scaled to the width of the screen. When the preview area is full, it continues from the top again.

# Recording

* Files are saved as `/LRPT/LRPT_<timestamp>.BMP`: 24-bit colour, 1568 pixels wide.
* The recording uses the selected composite. The raw data stream is not saved, so other channels cannot be recovered afterwards.
* The file is updated regularly during the pass, so an interrupted recording can still be opened.
* Missing parts of the image are filled with black.

# 80k mode

> [!WARNING]
> The 80k mode is experimental.

In 80k the data is spread over about 18 seconds. The app buffers it in `/LRPT/DEINT.TMP` on the SD card and deletes the file on exit.

* The image appears about 18 seconds after the lock.
* A slow or busy SD card causes gaps and black blocks, counted in **S**.
* The buffer file is about 0.7 MB on a HackRF One and 1.3 MB on a HackRF Pro.
* On a HackRF One, 80k is about 1 dB less sensitive than 72k.

# Antenna

The signal is right-hand circularly polarised (RHCP). These overviews may help:

<img width="1707" height="459" alt="antennas" src="https://github.com/user-attachments/assets/29289c6c-a9f3-47b2-8d7e-e12ac5a4c5b7" />
<img width="2048" height="380" alt="sawfilters" src="https://github.com/user-attachments/assets/f6385419-66c4-4f33-89ee-d58753d6b283" />

# Troubleshooting

* **CAR stays dark:** Check the pass time, the frequency, the antenna and the gain.
* **CAR is green, but VIT or SYN is not:** Try the other mode (72k / 80k), as the satellites can switch between them.
* **X rises quickly:** The signal is too weak or overloaded. Adjust the gain or the antenna position.
* **"SD write error":** The card is full or has a problem. Rows saved so far are normally kept.
* **"No file on the SD card":** The buffer file for the 80k mode could not be created.

# Related wiki pages

* [NOAA](NOAA)
* [Receive Quality Issues](Help!-Im-not-receiving-anything!---Receive-Quality-Issues)
* [SD Card Content](SD-Card-Content)
* [External apps informations](External-apps-informations)