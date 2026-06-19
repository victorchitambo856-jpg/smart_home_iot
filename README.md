# 🏠 Smart Home IoT — ESP32

A complete home automation system that lets you control a lamp remotely and monitor a room's temperature and humidity in real time, through both a web interface and a native Android application.
---

## 📌 Overview

This project implements a lightweight client-server architecture:
- **ESP32** → embedded HTTP server, connected over Wi-Fi with a static IP address
- **DHT11** → temperature and humidity sensor
- **SRD-05VDC relay** → switches a 220V lamp
- **Web Interface** → control from any browser
- **Android App (Kotlin)** → native mobile client

---

## ⚙️ Features

- 💡 Turn a lamp on/off remotely
- 🌡️ Real-time temperature & humidity readings
- 🔄 Automatic data refresh every 3 seconds
- 🌐 Web interface accessible on the local network
- 📱 Android app with Segmented Control navigation (Lamp Control / Sensors)

---

## 🛠️ Hardware Used

| Component | Role |
|---|---|
| ESP32 DevKit v1 | Wi-Fi microcontroller, embedded HTTP server |
| DHT11 | Temperature and humidity sensor |
| SRD-05VDC-SL-C Relay | Switches the mains-powered lamp (220V) |
| Breadboard + jumper wires | Solderless wiring |
| Lamp + socket + power plug | Controlled electrical load |

---

## 💻 Software Stack

- **Firmware**: C++ (Arduino IDE) — `WiFi.h`, `WebServer.h`, `DHT.h`
- **Mobile App**: Kotlin (Android Studio)
- **Protocol**: HTTP GET

| Endpoint | Action |
|---|---|
| `/ledon` | Activates the relay → lamp ON |
| `/ledoff` | Deactivates the relay → lamp OFF |
| `/read` | Returns temperature and humidity (`T:24.5 H:60.2`) |

---

## 📂 Repository Structure

```
smart_home_iot/
├── firmware/              → Arduino code (.ino) for the ESP32
├── android-app/            → Android Studio project (Kotlin)
├── docs/                   → Detailed report + Technical guide (PDF)
├── circuit-diagram/         → Wiring diagrams (DHT11, relay)
└── media/                  → Photos and videos of the working prototype
```

---

## 🔌 Wiring Summary

**DHT11 → ESP32**
| DHT11 | ESP32 |
|---|---|
| VCC | 3.3V |
| DATA | GPIO4 |
| GND | GND |

**Relay → ESP32**
| Relay | ESP32 |
|---|---|
| VCC | 3.3V |
| GND | GND |
| IN | GPIO5 |

⚠️ Mains wiring (220V) on the relay's COM/NO/NC terminals must always be done with the power plug disconnected.

---

## 🚀 Getting Started

1. Flash the firmware (`firmware/`) to the ESP32 using Arduino IDE
2. Connect the ESP32 and your smartphone to the same Wi-Fi network
3. Access the web interface via the ESP32's static IP, **or**
4. Install the Android app (APK provided in `android-app/`)

---

## 📄 Documentation

- 📘 [Detailed project report](./docs/)
- 📗 [Full technical guide](./docs/)

---

## 👥 Team

- Ilyas Bouguiri
- Victor Chitambo
- Ismail Mohamed Bouzahrar
- Youssef Zailachi

**Supervisor:** Prof. Saad Chakkor
**Program:** GSTR1 — ENSA Tangier

---

## 📜 License

Academic project — for educational purposes.
