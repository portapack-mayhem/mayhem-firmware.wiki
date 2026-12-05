# Introduction

CW Studio is an offline **Morse code (CW) learning app** for the PortaPack. It does not use the radio at all — everything happens locally on the screen, the beeper/lamp and the SD card. It bundles a code reference, several practice drills and a tool that renders practice audio to WAV files you can replay later. It is aimed at learning to read and send Morse at a chosen speed.

Unlike most Mayhem apps, CW Studio is a **standalone app** (a `.ppmp` file, like Pac-Man and Digital Rain) rather than an external `.ppma` app. Copy `cw_studio.ppmp` into the `/APPS` folder on the SD card; it then appears in the **Utilities** menu.

# Navigation

Open the app and tap a tool, or turn the encoder and press Select. Tap the tool title just beneath the Mayhem status bar to open the tool picker. The D-pad follows the on-screen button layout; press Up past the top control to reach the real Mayhem status bar (Left/Right choose an icon, Down returns). The Mayhem back arrow exits to Utilities.

# Tools

| Tool | What it does |
|------|--------------|
| **Codebook** | Browse the 43 supported characters (A–Z, 0–9 and `. , ? / = + @`). **Group** jumps between letters, digits and punctuation; **Flash** keys the on-screen lamp with the selected character's code. |
| **Timing lab** | Set **Character WPM** and **Effective WPM** and watch how the timing changes. Raising only the effective speed keeps the dits the same length while the gaps between letters shrink — this is Farnsworth timing. |
| **Copy drill** | A listening/reading drill: a character is played (visually on the lamp) and you pick one of three answers, with replay before answering. Each completed round counts once; re-enter the tool to start a new session. |
| **Fist coach** | A sending/keying drill: hold and release the on-screen key or the physical **Select** button to make dits and dahs. After the letter gap it shows the **Decoded** character, and a bar plus timing feedback (holding time vs. the target) shows how clean your keying was. |
| **QSO phrases** | Select and flash one of eight short example exchanges (e.g. `CQ CQ DE …`, `73 ES GL`, `QRS PSE`). The chosen phrase is shared with the WAV practice tool. |
| **WAV practice** | Renders the current text/phrase to a practice audio file. Choose **Write WAV** and wait for **Saved** and the filename; each file is a 600 Hz, 8 kHz, 8-bit mono track saved as `/CW00.WAV` … `/CW99.WAV`. Play it back with **Utilities → WAV Viewer**. |

# Speed and timing

* **Character WPM:** 8–30 WPM — the speed of the individual dits and dahs.
* **Effective WPM:** 5 WPM up to the character speed — controls the spacing between letters and words.

Both the on-screen sequencer and the WAV export use PARIS/Farnsworth timing, so you can learn characters at full speed while giving yourself more time between them. Visual playback starts with a half-second lead-in.

The app calibrates its frame timing against the device's RTC seconds. If the real-time clock is not running, timing falls back to an initial 60 Hz estimate and will be less accurate — setting the clock is recommended.

# Characters

CW Studio knows 43 characters — A–Z, 0–9 and `. , ? / = + @` — using Mayhem's ITU Morse table. Spaces in a phrase control the gap between words. The codebook, flash playback, the straight-key decoder and the WAV export all use this same table.

# Further reading

* [ARRL Morse code timing reference (PDF)](https://www.arrl.org/files/file/Technology/x9004008.pdf)
* [Farnsworth timing — Wikipedia](https://en.wikipedia.org/wiki/Morse_code#Farnsworth_speed)