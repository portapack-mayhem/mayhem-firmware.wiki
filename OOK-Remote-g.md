![image](https://github.com/user-attachments/assets/accf1444-9f21-4760-8325-a5844de2f0f4)

# Introduction

That application is a lightly enhanced version of the ROOK application by @sasaga.

It was first published in [his blog](https://blog.hawktesters.com/rookremote-on-off-keying-for-to-portapack-hackrf/), then it made it's way to our repository, and finally it got a bit of tuning, ending up like is is now.

The original author also made a nice presentation video, that you should also watch and like. [See it here !](https://www.youtube.com/watch?v=8TZzeFMEzXE)

The application allows you to control and utilize On-Off Keying (OOK) modulation. OOK is a simple modulation technique where binary data is transmitted by turning a signal on (1) or off (0). The app provides an interface to easily configure for transmitting OOK signals, enabling you to interact with basic wireless communication systems such as remote controls, RFID devices, toys, or simple telemetry applications.

# Interface / Controls

The list of text informations and controls is given from top to bottom, left to right.

- Frequency => modifiable field to adjust the transmit frequency, in MHz
- G: XX A: X => Transmit Gain (from 0 to 47), and Amplification (0 or 14)
- S/Rate => Sample Rate (250k, 1M, 2M, 5M, 10M, 20M)
- BitTimeStep => configured step for the BitTime widget (1, 10, 100)
- Repeat => number of times the whole payload will be played
- BitTime => duration of each high bits (1), in us (from 0 to 9999)
- Pause/Sym => duration of each low bits (0), in us (from 0 to 200)
- Payload => used payload will be visible under the "Payload" text
- Set => set or modify the payload
- Open File => load an OOK file
- Save File => save displayed settings to an OOK file
- Some status will be displayed under the Set/Open/Save buttons
- Waveform => the payload waveform is displayed here, under the "Waveform" text
- Send / Stop => start transmitting or stop the current transmission 