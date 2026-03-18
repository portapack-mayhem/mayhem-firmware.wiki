# 🎯 Overview

**P25 Control Channel TX** is an application that simulates a **Project 25 (P25) trunked radio control channel**. It allows users to generate and transmit a configurable P25 control channel for testing radios, receivers, and decoding software.

<img height="360" alt="P25 Control Channel Emulator Image" src="[INSERT IMAGE HERE]" />

The application allows users to configure core trunking parameters such as:

* **NAC (Network Access Code)**
* **WACN (Wide Area Communication Network ID)**
* **System ID**
* **RFSS (RF Subsystem ID)**
* **Site ID**
* **Talkgroup IDs (TG)**
* **Voice Channel (VCH) assignments**

When **Voice Channel (VCH) emulation** is enabled, the system will simulate **active voice calls** by generating trunking channel grant messages that instruct radios to move to the configured voice channel. This allows radios to behave as if a real P25 system is operating.

This makes the application useful for:

* **Testing P25 receivers**
* **Developing trunking decoders**
* **Radio firmware experimentation**
* **Lab environments for SDR development**

---

## :warning: **Warning** :warning:

This application **transmits a simulated P25 trunked control channel**.

Transmitting on frequencies that you are **not licensed or authorized to use may be illegal** and could interfere with real radio systems, including **public safety communications**.

Only use this software:

* On **licensed frequencies**
* On **amateur bands where permitted**
* Inside **RF shielded environments**
* With **dummy loads or lab setups**

The author assumes **no responsibility for misuse** of this software. Always follow **local radio regulations and licensing requirements**.

---

## 📶 Protocol

P25 Phase 1 control channels use **C4FM modulation at 9600 baud** and broadcast continuous trunking data that coordinates activity across the system.

This application generates key P25 trunking elements including:

* **Network Access Code (NAC)**
* **Wide Area Communication Network (WACN)**
* **System ID**
* **RFSS / Site identification**
* **Talkgroup channel grants**
* **Voice channel assignments**

The generated control channel behaves similarly to a real P25 trunked system, allowing radios and decoders to lock onto the signal and follow simulated traffic.
