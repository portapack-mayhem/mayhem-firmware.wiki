<img width="239" height="320" alt="image" src="https://github.com/user-attachments/assets/427981b0-17ad-48aa-9fb4-2a807c212a59" />

## Overview
**RTTY TX** is a radio teletype transmission application used to configure and send RTTY signals.  
The interface exposes all critical modulation parameters while keeping transmission control simple and direct.

## Main Screen Layout

The screen is organized into three logical sections:

1. **RTTY Modulation Settings (Top)**
2. **Message Configuration (Middle)**
3. **Transmission Control & Status Bar (Bottom)**

## RTTY Modulation Settings

The top section defines how the RTTY signal is generated:

- **Baud**  
  Transmission speed, measured in baud (symbols per second).  
  Example: `45.45` — a common RTTY standard.

- **Shift**  
  Frequency shift between Mark and Space tones.  
  Example: `170 Hz`.

- **Inverted**  
  Toggles Mark/Space polarity.  
  Used for compatibility with different receivers.

- **Mark**  
  Mark tone frequency offset.  
  Example: `0 Hz`.

- **Space**  
  Space tone frequency offset.  
  Example: `170 Hz`.

These parameters directly affect signal compatibility and decoding reliability.

## Message Configuration

- **Set message**  
  Displays the text that will be transmitted repeatedly or on demand.
  
- Example message shown:  
  `PORTAPACK`

This area allows quick verification of the outgoing RTTY content before transmission.

## Transmission Control & Status Bar

Located at the bottom of the screen:

- **Frequency**  
  Current transmit frequency.  
  Example: `433.9200 kHz`

- **Gain**  
  Transmit gain level.  
  Controls output signal strength.

- **AMP**  
  Indicates whether the transmit amplifier is enabled.  
  Example: `0` (off)

- **START**  
  Initiates RTTY transmission using the configured parameters and message.

This bar provides immediate control over when and how the signal is transmitted.

## Typical Use Case

- Set **Baud** and **Shift** to match the receiving station.
- Adjust **Inverted**, **Mark**, and **Space** if required.
- Enter or confirm the message to transmit.
- Verify **Frequency**, **Gain**, and **AMP** status.
- Press **START** to begin transmitting RTTY.

## Summary

RTTY TX offers:
- Full control over RTTY modulation parameters
- Clear message preview before transmission
- Simple, reliable transmit control

Well suited for amateur radio operators, testing digital links, and RTTY demonstrations.