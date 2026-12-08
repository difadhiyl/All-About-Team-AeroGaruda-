# All-About-Team-AeroGaruda-
This repository contains all the final program code developed during the creation of the Garuda Operation project for the Internet of Things course. It includes the final programs from the AeroGaruda team, consisting of a Dashboard (HTML), ESP32, and AI Thinker ESPCAM.

## 📁 Repository Structure
* `AeroGaruda_ESP32_Main_Program` — *Main ESP32 firmware* handling L298N motor control, dual-servo actuation, low-latency MQTT communication, automatic mission reporting to Firebase, non-contact temperature reading (MLX90614), DS3231 RTC with NTP synchronization, and MicroSD data logging.
* `AeroGaruda_Ai Thinker ESPCAM_Main_Program` — *Real-time video streaming firmware* based on AI-Thinker ESP32-CAM (MJPEG stream) with frame quality optimization for live arena monitoring.
* `index.html` — *Merah Putih Web Dashboard* interface for controlling rover movement and servos, monitoring real-time sensor telemetry, viewing the live camera feed, and tracking thermal alerts.

## ⚙️ Architecture & Key Features
* **Low-Latency Control & Telemetry:** Uses the MQTT protocol for responsive real-time rover movement and servo actuation during remote operation.
* **Thermal Detection & Mission Reporting:** Detects heat anomalies (≥ 45°C) via the MLX90614 infrared sensor and automatically updates mission alerts to Firebase Realtime Database over HTTPS.
* **Field-Ready Wi-Fi Setup:** Integrates a WiFiManager captive portal for quick hotspot configuration on-site without re-flashing the firmware.
* **Onboard Blackbox Data Logging:** Records timestamped sensor readings (DS3231 RTC + automatic NTP synchronization) to a MicroSD card with automatic log rotation.

## 🛠️ Hardware Components
* **Microcontrollers:** ESP32 & AI-Thinker ESP32-CAM
* **Actuators:** L298N Motor Driver, 4x DC Motors, 2x Servo Motors
* **Sensors & Modules:** MLX90614 (IR Temperature), DS3231 (RTC), MicroSD Card Module
* **Power Supply:** 12V Battery Pack with dedicated DC-DC Step-Down Buck Converter (12V to 5V)

## 🚀 How to Run the System
1. **Power & Wiring:** Connect the 12V battery to the L298N motor driver and step it down to 5V via the buck converter to power the ESP32 and AI-Thinker ESP32-CAM. Insert a FAT32-formatted MicroSD card into the logger module.
2. **Flash Main ESP32:** Open `AeroGaruda_ESP32_Main_Program` in PlatformIO or Arduino IDE, configure your Firebase and MQTT credentials, and upload. On first boot, connect to the WiFiManager AP to set your hotspot credentials.
3. **Flash ESP32-CAM:** Open `AeroGaruda_Ai Thinker ESPCAM_Main_Program`, select the AI Thinker ESP32-CAM board, upload via FTDI (`GPIO 0` to `GND`), reset the board, and copy the camera stream IP from the Serial Monitor.
4. **Launch Dashboard:** Open `index.html` in a browser on the same network, enter the ESP32-CAM IP address, verify MQTT and Firebase connection status, and operate the rover.
