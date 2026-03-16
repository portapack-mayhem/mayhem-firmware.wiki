# Overview
**EPIRB TX** application simulates an ELT/EPIRB/PLB [COSPAS/SARSAT](https://www.sarsat.noaa.gov/cospas-sarsat-system-overview/) emergency beacon.

<img height="360" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" />&nbsp;&nbsp;&nbsp;&nbsp;[![Demo vidéo](https://img.youtube.com/vi/fgVSkCUypg8/0.jpg)](https://www.youtube.com/watch?v=fgVSkCUypg8)

## Beacons
COSPAS/SARSAT [emergency beacons](https://www.sarsat.noaa.gov/emergency-406-beacons/) are used in boats (EPIRB), planes (ELT) or by individuals (PLB) to facilitate Search And Rescue missions by helping accident site localization.<br>
This application is aimed at testing COSPAS SARSAT [406 decoding devices](https://github.com/fredzo/SarsatJRX) used by HAM radio Civil Security Search And Rescue teams around the world.

## :warning: _**Warning:**_  :warning:
This application only sends protocol "Self Test" beacon frames.<br>
It **MUST NOT** be used to send real (non test) beacon data, as it could initiate a Search And Rescue alert.

# Features
The application features two transmission modes:
* A 406 MHz Manchester encoded BPSK signal containing the beacon information,
* A 127.5 MHz AM distress audio signal.

Beacon data can be selected from two different sources:
* A set of test beacons stored the `BEACONS.TXT` file in `EPIRB` directory on the SD card,
* A manual beacon editor integrated in the application, allowing to select beacon type and location.

Beacon frame can be sent periodically (`Resend` checkbox) every 50 seconds (adjustable).<br>
If `AM signal` checkbox is ticked, the transmission will automatically switch to `127.5 MHz` AM emergency signal at the end of the BPSK frame.<br>
If `Sand on change` checkbox is ticked, a new frame will be sent each time a beacon parameter is updated.

# Protocol
Beacon frame data is encoded in Manchester `BPSK` protocol at `400 bits per seconds` with a phase of `+/- 63°`, as specified by COSPAS/SARSAT documentation.

# Baseband
A dedicated proc_epirb_tx baseband processor is used for BPSK data transmission and AM emergency signal generation.<br>
The 121.5 MHz AM emergency signal is an audio signal using a 3Hz frequency sweep from 300 to 1600 Hz (typical ELT emergency sound).

# User Guide
### Beacon Editor Mode
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="247" height="330" alt="image" src="https://github.com/user-attachments/assets/9931124d-f912-4805-8b89-9fc40a3bc548" />
</td>
      <td style="border: none">
Manual (Editor) mode:<br>
- Choose beacon type (<code>ELT</code> / <code>EPIRB</code> / <code>PLB</code>)<br>
- Choose Location protocol (<code>Standard</code> / <code>User</code> / <code>National</code>)<br>
- Choose the country of the beacon<br>
- Tick the <code>Internal</code> checkbox to indicate that the beacon uses an internal location device<br>
- Set beacon location with Maidenhead Locator or using map view (<code>Set pos.</code> button)
      </td>
    </tr>
  </tbody>
</table>

### Map VIew
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270"><img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" /></td>
      <td style="border: none">
Map View:<br>
- In Manual mode, beacon location can be set using the <code>Set pos.</code> button<br>
- Map View is then display to allow changing the beacon location<br>
- Edit coordinates or move the cursor on the map to change the location<br>
- Hit <code>Enter</code> button to validate the coordinates and go back to main screen<br>
      </td>
    </tr>
  </tbody>
</table>

### Beacon File Mode

<table>
  <tbody>
    <tr>
      <td style="border: none" width="270"><img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" /></td>
      <td style="border: none">
File (BEACONS.TXT) mode:<br>
- Select a beacon from the samples in <code>EPIRB/BEACONS.TXT</code> file on the SD card<br>
<br>
<code>BEACONS.TXT</code> file format is a 3 columns CSV file with <code>;</code> separator<br>
- <code>#</code> can be used for comments<br>
- Col 1: Beacon title (shown in UI Options box)<br>
- Col 2: Beacon description (shown in UI description field)<br>
- Col 3: Actual beacon data, represented as a 36 character long HEX string (2 HEX character for each beacon byte), including <code>FFFED0</code> synchronization header<br>
      </td>
    </tr>
  </tbody>
</table>

### Transmission block

<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="247" height="330" alt="image" src="https://github.com/user-attachments/assets/73c325a6-deac-4977-9e73-ab85f6024acc" />
</td>
      <td style="border: none">
Transmission block:<br>
- Tick the <code>Resend every xx s.</code> checkbox to periodically resend the frame<br>
- Set the resend period by modifying the delay value<br>
- Tick the <code>AM signal</code> check box to transmit a 121 MHz emergency signal between frames<br>
- Set the emergency signal frequency with the <code>AM frequency</code> input<br>
- Tick the <code>Send on change</code> check box to resend a frame each time the frame content is modified by the user<br>
- Use the <code>Start</code>/<code>Stop</code> button to activate/deactivate the beacon simulation
      </td>
    </tr>
  </tbody>
</table>

### Transmitter View

<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="247" height="330" alt="image" src="https://github.com/user-attachments/assets/fd2f49c8-a2cd-44d7-afb2-07952267001c" />
</td>
      <td style="border: none">
Transmitter View:<br>
- This is PortaPack's generic Transmitter view<br>
- Used to set:<br>
&nbsp;&nbsp;o BPSK frame transmission frequency<br>
&nbsp;&nbsp;o Frequency step<br>
&nbsp;&nbsp;o Transmitter's bandwidth<br>
&nbsp;&nbsp;o Transmitter's LNA gain (0 to +47dB)<br>
&nbsp;&nbsp;o Transmitter's RF gain (0 or +14dB)<br>
      </td>
    </tr>
  </tbody>
</table>
