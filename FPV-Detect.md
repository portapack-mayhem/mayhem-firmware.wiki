<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/b6b4d531-9e9a-4689-8afc-1c018304845e" />
<img width="240" height="320" alt="image" src="https://github.com/user-attachments/assets/5d0b419e-052e-46b2-86ff-5ba54d33cd32" />

# FPV Detect

**FPV Detect** is a PortaPack application for detecting analog FPV (first-person view) video signals and identifying their channel across the 5.8 GHz band. It covers all standard FPV bands — A, B, E, F, and R — used by most analog drone transmitters and video goggles.

---

## How It Works

FPV Detect lets you select a single band or run **AutoScan** across all bands simultaneously. During a scan, the app steps through each channel, measures signal power, and locks onto the strongest carrier once it exceeds a configurable detection threshold.

To avoid false positives, a simple verification step is built in: the app takes multiple samples and compares the candidate channel's power against its neighbors. It only locks when the center channel clearly stands out from adjacent ones.

Once locked, the app displays RSSI readings and a real-time status indicator — showing whether it's actively scanning, evaluating a candidate, or locked on a signal. An optional audio output lets you monitor the locked channel directly.

When a drone signal is confirmed, the app triggers a **beeping alert** and displays a red **"DRONE FOUND"** label on screen.

---

## Use Cases

### Quick Channel Identification

The primary purpose is to quickly determine whether analog FPV video is present and pinpoint which channel it's on — useful for locating drones or ground stations without manually stepping through every frequency. It replaces the tedious process of using a generic wideband receiver and guessing channels.

### Early Warning / Drone Detection

FPV Detect also serves as an early-warning tool. A drone's VTX signal grows stronger as it approaches, so with AutoScan running you can spot an incoming signal on the FPV bands and receive an audible alert as it gets closer. This makes it particularly useful for perimeter monitoring or tactical awareness scenarios.

---

## ⚠️ False Positives

Be aware that FPV Detect can be triggered by false positives, particularly **indoors or in urban environments** where the 5.8 GHz range is crowded with non-FPV sources. The detection is based on signal power, not video content analysis, so any sufficiently strong emission near an FPV channel frequency can cause a lock.

Common sources of interference in the 5.8 GHz range include:

- **Wi-Fi 5 and Wi-Fi 6/6E routers** — the upper portion of the 5 GHz Wi-Fi band (channels 149–165, around 5.725–5.825 GHz) overlaps directly with FPV frequencies. This is the most common cause of false detections indoors.
- **ISM band devices** — the 5.8 GHz ISM band (5.725–5.875 GHz) is used by various industrial, scientific, and medical equipment, including wireless security cameras, baby monitors, and microwave motion sensors.
- **Radar and DFS signals** — some weather and military radar systems operate in nearby portions of the 5 GHz spectrum, and their emissions can bleed into FPV ranges.
- **Wireless HDMI/video transmitters** — consumer wireless video senders often operate in the 5.8 GHz band and can closely mimic an FPV carrier.
- **Harmonics and intermodulation** — strong transmitters on other bands can produce harmonic or spurious emissions that land on 5.8 GHz frequencies.

If you experience frequent false locks, try raising the detection threshold, scanning a specific band instead of using AutoScan, or moving to an area with less RF congestion. Always verify a detection by listening to the locked channel's audio — an actual analog FPV signal will carry recognizable video buzz, while interference typically sounds like noise or silence.