
![SCR_0070](https://github.com/portapack-mayhem/mayhem-firmware/assets/129641948/006888cf-8518-4253-b6a2-6a6d562668d0)

Soundboard transmits `.WAV` files from the SD card as FM audio. Select a file from the list and press START, or enable Random mode to play files in random order.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# File List

WAV files are loaded from the `WAV/` directory on the SD card. Up to 50 files are shown per page; use the `<=` and `=>` buttons to navigate between pages. The current page number and total files on that page are shown above the list.

Files must be mono and either 8-bit unsigned PCM or 16-bit signed PCM. The input sample rate is automatically read from the WAV header. Sample rates from 8 kHz to 96 kHz are supported.

See the Supported Audio Formats section below for detailed specifications.

## Supported Audio Formats

WAV Viewer supports the following audio file specifications on both HackRF ONE and PRO:

| Parameter | Specification |
| --- | --- |
| File format | WAV (.wav) |
| Audio encoding | Uncompressed PCM |
| Channels | Mono |
| Bit depth | 8-bit unsigned or 16-bit signed PCM |
| Input sample rate | 8 kHz to 96 kHz |
| Tested sample rates (kHz) | 8, 11.025, 12, 16, 22.05, 24, 32, 44.1, 48, 88.2, 96 |
| Internal audio output sample rate | Fixed at 48 kHz |
| Audio codecs | WM8731 and AK4951 |

| WAV input sample rate | Internal audio output sample rate | Processing |
| --- | --- | --- |
| 8 kHz | 48 kHz | Upsampling ×6 |
| 11.025 kHz | 48 kHz | Fractional upsampling |
| 12 kHz | 48 kHz | Upsampling ×4 |
| 16 kHz | 48 kHz | Upsampling ×3 |
| 22.05 kHz | 48 kHz | Fractional upsampling |
| 24 kHz | 48 kHz | Upsampling ×2 |
| 32 kHz | 48 kHz | Upsampling ×1.5 |
| 44.1 kHz | 48 kHz | Fractional upsampling |
| 48 kHz | 48 kHz | 1:1 (no resampling) |
| 88.2 kHz | 48 kHz | Fractional downsampling |
| 96 kHz | 48 kHz | Downsampling ×2 |

Input audio is internally resampled to a fixed output sample rate of 48 kHz and reproduced on both headphone channels.

Although WAV files with sample rates up to 96 kHz are supported, this does not imply an audio bandwidth of 48 kHz. The internal I2S audio interface operates at 48 ksps, with a theoretical Nyquist frequency of 24 kHz. The actual audio bandwidth also depends on the audio codec and analog filtering.

The internal resampling process uses the original AudioTX Q16 fixed-point algorithm, which is computationally efficient but does not incorporate advanced interpolation or anti-aliasing filters.

For best audio quality, 48 kHz, 16-bit PCM mono is the recommended format, as it avoids internal sample rate conversion and minimizes quantization noise compared to 8-bit PCM.

Stereo, 24-bit PCM, 32-bit PCM and compressed audio files must be converted to a supported format.

WAV Viewer plays audio locally without enabling RF transmission.

Validated on HackRF ONE (WM8731 and AK4951) and HackRF PRO (WM8731) with [PR #3451](https://github.com/portapack-mayhem/mayhem-firmware/pull/3451).


> [!NOTE]
> Only **mono** WAV files with **8-bit unsigned** or **16-bit signed** PCM encoding are supported (as indicated in the table above). Stereo or other formats will show an error on load.




# Controls

* **Loop** (checkbox) — Repeats the currently selected file continuously until stopped.
* **Random** (checkbox) — Plays a randomly chosen file from the list each time START is pressed. When the file ends, a new random file is selected and played automatically.
* **Key** — Selects a subaudible tone to encode on the carrier. The full list includes standard CTCSS tones (labeled by EIA code, e.g. "1 XZ" through "50 ZZ") followed by wireless microphone pilot tones: Shure 19 kHz, Axient 28 kHz, Sennheiser 32.000 kHz, Sony 32.382 kHz, and Sennheiser 32.768 kHz. Select **None** (default) to disable.
* **Vol** — Controls the audio output volume to the speaker. Disabled (shown as `--`) when a Key tone is active, since the pilot tone signal would be audible on the speaker.
* **START / STOP** — Starts or stops transmission.
* **Progress bar** — Shows playback position within the current file.

# RF Parameters

| Parameter | Value |
|---|---|
| Modulation | FM |
| Bandwidth | 1.75 MHz (baseband) |
| WAV input sample rate | Read automatically from WAV header |
| Internal audio monitoring sample rate | Fixed at 48 kHz |
| TX gain | 0–47 dB (LNA), 0/14 dB (AMP) |


The bandwidth field in the TX bar sets the FM channel bandwidth (deviation), not the WAV sample rate. The sample rate is applied automatically from the file header.

# Preparing WAV Files

Files must be mono, 8-bit unsigned or 16-bit signed PCM,
with input sample rates from 8 kHz to 96 kHz.

The included sample files are 48 kHz / 8-bit PCM.

For new audio files, 48 kHz / 16-bit PCM mono is recommended.

For detailed conversion instructions using Audacity or ffmpeg,
see [Creating Compatible WAV Files](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Wav-viewer#creating-compatible-wav-files).

# Settings Persistence

Settings are saved to `tx_soundboard.ini`.