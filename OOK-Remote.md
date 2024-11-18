# On-Off Keying Remote
![image](https://github.com/user-attachments/assets/accf1444-9f21-4760-8325-a5844de2f0f4)

# Introduction

That application is a lightly enhanced version of the ROOK application by @sasaga.

It was first published in [his blog](https://blog.hawktesters.com/rookremote-on-off-keying-for-to-portapack-hackrf/), then it made it's way to our repository, and finally it got a bit of tuning, ending up like is is now.

The original author also made a nice presentation video, that you should also watch and like. [See it here !](https://www.youtube.com/watch?v=8TZzeFMEzXE)

The application allows you to control and utilize On-Off Keying (OOK) modulation. OOK is a simple modulation technique where binary data is transmitted by turning a signal on (1) or off (0). The app provides an interface to easily configure for transmitting OOK signals, enabling you to interact with basic wireless communication systems such as remote controls, RFID devices, toys, or simple telemetry applications.

# Functionality
The application has several cursors that will allow you to modify the signal before it is transmitted and to configure the PP for the transmission such as frequencies and gains.
It also allows you to choose between two options to load the OOK signal at bit level, either by writing it manually or by loading the configuration from an .OOK configuration file. 

### Cursors:

The application has the following cursors:

1. Frequency and gain selector, you can set the frequency and gain to configure the PP for sending transmission.

   ![frequency and gain](https://blog.hawktesters.com/wp-content/uploads/2024/11/Screenshot-2024-11-18-at-7.52.07%E2%80%AFAM.png)

2. Sample Rate(S/Rate), BitTimeStep, Repeat, BitTime, Pause Symbols(Pause/Sym)
    - **S/Rate:** Defines the sample rate of your signal analysis, this cursor takes values such as 250k, 1M, 2M, 5M , 10M ,20M
    - **BitTimeStep:** When you need to modify the value of **BitTime** and they are very high values this will help you to give high numerical jumps in BitTime for example BitTimeStep takes values of 1, 10,100, which indicates that if you have BitTimeStep in 100 the BitTime courses will go from 100 to 100.
    - **Repeat:** Numerical courses that define the number of repetitions of the signal.
    - **BitTime:** The number of symbols of the signal you analyzed and synthesized defined in microseconds.
    - **Pause/Sym:** Pause between symbols of the signal you analyzed and want to synthesize
   ![Sample Rate(S/Rate), BitTimeStep, Repeat, BitTime, Pause Symbols(Pause/Sym)](https://blog.hawktesters.com/wp-content/uploads/2024/11/cursors_2.png)

    - **Payload:** It is a label that shows your defined payload for the OOK transmission.
    - **Button Set:** The Set button will open a modal window so that you can insert your payload from the PP keyboard.
    - **Button Open File:** This button will allow to load the **RemoteOOK** settings from a configuration file in extension **.OOK** from the SD of the PP.
    - **Save  File:** It will allow you to save your configurations in a file.
    - **Loaded:** If you decided to load your settings from a file this tag will show the name from where it was made.
    - **Waveform:** It will display the waveform of your OOK signal.
    - **Button Send:** Starts OOK signal transmission

        ![](https://blog.hawktesters.com/wp-content/uploads/2024/11/cursor_3.png)

## Structure of .OOK configuration files 
What should you keep in mind if you decide to either create your own configuration files or load one into the RemoteOOk application of the PP.

you must comply with the following structure:
- The file must have the extension .OOK
- It should be placed in a directory named "OOKFILES" at the root of the sdcard
- Each parameter must be separated by a space.
- The order of the data is as follows:
   
    `frequency SampleRate SymbolsRate Repeat Pause/Symbols Payload`
    
    Here is an example

    `27000000 1M 1076 4 100 01110111011101110101010101010101010101110111011101110101`