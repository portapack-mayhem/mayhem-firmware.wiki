![image](https://github.com/user-attachments/assets/f221dff8-07cf-41ca-be20-0e25b6a16e0f)

# Introduction

The Radio app is a general-purpose audio receiver with 10 quick-access favourite slots. It supports AM, NFM (Narrow FM), WFM (Wide FM), USB and LSB demodulation modes and is primarily intended for listening to broadcast FM, amateur radio, and other audio transmissions. Switching between presets requires only a single button press or touch, making it convenient for scanning across known frequencies.

# Controls

**Top row (always visible):**

* **Frequency:** The tuned frequency. Use the rotary encoder to step in 25 kHz increments (suitable for FM broadcast), or click to open the numeric keypad. The default frequency is 87.0 MHz.
* **AMP:** RF preamplifier — 0 = off, 1 = on (+14 dB). Avoid enabling AMP on strong local signals as it will cause overload.
* **LNA:** Low Noise Amplifier gain (0–40 dB). Use the rotary encoder to adjust.
* **VGA:** Variable Gain Amplifier / baseband gain (0–62 dB). Use the rotary encoder to adjust.
* **Volume:** Audio output level. Use the rotary encoder to adjust.

**Waveform / Spectrum display:**

Below the top row, an audio spectrum waveform is shown during reception. In WFM mode only, clicking on the waveform toggles between the waveform view and a graphic equalizer (GraphEq) display. Clicking the GraphEq cycles through 20 built-in colour themes.

**Favourite buttons (middle):**

Ten buttons arranged in two columns show the frequency of each saved preset. Clicking a button immediately loads that preset (frequency, modulation, and bandwidth). Buttons show the frequency in MHz format (e.g., `87.0`). Unassigned slots default to 87.0 MHz / WFM.

**Bottom row:**

* **Save:** Activates save mode. The label "Select slot" appears above the favourite buttons. Click any favourite button to save the current frequency, modulation, and bandwidth to that slot. Save mode is cancelled automatically after saving or by pressing Save again.
* **BW (Bandwidth):** Adjusts the demodulation bandwidth. Available options depend on the selected modulation mode (see table below).
* **MODE:** Selects the demodulation mode. Available modes: `AM`, `NFM`, `WFM`, `USB`, `LSB`.

## Modulation modes

| Mode | Description | Audio rate | Default BW |
|------|-------------|------------|------------|
| WFM | Wideband FM — broadcast FM radio (87–108 MHz) | 48 kHz | 200 kHz |
| NFM | Narrowband FM — PMR, amateur VHF/UHF | 24 kHz | 16 kHz |
| AM | Amplitude Modulation — MW, shortwave | 24 kHz | DSB |
| USB | Upper Sideband — HF amateur bands | 24 kHz | (AM baseband) |
| LSB | Lower Sideband — HF amateur bands | 24 kHz | (AM baseband) |

> **Note:** USB and LSB use the AM baseband processor internally with the sideband filter applied. The BW selector changes the AM configuration accordingly.

## Saving a favourite

1. Tune to the desired frequency and select the correct modulation and bandwidth.
2. Press **Save**. The text "Select slot" appears.
3. Press any of the 10 favourite buttons to store the current settings.

The slot is immediately updated and the new frequency label appears on the button. All slots are saved persistently to the SD card.

# Settings persistence

All 10 favourite slots (frequency, modulation, bandwidth) and the current colour theme for the GraphEq are saved automatically and restored on next launch. Settings are stored in `SETTINGS/rx_fmradio.ini` on the SD card.