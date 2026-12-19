
![SCR_0070](https://github.com/portapack-mayhem/mayhem-firmware/assets/129641948/006888cf-8518-4253-b6a2-6a6d562668d0)

Soundboard (Soundbrd TX) transmits mono or stereo WAV files from the SD card using FM modulation.

Stereo WAV files are played in stereo through the headphone output, while RF transmission remains mono.

Select a file from the list and press START, or enable Random mode to play files in random order.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# File List

WAV files are loaded from the `WAV/` directory on the SD card. Up to 50 files are shown per page; use the `<=` and `=>` buttons to navigate between pages. The current page number and total files on that page are shown above the list.

Both mono and stereo (2-channel) WAV files can be played; stereo files play back in stereo.

Files must be mono and either 8-bit unsigned PCM or 16-bit signed PCM. The input sample rate is automatically read from the WAV header. Sample rates from 8 kHz to 96 kHz are supported.

See the Supported Audio Formats section below for detailed specifications.

# Supported Audio Formats

Soundboard shares the AudioTX processing architecture and supported WAV file formats with WAV Viewer.

- Mono WAV files.
- 8-bit unsigned or 16-bit signed PCM.
- Input sample rates from 8 kHz to 96 kHz.
- Fixed internal audio monitoring sample rate of 48 kHz.

For best audio quality, 48 kHz, 16-bit PCM mono is recommended.

For detailed audio specifications, supported sample rates, resampling methods and audio bandwidth considerations, see [Supported Audio Formats](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Wav-viewer#supported-audio-formats).

Validated on HackRF ONE and PRO with [PR #3451](https://github.com/portapack-mayhem/mayhem-firmware/pull/3451).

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