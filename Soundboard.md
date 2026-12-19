
![SCR_0070](https://github.com/portapack-mayhem/mayhem-firmware/assets/129641948/006888cf-8518-4253-b6a2-6a6d562668d0)

Soundboard (Soundbrd TX) transmits mono or stereo WAV files from the SD card using FM modulation.

Stereo WAV files are played in stereo through the headphone output, while RF transmission remains mono.

Select a file from the list and press START, or enable Random mode to play files in random order.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

# File List

WAV files are loaded from the `WAV/` directory on the SD card. Up to 50 files are shown per page; use the `<=` and `=>` buttons to navigate between pages. The current page number and total files on that page are shown above the list.

Both mono (1-channel) and stereo (2-channel) WAV files are supported, using unsigned 8-bit or signed 16-bit PCM encoding.

The input sample rate is automatically read from the WAV header. Sample rates from 8 kHz to 96 kHz are supported.

Files must be mono or stereo and either 8-bit unsigned PCM or 16-bit signed PCM. The input sample rate is automatically read from the WAV header. 

See the Supported Audio Formats section below for detailed specifications.

# Supported Audio Formats

Soundboard shares the AudioTX processing architecture and supported WAV file formats with WAV Viewer.

- Mono and stereo WAV files.
- Unsigned 8-bit or signed 16-bit PCM.
- Integer PCM WAVE_FORMAT_EXTENSIBLE (WAVEX) support.
- Input sample rates from 8 kHz to 96 kHz.
- Fixed internal audio monitoring sample rate of 48 kHz.

For best audio quality, 48 kHz, 16-bit PCM (mono or stereo) is recommended.

For detailed audio specifications, supported sample
rates, resampling methods and audio bandwidth
considerations, see
[WAV Viewer — Supported Audio Formats](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Wav-viewer#supported-audio-formats).

Validated on HackRF One and HackRF Pro with [PR #3451](https://github.com/portapack-mayhem/mayhem-firmware/pull/3451)
and [PR #3491](https://github.com/portapack-mayhem/mayhem-firmware/pull/3491).

## Stereo Playback and RF Transmission

When playing stereo WAV files:

- The original left and right audio channels are preserved through the headphone output.
- RF FM transmission remains mono.
- Both channels are averaged before FM modulation:

  **MONO = (L + R) / 2**

Averaging both channels prevents overflow and preserves the nominal full-scale modulation range.

When playing mono WAV files, the same audio signal is reproduced on both headphone channels.

Headphone monitoring is disabled when a Key tone addition is selected.


# Controls

* **Loop** (checkbox) — Repeats the currently selected file continuously until stopped.
* **Random** (checkbox) — Plays a randomly chosen file from the list each time START is pressed. When the file ends, a new random file is selected and played automatically.
* **Key** — Selects a subaudible tone to encode on the carrier. The full list includes standard CTCSS tones (labeled by EIA code, e.g. "1 XZ" through "50 ZZ") followed by wireless microphone pilot tones: Shure 19 kHz, Axient 28 kHz, Sennheiser 32.000 kHz, Sony 32.382 kHz, and Sennheiser 32.768 kHz. Select **None** (default) to disable.
* **Vol** — Controls the audio output volume to the speaker.
- **Vol** — Controls the local audio monitoring volume.  Headphone monitoring is disabled and the volume   indication displays `--` when a Key tone is active.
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

The deviation field in the TX bar specifies the peak FM frequency deviation (±Hz) at full-scale audio modulation, not the occupied RF bandwidth or the WAV sample rate.

For example, a setting of 75 kHz corresponds to a nominal peak frequency deviation of ±75 kHz with full-scale audio modulation and Key set to None.

The FM deviation calculation was corrected in [PR #3491](https://github.com/portapack-mayhem/mayhem-firmware/pull/3491).

# Preparing WAV Files

WAV files can be mono or stereo, using unsigned 8-bit or signed 16-bit PCM encoding, with input sample rates from 8 kHz to 96 kHz.

The included sample files are 48 kHz / 8-bit PCM.

For new audio files, 48 kHz / 16-bit PCM (mono or stereo) is recommended.

Native Mayhem mono and stereo audio recordings can also be used without prior conversion, by copying them from the `AUDIO/` folder to the
`WAV/` folder on the SD card.

For detailed conversion instructions using Audacity or ffmpeg, see
[WAV Viewer — Creating Compatible WAV Files](https://github.com/portapack-mayhem/mayhem-firmware/wiki/Wav-viewer#creating-compatible-wav-files).

# Settings Persistence

Settings are saved to `tx_soundboard.ini`.