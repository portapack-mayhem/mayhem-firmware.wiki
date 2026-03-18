# 🎯 Overview

**MDC-1200 TX** application simulates an **MDC-1200** control console, allowing users to send MDC commands over the air to compatible radios.

<img height="360" alt="MDC Console Image" src="[INSERT IMAGE HERE]" />

## 📡 MDC-1200 Protocol

MDC-1200 is a Motorola signaling protocol commonly used for:

* **Radio unit ID and fleet management**
* **Emergency signaling**
* **Status messages**
* **Selective calling**

This application is intended for testing MDC-1200 command sending, useful for **HAM radio enthusiasts**, private networks, or radio console development.

## :warning: **Warning** :warning:

This application only transmits **simulated MDC-1200 command frames**.<br>
It **MUST NOT** be used on production systems or public radio networks without proper authorization, as it could interfere with real communications.


# 📶 Protocol

MDC-1200 frames are encoded using **FSK at 1200 baud** with standard Motorola signaling, including:

* **Unit ID encoding**
* **Emergency and Status signals**
* **Selective calling** with acknowledged responses
