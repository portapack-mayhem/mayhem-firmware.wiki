# Wav Viewer

Playing a MONO .wav file

![SCR_0069](https://github.com/portapack-mayhem/mayhem-firmware/assets/129641948/7ed6853e-909b-4aff-80a0-c7f7c7dbe106)

Playing a STEREO .wav file (we can select to see WAVE L or WAVE R) 

Example : Independent visualization of the left (1 kHz) and right (2 kHz) channels of a 48 kHz PCM16 stereo WAVEX test file, using the existing waveform display area.

<img width="562" height="422" alt="image" src="https://github.com/user-attachments/assets/4cf49145-8cdb-4ec2-b681-8092078e111d" />


The WAV Viewer app supports playback and waveform visualization of mono and stereo WAV files using unsigned 8-bit or signed 16-bit PCM encoding.

Sample files can be found in the `WAV/` folder of the SD card. Audio recordings created using the Audio app are stored in the `AUDIO/` folder. 

Compatible mono and stereo recordings, including native Mayhem WFM stereo recordings at 48 kHz, can be played directly without prior conversion.

(The `AUDIO/` folder is also used by Mayhem to store demodulated audio recordings from Audio App , typically: WFM: 48 kHz mono or stereo, NFM: 24 kHz, AM:  12 kHz.)

Compatible mono or stereo recordings can be used directly in WAV Viewer and Soundboard without prior conversion.

This is an [external app](External-apps-informations) (`.ppma` file on the SD card).

## Creating Compatible WAV Files

Using a PC, WAV files can be converted from existing audio using Audacity or ffmpeg:

### Using ffmpeg
```bash
# 8-bit unsigned mono, 48000 Hz
ffmpeg -i lovely_music.mp3 -ar 48000 -ac 1 -acodec pcm_u8 lovely_music.wav

# 16-bit signed mono, 48000 Hz
ffmpeg -i lovely_music.mp3 -ar 48000 -ac 1 -acodec pcm_s16le lovely_music.wav

# 16-bit signed stereo, 48000 Hz
ffmpeg -i lovely_music.mp3 -ar 48000 -ac 2 -acodec pcm_s16le lovely_music_stereo.wav
```
### Using Audacity
```bash
To create a compatible WAV file:

1. Open or import your audio file.
2. Select **File → Export Audio**.
3. Select WAV (Microsoft) as the file format.
4. Select Mono or Stereo as the channel configuration.
5. Select a sample rate between 8,000 and 96,000 Hz
   (48,000 Hz recommended).
6. Select one of the following encodings:
   - Unsigned 8-bit PCM.
   - Signed 16-bit PCM (recommended).
7. Save the WAV file to the SD card, for example
   in either the `AUDIO/` or `WAV/` folder.
```
## Supported Audio Formats

WAV Viewer supports the following audio file specifications on both HackRF ONE and PRO:

| Parameter | Specification |
| --- | --- |
| File format | WAV (.wav), including WAVE_FORMAT_EXTENSIBLE (WAVEX) |
| Audio encoding | Uncompressed integer PCM |
| Channels | Mono (1 channel) or stereo (2 channels) |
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
Stereo files preserve the original left and right audio channels.

Although WAV files with sample rates up to 96 kHz are supported, this does not imply an audio bandwidth of 48 kHz. The internal I2S audio interface operates at 48 ksps, with a theoretical Nyquist frequency of 24 kHz. The actual audio bandwidth also depends on the audio codec and analog filtering.

The internal resampling process uses the original AudioTX Q16 fixed-point algorithm, which is computationally efficient but does not incorporate advanced interpolation or anti-aliasing filters.

For best audio quality, 48 kHz, 16-bit PCM (mono or stereo) is recommended, as it avoids internal sample rate conversion and reduces
quantization noise.

24-bit PCM, 32-bit PCM, floating-point and compressed audio files must be converted to a supported format.

WAV Viewer plays audio locally without enabling RF transmission.

Validated on HackRF ONE (WM8731 and AK4951) and HackRF PRO (WM8731) with [PR #3451](https://github.com/portapack-mayhem/mayhem-firmware/pull/3451).


## File Information Displayed

Once a file is opened, the app shows:

| Field | Description |
|-------|-------------|
| **File** | Filename |
| xx-bit mono/stereo | Bit depth (8 or 16) and channel configuration |
| **Sample rate** | e.g. `48000Hz` |
| **Title** | Embedded title tag from the WAV file header (if present) |
| **Duration** | Total length in seconds |

## Waveform Display

- The main **waveform** panel shows the audio samples for the current view window.
- Below the waveform, a compressed **amplitude overview** bar shows the overall signal level across the entire file using a color spectrum (darker = quieter, brighter = louder).
- A small **window indicator** shows which portion of the full file is currently visible in the waveform.
 For stereo WAV files, the **Wave L/R** selector   allows visualization of either the left or right   audio channel.
- Only one channel is displayed at a time.
- Channel selection affects waveform visualization only. Headphone playback remains stereo.
- The channel selector is disabled during playback   and hidden for mono files.

## Controls

| Control | Description |
|---------|-------------|
| **Open** | Open a `.WAV` file from the SD card |
| **▶ / ■** | Start or stop audio playback |
| **Vol** | Audio output volume |
| **Position (s / ms)** | Navigate to a specific time position in the file |
| **Sample** | Navigate by sample number |
| **Scale** | Zoom the waveform view (1 = 1 sample per pixel, higher = zoomed out) |
| **Cursor A** | Position of cursor A (cyan) on the waveform (0–239 pixels) |
| **Cursor B** | Position of cursor B (magenta) on the waveform (0–239 pixels) |
| **Delta** | Time difference between Cursor A and Cursor B, shown as duration and equivalent frequency |
| Wave L/R | Select the left or right waveform for stereo WAV files. Available when playback is stopped. |

## Playback

Pressing ▶ always starts playback from the beginning of the file.

Pressing ■ stops playback and retains the current waveform position for inspection.

When playback is restarted, the waveform position and sample counter are reset to zero.

At the natural end of the file, the position and sample counter are also reset to zero.

A progress bar tracks playback through the file. The position fields update during playback.
Waveform view changes are applied once playback stops. 

## Validation
Stereo playback, PCM WAVEX compatibility and waveform channel selection were implemented and validated on
HackRF One and HackRF Pro in [PR #3491](https://github.com/portapack-mayhem/mayhem-firmware/pull/3491).