This section provides a set of utilities that can be used to configure some aspects of the PortaPack and are described below. Settings are saved in persistent memory.

## AppManager

Allow you to hide/unhide application, and set/unset the autostart application.

![image](https://private-user-images.githubusercontent.com/3157857/400222750-d176fcb9-976e-4b4a-b934-a3cd734831ee.png)

## App Settings

Settings for each app are saved in corresponding .ini files in the /SETTINGS folder to maintain persistence, if a formatted SD card is installed. An updated .ini file is saved whenever the app is closed. To reset an app to default settings, the corresponding .ini file may be safely deleted and a new file will be created automatically when the app is subsequently executed. Alternatively, individual lines in the file may be deleted to reset only a subset of application settings. For debug purposes, note that some additional configuration settings may be found in the .ini file that are not configurable in the app itself.

![SCR_0043](https://private-user-images.githubusercontent.com/129641948/298661707-45f0ac0b-d822-44f8-a643-9cf54c017c84.PNG)
![SCR_0046](https://private-user-images.githubusercontent.com/129641948/298662736-06c05ef9-d599-49c0-8c7c-9afd2a1c4a70.PNG)
![SCR_0048](https://private-user-images.githubusercontent.com/129641948/298663841-e101d06c-7f5e-4112-a635-cbbf8c6d9bea.PNG)

### Blacklist

To disable specific apps completely, a text file named "blacklist" can be created manually in the SETTINGS folder using the Notepad application.
Unwanted applications should be listed in this file using their case-sensitive application name (text that appears under the app's screen icon), and they will be disabled (hidden) effective on the next boot.
List one application per line. (Requires 1.8.0+ firmware and an SD card)

![SCR_0044](https://private-user-images.githubusercontent.com/129641948/298661820-9687c092-6c7d-42bd-b075-bb81b3871245.PNG)
![SCR_0045](https://private-user-images.githubusercontent.com/129641948/298661850-876df1ef-2faa-4051-9e8c-475337b584b4.PNG)

## Audio

This setting allows adjustment of the following audio parameters:

* Tone Key (CTCSS) mixer setting when transmitting in Soundboard or Mic apps, as a percent of the audio level (range: 10–99%).
* Audio Beep on speaker/headphone in certain apps when receiving a data packet (not all apps support this).

![SCR_0092](https://private-user-images.githubusercontent.com/129641948/318215729-9ba259a4-ed18-4083-8c04-ec96fa7edda7.PNG)

## Battery

This settings only affect how the battery status will be displayed, it won't affect the charging behavior.
The Battery menu is only shown when a battery management IC is detected (e.g. on H4M and devices with compatible hardware).

In this menu, you can choose the battery calculation method or reset values.

Override:

* checked = voltage based
* unchecked = ic based

In newer firmware versions, there is also the checkbox 'Charge hint', which shows a blue battery icon at the top menu bar, if the battery is charging.

* checked = show blue battery icon on top, while charging
* unchecked = don't show extra indicator while charging

The IC 'learns' when the battery is full or empty and provides the % based on the former charging cycles. If the value is unreasonable or the battery is replaced, use the 'Reset' button. This will set the history to 0 and let the IC start to learn again.

![image](https://private-user-images.githubusercontent.com/117489865/567452241-8c3101ba-e7d2-4a03-a4c8-5bec3db06b40.PNG)

## Button Speed

![image](https://private-user-images.githubusercontent.com/117489865/567452537-85467b55-3367-4aa9-b9e6-8fd07076d2be.PNG)

Adjusts the response time when a button is held down. Three options can each be set to Normal or Fast:

* Repeat delay — how long before a held button starts repeating
* Repeat speed — how quickly the held button repeats
* Long press delay — how long a button must be held to trigger a long-press action

## Calibration

![SCR_0036](https://private-user-images.githubusercontent.com/129641948/298656112-8ffcbfde-6261-4d64-a1ce-5704f8f8b741.PNG)

This provides an app for the calibration of the touch screen and alignment by following on screen instruction.

You have to keep pressed for at least a second on each target for the app to guess the touch area correctly and show next target on release.

## Touchscreen Threshold

![image](https://private-user-images.githubusercontent.com/117489865/567453088-e92dd5c5-ba58-4601-91d9-7660afd3f925.PNG)

The touchscreen's resistance detection layer can be eventually wore out (it's inside the soft layer so use screen protector won't slow it down) by using it, or it's originally bad quality, so you maybe need to tune the threshold if you can't touch an area, or some region are kept pressing even if you are not pressing it (which causes the back light keeps on forever because the device think you are keep touching the screen)

In the best case the threshold should be 1, but considering the most case that the layer already kind of damaged, we default it to 32. The threshold value range is 1 to 1023.

If you are having issues listed above, just press Auto detect, and follow the guide, and it will automatically tune to a value that good for your device.

When auto detecting, don't touch the screen, until count down finished. otherwise it will give you a bad value. But don't worry if you mistakenly touched, just need to start over and nothing bad would happen.

## Config Mode

In some cases a PortaPack may start up intermittently in Config Menu mode, such as when the power button is pressed twice rapidly, or if a little electrical noise occurs when a USB cable is attached. If this occurs frequently (dark screen and blinking LEDs), the Config Menu code can be disabled using the Settings -> Config Mode app (which sets a flag in persistent memory to disable Config Menu activation).

![SCR_0037](https://private-user-images.githubusercontent.com/129641948/298656524-28b4fd52-ec77-4f14-9b56-300ef2ce75c1.PNG)

## Converter

Set up convert or down convert mode.

![image](https://private-user-images.githubusercontent.com/3157857/313415971-d64cb3b2-a9f1-4f1d-bde8-9cab3f0c8b34.png)

Widgets:

* show / hide icon, hiding will also disable any up / down conversion
* enable / disable converter
* (+) or (-) set the offset sign
* set the offset

When using an upconverter it's common to use an offset to access the correct frequency. As an example, if you want to use a HamItUp which is designed to listen from 60KHz to 30MHz, you'll need to tune your PortaPack to 125 MHz (or any other frequency used in the upconverter local oscillator) + the frequency you need.

Doing the calculation and tuning while adding the frequencies can be a bit tedious. Don't worry: just got into your PortaPack's settings, Radio menu, and set the shifting you need. You can set up conversion (+) or down conversion (-) in the Settings/Converter menu.

When the option is on, the displayed frequency is the one you want to tune in, and the real tuned frequency is displayed frequency plus or minus offset.
When the option is off, the displayed frequency is the one you want to tune in, and the real tuned frequency is the displayed frequency.

You can turn it on and off using the checkbox while in Radio menu, or using the top bar icon 'Freq', with an arrow telling you if it's up or down conversion.

> Note: This has the same effect as using the top bar 'Freq' icon. While in the radio menu, the synchronization of the top bar 'Freq' status and the checkbox is not implemented when toggling the top bar 'up' icon. The status is saved, and the last to talk is setting the status.

## Date/Time

Set the date and time which will appear on the home screen (if enabled), in log entries, and file time stamps. A coin cell is required to keep the time updated when the PortaPack is off. If the coin cell battery is dead/missing but there is an SD card, the date will be advanced by 1 day every time the Portapack is rebooted, so that log entries/files will be in chronologically ascending order.

![SCR_0034](https://private-user-images.githubusercontent.com/129641948/298646222-22e1660a-ef1e-429b-af6d-81a8f612b893.PNG)

If Daylight Savings Time (DST) is enabled, the time is advanced by one hour during the indicated date range specified as the Nth Day-of-Week in Nth Month (note that the time displayed on this screen is assumed to already be corrected for DST so the time entered should be the same as appears on other clocks). To learn the Daylight Savings Time date range for your area, see [[Wikipedia Daylight Savings Time By Country](https://en.wikipedia.org/wiki/Daylight_saving_time_by_country)](https://en.wikipedia.org/wiki/Daylight_saving_time_by_country). The precise *hour* of the time change is as shown on the screen and is not configurable.

Note that it takes about a second to save the time when the Save button is pressed. Daylight Savings Time is supported in firmware version 2.0.0 or higher.

## Display

Limits the screen brightness using a software overlay (has a small performance impact when enabled). This is not a real backlight voltage change but adjusts all rendered colors — it is effective for reducing eye strain at night.

![image](https://private-user-images.githubusercontent.com/117489865/567452882-1dd6c00f-941d-43df-8db4-bb4681fc9048.PNG)

Available brightness levels: 12.5%, 25%, 50%.
Brightness may also be adjusted by clicking the brightness icon on the status bar.
An IPS Screen checkbox is also available — enable this if your PortaPack has an IPS display panel, and reboot to apply.

### What if you enabled dark brightness and now in sunlight and can't see the screen?

The brightness icon is the most top-right button on screen, thus you can: boot, press many times right and up arrow button, then press center button, so you can adjust the brightness even if you can't see the screen.

![SCR_0068](https://private-user-images.githubusercontent.com/129641948/305120994-47d907fa-2bc4-44db-84de-a048e87dc857.PNG)

## Encoder Dial

Allows the sensitivity of the encoder dial position between Low, Normal, and High (this adjusts the number of steps for a full rotation). The rotation rate multiplier adjusts the number of steps that occur when the dial is rotated faster, for faster scrolling through frequencies, file lists, volume setting, etc. The direction can also be set to Normal or Reverse.

![SCR_0067](https://private-user-images.githubusercontent.com/129641948/305120057-fcfb7208-32ce-4e06-a2cb-07b238425f2b.PNG)

## FreqCorrect

Set TX and/or RX Frequency correction in Hz.

![PORTAPACK_FREQCORRECTION](https://private-user-images.githubusercontent.com/3157857/239756396-4c313bb6-1125-4b43-8b1b-c3721f3041b1.png)

A value between [-4,+4] MHz of correction is accepted, else it's truncated due to the variable used in persistent memory.

Use the '+' or '-' field to change to correction mode (addition or subtraction).

Use the MHz RX and MHz TX field to set the correction in each mode.

Settings are automatically saved in persistent memory.

## Menu Color

The Menu Color app can be used to change the background color scheme of the app menu buttons from the default grey to suit your preference.

![SCR_0080](https://private-user-images.githubusercontent.com/129641948/305484297-502ad48c-c6a5-40d7-ac06-ea6193303864.PNG)
![SCR_0081](https://private-user-images.githubusercontent.com/129641948/305484300-45ceb64e-7dcc-40b1-b832-0d428ea02e42.PNG)

## P.Memory Mgmt

Set persistent memory options.

![SCR_0039](https://private-user-images.githubusercontent.com/129641948/298657009-7abd585c-1eaa-45b5-beb7-c7da27ddaa5d.PNG)

There are 256 bytes of persistent memory where settings are saved when there is a working coin battery. Note that a dead/missing coin battery will not prevent startup or display any messages, but settings will be lost after a power cycle. To prevent this, settings may be stored in a file on the SD card versus in the persistent memory, if enabled.

Widgets:

* Use SD card for P.Mem: if checked the firmware will try to load last saved settings at startup. The checkbox is configuring a flag file under SETTINGS for it to work without coin battery.
* Save P.Mem to SD card: save actual persistent memory onto the SD card
* Load P.Mem from SD Card: manually load persistent memory from SD card
* Reset P.Mem to defaults: reset the persistent memory to factory defaults

## QR code

Set the size of the displayed QR code in the RadioSonde app. (As of the n_240322 build, the regular QR code is displayed larger and this settings screen is no longer available)

![SCR_0042](https://private-user-images.githubusercontent.com/129641948/298656676-735bf4c0-24fa-4c2d-b84b-6551ff8d15b9.PNG)

## Radio

In the radio section there are three options,

1. Enable/disable the Clock Output. (it can be activated / deactivated by top title bar (CLKout icon) or through that radio menu (check-box)

> Note 1 : In r9 Hackrf platform , due to our complex fw Architecture and usage of Si5351A , we have fixed the synthetized CLK out freq to 10Mhz.

> Note 2 : In all previous r1 to r8 Hackrf platforms , as we are using Si5351C, we do not have that limitation , and user can change the CLKOUT frequency between 4 kHz to 60000 kHz; press OK when the frequency is highlighted to select which digit position to modify and then use the encoder to scroll through the digit values. (it works with both clock references, the internal Hackrf (25Mhz) and the external -when available- from Portapack (TCXO 10Mhz ). Once enabled the CLK\_out , the new introduced frequency will be updated to the CLK\_out port, as soon as you press below SAVE button.

> ![image](https://private-user-images.githubusercontent.com/86470699/292782347-5c44e075-cf84-4f8f-8ca6-a7979c1bf4aa.png)

> Note 3 : Zooming previous picture , when the unit detects that external CLOCK\_in -usually 10Mhz reference- (from Portapack or from external source) , it is indicated in the top title CLK\_in icon
> with some top arrow below the icon (right picture) . In case of no detection , it is indicated with some "X" below the icon (left picture),and in that case, the system takes the internal 25Mhz Hackrf clock reference.

> ![image](https://private-user-images.githubusercontent.com/86470699/292847394-820c12d9-c724-48ed-ba1d-f3c31e096a07.png)

> Warning note : be awared that some of current market Portapack boards may have an integrated low ppm TCXO 10Mhz clock generator mounted, and when it is built in, it is connected in parallel to the external Hackrf CLK\_in port connector. So in that special case , that internal PP clock signal is present always in the SMA CLK\_in connector (this s a strange case, because in those devices, CLK\_in is behaving as real embedded ref. output of internal TCXO 10Mhz clock) , and you should better not connect any other external signal generator there (unless you dissassembly the Portapack from Hackrf) , because otherwise, you will connect two clock signal generators in parallel -the embedded one to the external one -, and you may damage that Portapack TCXO clock IC circuit.

> Here below , you can see two different examples of the embedded TCXO 10Mhz ref. clock,
> in a PP H1 brd (left side ) , PP H2 brd (right side) boards :

> ![image](https://private-user-images.githubusercontent.com/86470699/292843956-ad83b637-4532-4ea8-994b-4372a38f9d15.png)

2. Enable/disable the Antenna Bias voltage. (it can be activated / deactivated by top title bar (DC bias icon) : yellow icon means activated, or through that radio menu (check-box). If enabled, ensure that all devices attached to the antenna connector can accept a DC bias voltage.
3. Enable/disable the External TCXO Clock input. (it can be activated / deactivated by that radio menu (check-box).
   Sometimes, in low battery charge voltage, or other low output TCXO voltage amplitude (much lower than the expected 3.3V pk-pk
   from ground) , we may have some boot problems with that
   external TCXO signal and in that case, we may want to deactivate it.

## SD Card

Enables higher speed access to the SD card (only works on higher-speed SD card models).

![SCR_0040](https://private-user-images.githubusercontent.com/129641948/298657914-ec2409fc-f830-4a48-8328-8e386e131491.PNG)

Use the Test button to try it before saving this setting in persistent memory.
Files may not be read or written properly if this is enabled on a slower SD card.

## Splash settings

Configures the splash screen shown at power-up.

![image](https://private-user-images.githubusercontent.com/117489865/567452310-2c57f656-4d39-4eca-b9d3-0443b04e94e6.PNG)

* Show splash — enable or disable the splash screen at boot.
* Random splash on boot — if enabled, a random image from the SPLASH/ folder on the SD card is shown at each boot. If a fixed splash.bmp file is selected, random mode is disabled.
* Select picture — browse the SPLASH/ folder on the SD card to pick a specific splash image.

## Theme

Choose the global theme color, that will also be applied to apps. Available themes: Default (Grey), Yellow, Aqua, Green, Red, Dark. A restart is required to fully apply the new theme.
Override "Menu Color" with the theme one, or keep the one selected in "Menu Color"

![image](https://private-user-images.githubusercontent.com/3157857/400221765-cc46c4df-53a7-402e-96c8-7ee3befda184.png)

## TX Limit

Limits the RF transmit gain globally across all applications.

![image](https://private-user-images.githubusercontent.com/117489865/567451989-bbac886d-0df8-41d6-9e34-d833a9054563.PNG)

* Disable TX — disables all transmit functionality.
* Disable TX Amp — disables the TX amplifier stage.
* TX Max Gain — sets the maximum allowed TX gain (range: 0–47 dB).

## User Interface

![SCR_0041](https://private-user-images.githubusercontent.com/129641948/298657415-a5565fa3-48ae-4ff2-9452-e4882b86b616.PNG)

The UI interface setting for the following can be Enabled (tick) or Disabled (x) or selected value for the backlight timeout:

* Touchscreen can be enabled or disabled.
* Backlight off after 5, 15, 30 seconds, 1, 3, 5, 10 minutes, or 1 hour; or never (default).
* Show the clock — selects whether to display the clock on the home screen, and whether to show time only or time and date.
* Back button in menu — Enables a "Back" button on all menu screens.
* Show/Hide Status Icons — Select which status bar icons are visible or hidden. Available icons: Camera (screenshot), Sleep, Stealth, Converter, Bias Tee, Clock, Mute, Brightness, SD Card. Speaker is only shown on devices with AK4951 codec; Battery Icon and Battery Text are only shown when a battery management IC is detected.

> Note: The splash screen is configured separately under Settings → Splash settings.This section provides a set of utilities that can be used to configure some aspects of the PortaPack and are described below. Settings are saved in persistent memory.

## AppManager

Allow you to hide/unhide application, and set/unset the autostart application.

![image](https://private-user-images.githubusercontent.com/3157857/400222750-d176fcb9-976e-4b4a-b934-a3cd734831ee.png)

## App Settings

Settings for each app are saved in corresponding .ini files in the /SETTINGS folder to maintain persistence, if a formatted SD card is installed. An updated .ini file is saved whenever the app is closed. To reset an app to default settings, the corresponding .ini file may be safely deleted and a new file will be created automatically when the app is subsequently executed. Alternatively, individual lines in the file may be deleted to reset only a subset of application settings. For debug purposes, note that some additional configuration settings may be found in the .ini file that are not configurable in the app itself.

![SCR_0043](https://private-user-images.githubusercontent.com/129641948/298661707-45f0ac0b-d822-44f8-a643-9cf54c017c84.PNG)
![SCR_0046](https://private-user-images.githubusercontent.com/129641948/298662736-06c05ef9-d599-49c0-8c7c-9afd2a1c4a70.PNG)
![SCR_0048](https://private-user-images.githubusercontent.com/129641948/298663841-e101d06c-7f5e-4112-a635-cbbf8c6d9bea.PNG)

### Blacklist

To disable specific apps completely, a text file named "blacklist" can be created manually in the SETTINGS folder using the Notepad application.
Unwanted applications should be listed in this file using their case-sensitive application name (text that appears under the app's screen icon), and they will be disabled (hidden) effective on the next boot.
List one application per line. (Requires 1.8.0+ firmware and an SD card)

![SCR_0044](https://private-user-images.githubusercontent.com/129641948/298661820-9687c092-6c7d-42bd-b075-bb81b3871245.PNG)
![SCR_0045](https://private-user-images.githubusercontent.com/129641948/298661850-876df1ef-2faa-4051-9e8c-475337b584b4.PNG)

## Audio

This setting allows adjustment of the following audio parameters:

* Tone Key (CTCSS) mixer setting when transmitting in Soundboard or Mic apps, as a percent of the audio level (range: 10–99%).
* Audio Beep on speaker/headphone in certain apps when receiving a data packet (not all apps support this).

![SCR_0092](https://private-user-images.githubusercontent.com/129641948/318215729-9ba259a4-ed18-4083-8c04-ec96fa7edda7.PNG)

## Battery

This settings only affect how the battery status will be displayed, it won't affect the charging behavior.
The Battery menu is only shown when a battery management IC is detected (e.g. on H4M and devices with compatible hardware).

In this menu, you can choose the battery calculation method or reset values.

Override:

* checked = voltage based
* unchecked = ic based

In newer firmware versions, there is also the checkbox 'Charge hint', which shows a blue battery icon at the top menu bar, if the battery is charging.

* checked = show blue battery icon on top, while charging
* unchecked = don't show extra indicator while charging

The IC 'learns' when the battery is full or empty and provides the % based on the former charging cycles. If the value is unreasonable or the battery is replaced, use the 'Reset' button. This will set the history to 0 and let the IC start to learn again.

![image](https://private-user-images.githubusercontent.com/117489865/567452241-8c3101ba-e7d2-4a03-a4c8-5bec3db06b40.PNG)

## Button Speed

![image](https://private-user-images.githubusercontent.com/117489865/567452537-85467b55-3367-4aa9-b9e6-8fd07076d2be.PNG)

Adjusts the response time when a button is held down. Three options can each be set to Normal or Fast:

* Repeat delay — how long before a held button starts repeating
* Repeat speed — how quickly the held button repeats
* Long press delay — how long a button must be held to trigger a long-press action

## Calibration

![SCR_0036](https://private-user-images.githubusercontent.com/129641948/298656112-8ffcbfde-6261-4d64-a1ce-5704f8f8b741.PNG)

This provides an app for the calibration of the touch screen and alignment by following on screen instruction.

You have to keep pressed for at least a second on each target for the app to guess the touch area correctly and show next target on release.

## Touchscreen Threshold

![image](https://private-user-images.githubusercontent.com/117489865/567453088-e92dd5c5-ba58-4601-91d9-7660afd3f925.PNG)

The touchscreen's resistance detection layer can be eventually wore out (it's inside the soft layer so use screen protector won't slow it down) by using it, or it's originally bad quality, so you maybe need to tune the threshold if you can't touch an area, or some region are kept pressing even if you are not pressing it (which causes the back light keeps on forever because the device think you are keep touching the screen)

In the best case the threshold should be 1, but considering the most case that the layer already kind of damaged, we default it to 32. The threshold value range is 1 to 1023.

If you are having issues listed above, just press Auto detect, and follow the guide, and it will automatically tune to a value that good for your device.

When auto detecting, don't touch the screen, until count down finished. otherwise it will give you a bad value. But don't worry if you mistakenly touched, just need to start over and nothing bad would happen.

## Config Mode

In some cases a PortaPack may start up intermittently in Config Menu mode, such as when the power button is pressed twice rapidly, or if a little electrical noise occurs when a USB cable is attached. If this occurs frequently (dark screen and blinking LEDs), the Config Menu code can be disabled using the Settings -> Config Mode app (which sets a flag in persistent memory to disable Config Menu activation).

![SCR_0037](https://private-user-images.githubusercontent.com/129641948/298656524-28b4fd52-ec77-4f14-9b56-300ef2ce75c1.PNG)

## Converter

Set up convert or down convert mode.

![image](https://private-user-images.githubusercontent.com/3157857/313415971-d64cb3b2-a9f1-4f1d-bde8-9cab3f0c8b34.png)

Widgets:

* show / hide icon, hiding will also disable any up / down conversion
* enable / disable converter
* (+) or (-) set the offset sign
* set the offset

When using an upconverter it's common to use an offset to access the correct frequency. As an example, if you want to use a HamItUp which is designed to listen from 60KHz to 30MHz, you'll need to tune your PortaPack to 125 MHz (or any other frequency used in the upconverter local oscillator) + the frequency you need.

Doing the calculation and tuning while adding the frequencies can be a bit tedious. Don't worry: just got into your PortaPack's settings, Radio menu, and set the shifting you need. You can set up conversion (+) or down conversion (-) in the Settings/Converter menu.

When the option is on, the displayed frequency is the one you want to tune in, and the real tuned frequency is displayed frequency plus or minus offset.
When the option is off, the displayed frequency is the one you want to tune in, and the real tuned frequency is the displayed frequency.

You can turn it on and off using the checkbox while in Radio menu, or using the top bar icon 'Freq', with an arrow telling you if it's up or down conversion.

> Note: This has the same effect as using the top bar 'Freq' icon. While in the radio menu, the synchronization of the top bar 'Freq' status and the checkbox is not implemented when toggling the top bar 'up' icon. The status is saved, and the last to talk is setting the status.

## Date/Time

Set the date and time which will appear on the home screen (if enabled), in log entries, and file time stamps. A coin cell is required to keep the time updated when the PortaPack is off. If the coin cell battery is dead/missing but there is an SD card, the date will be advanced by 1 day every time the Portapack is rebooted, so that log entries/files will be in chronologically ascending order.

![SCR_0034](https://private-user-images.githubusercontent.com/129641948/298646222-22e1660a-ef1e-429b-af6d-81a8f612b893.PNG)

If Daylight Savings Time (DST) is enabled, the time is advanced by one hour during the indicated date range specified as the Nth Day-of-Week in Nth Month (note that the time displayed on this screen is assumed to already be corrected for DST so the time entered should be the same as appears on other clocks). To learn the Daylight Savings Time date range for your area, see [[Wikipedia Daylight Savings Time By Country](https://en.wikipedia.org/wiki/Daylight_saving_time_by_country)](https://en.wikipedia.org/wiki/Daylight_saving_time_by_country). The precise *hour* of the time change is as shown on the screen and is not configurable.

Note that it takes about a second to save the time when the Save button is pressed. Daylight Savings Time is supported in firmware version 2.0.0 or higher.

## Display

Limits the screen brightness using a software overlay (has a small performance impact when enabled). This is not a real backlight voltage change but adjusts all rendered colors — it is effective for reducing eye strain at night.

![image](https://private-user-images.githubusercontent.com/117489865/567452882-1dd6c00f-941d-43df-8db4-bb4681fc9048.PNG)

Available brightness levels: 12.5%, 25%, 50%.
Brightness may also be adjusted by clicking the brightness icon on the status bar.
An IPS Screen checkbox is also available — enable this if your PortaPack has an IPS display panel, and reboot to apply.

### What if you enabled dark brightness and now in sunlight and can't see the screen?

The brightness icon is the most top-right button on screen, thus you can: boot, press many times right and up arrow button, then press center button, so you can adjust the brightness even if you can't see the screen.

![SCR_0068](https://private-user-images.githubusercontent.com/129641948/305120994-47d907fa-2bc4-44db-84de-a048e87dc857.PNG)

## Encoder Dial

Allows the sensitivity of the encoder dial position between Low, Normal, and High (this adjusts the number of steps for a full rotation). The rotation rate multiplier adjusts the number of steps that occur when the dial is rotated faster, for faster scrolling through frequencies, file lists, volume setting, etc. The direction can also be set to Normal or Reverse.

![SCR_0067](https://private-user-images.githubusercontent.com/129641948/305120057-fcfb7208-32ce-4e06-a2cb-07b238425f2b.PNG)

## FreqCorrect

Set TX and/or RX Frequency correction in Hz.

![PORTAPACK_FREQCORRECTION](https://private-user-images.githubusercontent.com/3157857/239756396-4c313bb6-1125-4b43-8b1b-c3721f3041b1.png)

A value between [-4,+4] MHz of correction is accepted, else it's truncated due to the variable used in persistent memory.

Use the '+' or '-' field to change to correction mode (addition or subtraction).

Use the MHz RX and MHz TX field to set the correction in each mode.

Settings are automatically saved in persistent memory.

## Menu Color

The Menu Color app can be used to change the background color scheme of the app menu buttons from the default grey to suit your preference.

![SCR_0080](https://private-user-images.githubusercontent.com/129641948/305484297-502ad48c-c6a5-40d7-ac06-ea6193303864.PNG)
![SCR_0081](https://private-user-images.githubusercontent.com/129641948/305484300-45ceb64e-7dcc-40b1-b832-0d428ea02e42.PNG)

## P.Memory Mgmt

Set persistent memory options.

![SCR_0039](https://private-user-images.githubusercontent.com/129641948/298657009-7abd585c-1eaa-45b5-beb7-c7da27ddaa5d.PNG)

There are 256 bytes of persistent memory where settings are saved when there is a working coin battery. Note that a dead/missing coin battery will not prevent startup or display any messages, but settings will be lost after a power cycle. To prevent this, settings may be stored in a file on the SD card versus in the persistent memory, if enabled.

Widgets:

* Use SD card for P.Mem: if checked the firmware will try to load last saved settings at startup. The checkbox is configuring a flag file under SETTINGS for it to work without coin battery.
* Save P.Mem to SD card: save actual persistent memory onto the SD card
* Load P.Mem from SD Card: manually load persistent memory from SD card
* Reset P.Mem to defaults: reset the persistent memory to factory defaults

## QR code

Set the size of the displayed QR code in the RadioSonde app. (As of the n_240322 build, the regular QR code is displayed larger and this settings screen is no longer available)

![SCR_0042](https://private-user-images.githubusercontent.com/129641948/298656676-735bf4c0-24fa-4c2d-b84b-6551ff8d15b9.PNG)

## Radio

In the radio section there are three options,

1. Enable/disable the Clock Output. (it can be activated / deactivated by top title bar (CLKout icon) or through that radio menu (check-box)

> Note 1 : In r9 Hackrf platform , due to our complex fw Architecture and usage of Si5351A , we have fixed the synthetized CLK out freq to 10Mhz.

> Note 2 : In all previous r1 to r8 Hackrf platforms , as we are using Si5351C, we do not have that limitation , and user can change the CLKOUT frequency between 4 kHz to 60000 kHz; press OK when the frequency is highlighted to select which digit position to modify and then use the encoder to scroll through the digit values. (it works with both clock references, the internal Hackrf (25Mhz) and the external -when available- from Portapack (TCXO 10Mhz ). Once enabled the CLK\_out , the new introduced frequency will be updated to the CLK\_out port, as soon as you press below SAVE button.

> ![image](https://private-user-images.githubusercontent.com/86470699/292782347-5c44e075-cf84-4f8f-8ca6-a7979c1bf4aa.png)

> Note 3 : Zooming previous picture , when the unit detects that external CLOCK\_in -usually 10Mhz reference- (from Portapack or from external source) , it is indicated in the top title CLK\_in icon
> with some top arrow below the icon (right picture) . In case of no detection , it is indicated with some "X" below the icon (left picture),and in that case, the system takes the internal 25Mhz Hackrf clock reference.

> ![image](https://private-user-images.githubusercontent.com/86470699/292847394-820c12d9-c724-48ed-ba1d-f3c31e096a07.png)

> Warning note : be awared that some of current market Portapack boards may have an integrated low ppm TCXO 10Mhz clock generator mounted, and when it is built in, it is connected in parallel to the external Hackrf CLK\_in port connector. So in that special case , that internal PP clock signal is present always in the SMA CLK\_in connector (this s a strange case, because in those devices, CLK\_in is behaving as real embedded ref. output of internal TCXO 10Mhz clock) , and you should better not connect any other external signal generator there (unless you dissassembly the Portapack from Hackrf) , because otherwise, you will connect two clock signal generators in parallel -the embedded one to the external one -, and you may damage that Portapack TCXO clock IC circuit.

> Here below , you can see two different examples of the embedded TCXO 10Mhz ref. clock,
> in a PP H1 brd (left side ) , PP H2 brd (right side) boards :

> ![image](https://private-user-images.githubusercontent.com/86470699/292843956-ad83b637-4532-4ea8-994b-4372a38f9d15.png)

2. Enable/disable the Antenna Bias voltage. (it can be activated / deactivated by top title bar (DC bias icon) : yellow icon means activated, or through that radio menu (check-box). If enabled, ensure that all devices attached to the antenna connector can accept a DC bias voltage.
3. Enable/disable the External TCXO Clock input. (it can be activated / deactivated by that radio menu (check-box).
   Sometimes, in low battery charge voltage, or other low output TCXO voltage amplitude (much lower than the expected 3.3V pk-pk
   from ground) , we may have some boot problems with that
   external TCXO signal and in that case, we may want to deactivate it.

## SD Card

Enables higher speed access to the SD card (only works on higher-speed SD card models).

![SCR_0040](https://private-user-images.githubusercontent.com/129641948/298657914-ec2409fc-f830-4a48-8328-8e386e131491.PNG)

Use the Test button to try it before saving this setting in persistent memory.
Files may not be read or written properly if this is enabled on a slower SD card.

## Splash settings

Configures the splash screen shown at power-up.

![image](https://private-user-images.githubusercontent.com/117489865/567452310-2c57f656-4d39-4eca-b9d3-0443b04e94e6.PNG)

* Show splash — enable or disable the splash screen at boot.
* Random splash on boot — if enabled, a random image from the SPLASH/ folder on the SD card is shown at each boot. If a fixed splash.bmp file is selected, random mode is disabled.
* Select picture — browse the SPLASH/ folder on the SD card to pick a specific splash image.

## Theme

Choose the global theme color, that will also be applied to apps. Available themes: Default (Grey), Yellow, Aqua, Green, Red, Dark. A restart is required to fully apply the new theme.
Override "Menu Color" with the theme one, or keep the one selected in "Menu Color"

![image](https://private-user-images.githubusercontent.com/3157857/400221765-cc46c4df-53a7-402e-96c8-7ee3befda184.png)

## TX Limit

Limits the RF transmit gain globally across all applications.

![image](https://private-user-images.githubusercontent.com/117489865/567451989-bbac886d-0df8-41d6-9e34-d833a9054563.PNG)

* Disable TX — disables all transmit functionality.
* Disable TX Amp — disables the TX amplifier stage.
* TX Max Gain — sets the maximum allowed TX gain (range: 0–47 dB).

## User Interface

![SCR_0041](https://private-user-images.githubusercontent.com/129641948/298657415-a5565fa3-48ae-4ff2-9452-e4882b86b616.PNG)

The UI interface setting for the following can be Enabled (tick) or Disabled (x) or selected value for the backlight timeout:

* Touchscreen can be enabled or disabled.
* Backlight off after 5, 15, 30 seconds, 1, 3, 5, 10 minutes, or 1 hour; or never (default).
* Show the clock — selects whether to display the clock on the home screen, and whether to show time only or time and date.
* Back button in menu — Enables a "Back" button on all menu screens.
* Show/Hide Status Icons — Select which status bar icons are visible or hidden. Available icons: Camera (screenshot), Sleep, Stealth, Converter, Bias Tee, Clock, Mute, Brightness, SD Card. Speaker is only shown on devices with AK4951 codec; Battery Icon and Battery Text are only shown when a battery management IC is detected.

> Note: The splash screen is configured separately under Settings → Splash settings.