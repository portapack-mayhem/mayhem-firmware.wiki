![image](https://github.com/user-attachments/assets/22ba8419-4d88-41a8-a9ad-0a9092142af1)

# Radio Types + Values Implemented

https://radiosondy.info/

https://sondehub.org/

### MeteoModem M10 
* Latitude
* Longitude
* Altitude
* Battery Voltage
* Serial Number

### MeteoModem M20 
* Latitude
* Longitude
* Altitude

### MeteoModem M2K2
* Latitude
* Longitude
* Altitude
* Battery Voltage

### Vaisala RS41-SG
* Signature
* Serial
* Battery Voltage
* Frame Number
* Altitude
* Latitude
* Longitude

# Checkboxes
### Beep
Enabling "Beep" will cause an RSSI-level dependent beep to occur whenever a packet is received.  (Audio frequency of the beep will correspond to signal strength)
### Log
Enabling "Log" will cause any received packets to be logged in the file /LOGS/SONDE.TXT.
### CRC
Enables CRC checking.

# Map Buttons
### See QR
Press the "See QR" button to generate a Geo URI QR code in the form "geo:latitude,longitude". Scanning the displayed QR code on a cellphone should result in the phone opening its map application to the specified latitude/longitude coordinates.
### See on map
Pressing the "See on map" button opens the world map view to the specified coordinates (the world_map.bin file must be found in the /ADSB folder on the SD card)