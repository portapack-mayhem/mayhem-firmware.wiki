# Introduction

A morse receiver application. Tune to the frequency, and wait for a clear audio. The rest will be done by the app. It uses auto tone and wpm detection, that may need some time to get the correct result.

# Controls

Top:
- Frequency selector, use rotary encoder or click to pop up the frequency key pad.
- Amplification: 0 OFF, 1 ON (beware of strong signals).
- LNA: use rotary encoder to adjust Low Noise Amplification.
- VGA: use rotary encoder to adjust Variable Gain Amplification.
- Volume: use rotary encoder to adjust volume.
- Squelch: use rotary encoder to set the squelch.
- Log: turn logging on or off.

Middle:
There where the decoded text appears. The text color means the probability of that character.

Bottom:
- CLR button: clears the screen.


# Note
The algorithm needs clear sound with tone frequency from 400-1800 hz to give good result. The tone frequency display shows it by colors. (green ok, red bad).
If the frequency jumps it means there is too much noise.

The WPM is approximately showing the received morse speed. If the decoding is wrong, you'll see it tries to adopt. 

When the signal is too strong or too weak the decoding won't work well.