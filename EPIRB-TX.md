# Overview
**EPIRB TX** application simulates an ELT/EPIRB/PLB [COSPAS/SARSAT](https://www.sarsat.noaa.gov/cospas-sarsat-system-overview/) emergency beacon.

<img height="360" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" />&nbsp;&nbsp;&nbsp;&nbsp;[![Demo vidéo](https://img.youtube.com/vi/fgVSkCUypg8/0.jpg)](https://www.youtube.com/watch?v=fgVSkCUypg8)

## Beacons
COSPAS/SARSAT [emergency beacons](https://www.sarsat.noaa.gov/emergency-406-beacons/) are used in boats (EPIRB), planes (ELT) or by individuals (PLB) to facilitate Search And Rescue missions by helping accident site localization.

This application is aimed at testing COSPAS SARSAT [406 decoding devices](https://github.com/fredzo/SarsatJRX) used by HAM radio Civil Security Search And Rescue teams around the globe.

## :warning: _**Warning:**_  :warning:
This application only sends protocol "Self Test" beacon frames.
It **MUST NOT** be used to send real (non test) beacon data as it could initiate a Search And Rescue alert.

# Features
The application features two transmission modes:
* A 406 MHz Manchester encoded BPSK signal containing the beacon information,
* A 127.5 MHz AM distress audio signal.

Beacon data can be selected from two different sources:
* A set of test beacons stored the `BEACONS.TXT` file in `EPIRB` directory on the SD card,
* A manual beacon editor integrated in the application, allowing to select beacon type and location.

Beacon frame can be sent periodically (`Resend` checkbox) every 50 seconds (adjustable).

If `AM signal` checkbox is ticked, the transmission will automatically switch to `127.5 MHz` AM emergency signal at the end of the BPSK frame.

If `Sand on change` checkbox is ticked, a new frame will be sent each time a beacon parameter is updated.

# Protocol
Beacon frame data is encoded in Manchester `BPSK` protocol at `400 bits per seconds` with a phase of `+/- 63°`, as specified by COSPAS/SARSAT documentation.

# Baseband
A dedicated proc_epirb_tx baseband processor is used for BPSK data transmission and AM emergency signal generation.

The 121.5 MHz AM emergency signal is an audio signal using a 3Hz frequency sweep from 300 to 1600 Hz (typical ELT emergency sound).

# User Guide
### Beacon Editor Mode
<table>
  <tbody>
    <tr>
      <td style="border: none"><img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" /></td>
      <td style="border: none"><div>
Manual (Editor) mode:<br>
- Choose beacon type (`ELT` / `EPIRB` / `PLB`)<br>
- Choose Location protocol (`Standard` / `User` / `National`)<br>
- Set beacon location with Maidenhead Locator or map
      </div></td>
    </tr>
  </tbody>
</table>

### Beacon File Mode

<table>
  <tbody>
    <tr>
      <td style="border: none"><img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" /></td>
      <td style="border: none"><div>
File (BEACONS.TXT) mode:<br>
- Select a beacon from the samples in `EPIRB/BEACONS.TXT` file on the SD card<br>
<br>
BEACONS.TXT file format is a 3 columns CSV file with `;` separator<br>
- `#` can be used for comments<br>
- Col 1: Beacon title (showed in UI Options box)<br>
- Col 2: Beacon description (showed in UI description field)<br>
- Col 3: Actual beacon data represented as a 32 hex string (2 hex character for each beacon byte), including FFFED0 synchronization header<br>
      </div></td>
    </tr>
  </tbody>
</table>
