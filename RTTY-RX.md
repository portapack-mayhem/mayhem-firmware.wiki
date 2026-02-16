<img width="239" height="320" alt="image" src="https://github.com/user-attachments/assets/719dc1d4-9eda-44f7-94d1-02b7daf1bb8d" />

## Overview
**RTTY RX** is a radio teletype (RTTY) receiving application designed to decode and display digital radio signals in real time.  
The interface focuses on clarity and fast access to key receiver parameters while continuously showing decoded text output.

## Main Screen Layout

The screen is divided into two functional areas:

1. **Status & Control Line (Top)**
2. **Decoded RTTY Text Area (Main Body)**

## Status & Control Line

The top line displays essential receiver values and indicators:

- **Frequency**  
  Displays the current tuned frequency of the receiver.  
  Example: `433.9200`

- **AMP (On / Off)**  
  Indicates whether the RF amplifier is enabled.  
  - `ON` → amplifier active  
  - `OFF` → amplifier bypassed

- **LNA**  
  Low Noise Amplifier gain level.  
  Used to improve weak signal reception.

- **VGA**  
  Variable Gain Amplifier level.  
  Controls overall receiver gain to prevent overload or noise.

- **Volume**  
  Audio output level for monitoring the received signal.

- **Baud**
  If you know the exact Baud, it is wiser to set that, so the algorithm don't need to adjust to it, so the locking will be faster, and more precise.
 
These values allow quick adjustments without leaving the main decoding screen.

## Decoded Text Area

- Displays live decoded **RTTY characters**.
- Includes:
  - Plain text output
  - Control characters
  - Signal artifacts during tuning or weak reception
- Updates continuously as new data is received.

This area is optimized for readability and real-time monitoring.

## Typical Use Case

- Tune to an RTTY frequency.
- Adjust **AMP**, **LNA**, and **VGA** for best signal quality.
- Set **Volume** for comfortable audio monitoring.
- Observe decoded text directly in the main display.

## Summary

RTTY RX provides:
- Minimal, information-dense UI
- Real-time RTTY decoding

Ideal for amateur radio operators, signal monitoring, and digital communications enthusiasts.