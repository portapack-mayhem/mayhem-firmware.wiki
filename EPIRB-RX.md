# 🎯 Overview
**EPIRB RX** application receives and decodes **ELT/EPIRB/PLB** [COSPAS/SARSAT](https://www.sarsat.noaa.gov/cospas-sarsat-system-overview/) emergency beacon frames.

<img height="360" alt="image" src="https://github.com/user-attachments/assets/5f740f62-1994-4a5b-9312-b2d4295238d9" />

<!--
<img height="360" alt="image" src="https://github.com/user-attachments/assets/b9e7a682-1fb9-4837-8588-0949720eb493" />&nbsp;&nbsp;&nbsp;&nbsp;[![Demo vidéo](https://img.youtube.com/vi/fgVSkCUypg8/0.jpg)](https://www.youtube.com/watch?v=fgVSkCUypg8)
-->

## 🆘 Beacons
**EPIRB RX** application decodes 406 MHz distress beacon transmissions from EPIRBs (Emergency Position-Indicating Radio Beacons), PLBs (Personal Locator Beacons), and ELTs (Emergency Locator Transmitters).
COSPAS/SARSAT [emergency beacons](https://www.sarsat.noaa.gov/emergency-406-beacons/) are used in boats (**EPIRB**), planes (**ELT**) or by individuals (**PLB**) to facilitate Search And Rescue (**SAR**) missions by helping to locate accident sites.<br>

## 🦺 Correction code
Received beacons are decoded using BCH error detection and single-bit correction. Each beacon state is color-coded: **green** = valid packet, **yellow** = corrected (1-bit error fixed), **red** = unrecoverable error.


# 🎁 Features
RX parameters can be set with classical RF amp / LNA gain / VGA gain.
Frequency can be selected from an option list with values stored in the <code>EPIRB/FREQ.TXT</code> file.

**EPIRB RX** application also outputs audio of the monitored frequency with both squelch and audio volume settings.

**EPIRB RX** application status header displays a time counter showing the number of seconds since application start or a 50 sec countdown after each frame.
Then number of beacon frames is also displayed, along with statistics of valid, corrected and invalid frames.
The last line of status header displays the currently selected beacon.

The application uses a 4 tab layout:
* List Tab: displays a summary of the lastly received beacons
* Detail tab: shows detailed information of the currently selected beacon
* Map tab: shows the location of the currently selected beacon
* QR tab: shows a QR code that can be scanned to access beacon's location or beacon details from [SARSAT Beacon Hex Decoder service](https://decoder2.herokuapp.com/decode)

**EPIRB RX** application decoding algorithm is very sensitive to frequency alignment.
Due to size limitation of Mayhem applications, the **EPIRB RX** application does not provide a spectrum waterfall view.
Just because you can ear the beacon frame doesn't mean you are montoring the correct frequency, since COSPAS/SARSAT channels are very close to each other.
If decoding does not work, it might be a good idea to use [Audio](Audio-Receivers) app's waterfall to check for frequency alignment.

# 📶 Protocol
Beacon frame data is encoded using **Manchester BPSK modulation** at **400 bits per second**, with a phase of **±63°**, in accordance with COSPAS/SARSAT specifications.

Each frame is preceded by a 160ms empty carrier.

# 📻 Baseband
A dedicated proc_epirb **baseband processor** has been implemented with a state machine used to:
- Detect the 160ms carrier,
- Detect first phase jump and start Manchester bit reading at each phase change,
- Read packets with a dedicated PacketBuilder.

# ❓ User Guide
### 📡 Receiver section
This section is used to adjust receiver parameters for better decoding.
<table>
  <tbody>
    <tr>
      <td style="border: none" width="360">
      <img width="350" alt="image" src="https://github.com/user-attachments/assets/a5f10895-5594-4554-a214-cb3e602f744c" />
      </td>
      <td style="border: none">
<u>Receiver parameters:</u><br>
- <code>RFA</code>: <b>RF Amplifier</b> (0 or 1)<br>
- <code>LNA</code>: <b>LNA gain</b> (0–40)<br>
- <code>VGA</code>: <b>VGA gain</b> (0–62)<br>
- <code>SQL</code>: <b>Squelch</b> level for audio output (0-99)<br>
- <code>Audio</code>: <b>Level</b> for audio output (0-99)<br>
      </td>
    </tr>
  </tbody>
</table>

### ℹ️ Application status
This section is used to display current application status.
<table>
  <tbody>
    <tr>
      <td style="border: none" width="400">
<img width="390" alt="image" src="https://github.com/user-attachments/assets/c223a44b-459b-4c48-b7b3-413b6768f721" />
      </td>
      <td style="border: none">
<u>Application status:</u><br>
- <code>TIME</code>: shows the number of seconds since the application started or a countdown to next beacon (50 sec.)<br>
- <code>COUNT</code>: shows the index of currently selected beacon <b>/</b> the total number of received beacons<br>
- <code>STATS</code>: shows the number of received valid beacons / corrected beacons / error beacons<br>
- <code>ID</code>: shows the short ID of the currently selected beacon<br>
- <code>TYPE</code>: shows the type of the currently selected beacon<br>
- <code>LOC</code>: shows the Maidenhead Locator of the currently selected beacon<br>
- <code>STATE</code>: shows the state (OK/KO) of the currently selected beacon<br>
      </td>
    </tr>
  </tbody>
</table>

### 📓 List Tab
The first tab of the application show a list of latest beacons.
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/7619d128-936d-452f-8b66-109c82ccaf89" />
</td>
      <td style="border: none">
<u>Each entry gives:</u><br>
- Reception time of the beacon<br>
- Beacon's short ID<br>
- Beacon's type<br>
- Beacon's location if available (Maidenhead locator)<br>
- Beacon's status (OK if BCH1 and BCH2 codes are valid, KO otherwise ; if OK is displayed in yellow, it means that the frame has been corrected to match BCH1 and/or BCH2 code)
      </td>
    </tr>
  </tbody>
</table>

### 🔍 Detail Tab
Detail tab gives detailed information on the currently selected beacon.
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/195c336e-225c-4639-81fe-7cdbef8b8016" />
</td>
      <td style="border: none">
<u>Controls:</u><br>
Encoder can be used to change currently selected beacon.<br>
<u>Beacon details:</u><br>
- Beacon type (EPIRB/ELT/PLB etc), beacon mode (real/test) and beacon reception time<br>
- Beacon Protocol (Standard/User/National etc), Protocol description, and additional data<br>
- Beacon Emergency (if available) : distress reason encoded in the message (Fire, Flooding, Collision, Grounding, Sinking, Disabled etc.)<br>
- Country of the beacon<br>
- Beacon location (if available) in 3 formats<br>
&nbsp;&nbsp;&nbsp;&nbsp;o Maidenhead Locator,<br>
&nbsp;&nbsp;&nbsp;&nbsp;o DMS coordinates,<br>
&nbsp;&nbsp;&nbsp;&nbsp;o Decimal coordinates.<br>
- BCH1 et BCH2 control code status (if in yellow, it means that the frame has been corrected to match BCH1/BCH2 code)<br>
- Beacon Hex ID<br>
- Beacon Serial Number (if available)<br>
- Main location device<br>
- Auxiliary location device<br>
      </td>
    </tr>
  </tbody>
</table>

### 🗺️ Map Tab
Map tab is used to display currently selected beacon onto a map.
If other beacons in the list also have a location that is in the range of the current map, they will be displayed too.
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/9d608cfd-50d3-4af6-bc36-605e8466f13c" />
</td>
      <td style="border: none">
<u>Controls:</u><br>
- Keys can be used to move the map<br>
- Encoder can be used to adjust zoom<br>
      </td>
    </tr>
  </tbody>
</table>

### 🔗 QR Tab
QR tab shows a QR code that can be scanned to access beacon's location or beacon details from [SARSAT Beacon Hex Decoder service](https://decoder2.herokuapp.com/decode)
<table>
  <tbody>
    <tr>
      <td style="border: none" width="270">
<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/11ce1e35-374b-436f-a44e-7a4b85be086f" />
</td>
      <td style="border: none">
<u>QR Tab:</u><br>
- QR option field can be used to chose between <code>Map</code> and <code>Detail</code> QR code:<br>
&nbsp;&nbsp;&nbsp;&nbsp;o <code>Map</code> QR code can be scanned to link to the beacon's coordinates in Maps<br>
&nbsp;&nbsp;&nbsp;&nbsp;o <code>Detail</code> QR code can be scanned to link to the beacon's details in  <a href="https://decoder2.herokuapp.com/decode">SARSAT Beacon Hex Decoder service</a><br>
- <code>Data</code> area is used to display the actual data content of the beacon's frame<br>
      </td>
    </tr>
  </tbody>
</table>

# ⚙️ Settings
### 📝 <code>SETTINGS/rx_epirb.ini</code> file
In addition to receiver settings, that are available from the UI, other settings can accessed by editing `SETTINGS/rx_epirb.ini` file when **App Settings** is enabled in the global [Settings](Settings#app-settings) menu.

This settings include:
* <code>countdown</code>: duration (in seconds) of the countdown that starts after receiving a frame

### 📝 <code>EPIRN/FREQ.TXT</code> file
The list of frequencies available from the frequency selector comes from <code>EPIRN/FREQ.TXT</code> file.
This file can be edited if one wants to listen for beacons on a frequency not already listed.

Default frequencies are:
+ **406.025 MHz** (406025000)
+ **406.028 MHz** (406028000)
+ **406.037 MHz** (406037000)
+ **406.040 MHz** (406040000)
+ **406.049 MHz** (406049000)
+ **406.052 MHz** (406052000)
+ **406.061 MHz** (406061000)
+ **406.064 MHz** (406064000)
+ **433.025 MHz** (433025000)
+ **144.875 MHz** (144875000)
+ **406.022 MHz** (406022000)
