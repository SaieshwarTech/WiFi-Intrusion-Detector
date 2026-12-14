# Wi-Fi Deauth / Intrusion Detector

[![Platform](https://img.shields.io/badge/platform-ESP32-blue.svg)](https://www.espressif.com/en/products/socs/esp32)
[![Language](https://img.shields.io/badge/language-C%2B%2B%20(Arduino)-orange.svg)](https://www.arduino.cc/)
[![Level](https://img.shields.io/badge/level-Beginner-green.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)
[![Made by SaieshwarTech](https://img.shields.io/badge/made%20by-SaieshwarTech-black.svg)](https://github.com/SaieshwarTech)

> ESP32 in promiscuous mode detects 802.11 deauth frames and alerts on nearby Wi-Fi attacks.

An **ESP32 IoT security** project focused on wireless attack detection, packet sniffing. monitor only.
Part of a 131-project IoT & hardware-security collection by **SaieshwarTech**.

---

## 🧠 Concept
ESP32 in promiscuous mode detects 802.11 deauth frames and alerts on nearby Wi-Fi attacks.

## 🔐 Security Angle
Wireless attack detection, packet sniffing. Monitor only.

## 🛠️ Hardware
`ESP32, buzzer, LED`

## 🧭 Architecture & Data Flow

```mermaid
flowchart LR
    A["Wi-Fi packets<br/>(Input)"] --> B["ESP32<br/>(Controller)"]
    B --> C["Buzzer + Dashboard alert<br/>(Output)"]
    B --> D["Wi-Fi / TLS / MQTT"]
    D --> E["Backend (Node/Express)"]
    E --> F[("MongoDB")]
    F --> G["Dashboard"]
```

## 📂 Project Structure
```
02-WiFi-Intrusion-Detector/
├── main.ino       # ESP32 starter firmware
├── diagram.txt    # ASCII block / wiring diagram
└── README.md      # this file
```

## 🚀 Getting Started
1. Open `main.ino` in the **Arduino IDE** or **PlatformIO**.
2. Select board **ESP32 Dev Module** and the correct serial port.
3. Wire the hardware per `diagram.txt` (⚠️ ESP32 GPIO is **3.3 V** logic — share a common GND).
4. Upload and open the Serial Monitor at **115200 baud**.

## ⚠️ Security Notes
- Never hardcode Wi-Fi / API secrets — load them securely at runtime.
- Hash any UIDs/PINs; use **TLS** or **signed payloads** for telemetry.
- Attack-style tooling (scanning, jamming/deauth detection, honeypots) — **authorized networks only**.

## 🏷️ Topics
`esp32` `iot` `iot-security` `embedded` `arduino` `cybersecurity` `hardware-security` `firmware` `wifi` `intrusion` `detector`

---

### 👤 Author
**Saieshwar** · [SaieshwarTech](https://github.com/SaieshwarTech)

### 📜 License
Released under the **MIT License** — see [LICENSE](LICENSE). © 2026 Saieshwar.
