# 🌱 Automated Irrigation System

An automated smart-farming solution designed to optimize water usage by monitoring soil moisture levels and controlling irrigation pumps without manual intervention.

## ✨ Key Features
- **Real-Time Soil Monitoring:** Continuously reads soil moisture sensor data to detect dry conditions.
- **Automated Pump Control:** Triggers relay modules to turn water pumps ON/OFF based on configurable moisture thresholds.
- **Water Conservation Logic:** Prevents over-watering by enforcing cooldown intervals and checking environmental conditions.
- **System Status Logging:** Displays live sensor readings and pump activity logs for easy monitoring.

## 🛠️ Tech Stack & Hardware
- **Software/Firmware:** [e.g., C++ (Arduino IDE) / Python]
- **Hardware Components:** [e.g., ESP32 / Arduino Uno, Capacitive Soil Moisture Sensor, 5V Relay Module, Submersible Water Pump]
- **Communication:** [e.g., Serial Monitor / Wi-Fi / MQTT]

## 🚀 Setup & Wiring
1. Connect the soil moisture sensor to analog pin `[A0]` and the relay module to digital pin `[D7]` (see `/circuit-diagrams` for the full schematic).
2. Clone this repository:
   ```bash
   git clone https://github.com
   ```
3. Open the source file in `/src`, configure your moisture threshold values, and upload to the microcontroller.

**Screenshots**


<img width="884" height="594" alt="Screenshot 2026-12-19 131712" src="https://github.com/user-attachments/assets/d1b3bf08-5680-4606-89c4-22c5be480516" />
<img width="897" height="599" alt="Screenshot 2026-12-19 131755" src="https://github.com/user-attachments/assets/6b7379c0-c6ca-4e2a-9e05-1675a1e26d81" />


