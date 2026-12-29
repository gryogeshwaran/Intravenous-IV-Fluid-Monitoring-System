# Intravenous-IV-Fluid-Monitoring-System
IoT-Based IV Fluid Monitoring System using ESP32, Load Cell, HX711, LCD and Blynk Cloud for real-time fluid level tracking and low-level alerts.

## 📌 Project Overview

The IoT-Based IV Bag Monitoring System is designed to continuously monitor the remaining intravenous (IV) fluid level in a medical fluid bag using a load cell and ESP32 microcontroller.

The system measures the weight of the IV bag and estimates the remaining fluid volume in millilitres (mL). The information is displayed on an LCD and transmitted to the Blynk IoT platform through Wi-Fi for remote monitoring.

When the fluid level decreases below predefined thresholds, the system activates a buzzer to alert the nearby healthcare personnel.

## 🎯 Project Objectives

- Monitor the remaining IV fluid level in real time.
- Estimate fluid volume based on load cell measurements.
- Display the remaining fluid volume on an LCD.
- Enable remote monitoring through the Blynk IoT platform.
- Generate audio alerts when the fluid level becomes low.
- Reduce the need for continuous manual checking of IV fluid levels.

## 🛠️ Hardware Components

1. ESP32 Development Board
2. Load Cell
3. HX711 Load Cell Amplifier
4. 16×2 I2C LCD Display
5. Buzzer
6. Connecting Wires
7. IV Fluid Bag

## 💻 Software & Technologies

- Arduino IDE
- Embedded C / C++
- Blynk IoT Platform
- Wi-Fi Communication
- Sensor Data Acquisition

## ⚙️ Working Principle

1. The load cell measures the weight of the IV fluid bag.
2. The HX711 module amplifies and converts the load cell signal into digital data.
3. The ESP32 processes the measured weight and estimates the remaining IV fluid volume.
4. The LCD displays the remaining fluid in mL and its percentage.
5. The ESP32 sends real-time monitoring data to the Blynk IoT platform through Wi-Fi.
6. The buzzer generates alerts when the fluid level reaches the configured low-level thresholds.

## 🚨 Alert System

- At or below 50%: Intermittent buzzer alert.
- At or below 20%: Continuous buzzer alert.

## 📱 IoT Monitoring

The Blynk IoT dashboard provides:
- Real-time IV fluid volume monitoring.
- Remaining fluid percentage.
- Remote visualization of monitoring data.

## 🌟 Key Features

- Real-time fluid level monitoring.
- Weight-based fluid volume estimation.
- LCD-based local monitoring.
- Wireless IoT connectivity.
- Remote dashboard monitoring.
- Automatic low-fluid audio alerts.

## 📷 Project Implementation

Add actual project hardware photographs, circuit diagrams, LCD output and Blynk dashboard screenshots here.

## 🔬 Project Status

Prototype development and testing.

## 👨‍💻 Technologies & Skills Demonstrated

ESP32 | Embedded Systems | IoT | Sensor Integration | Load Cell | HX711 | Blynk | LCD Interfacing | Wi-Fi Communication

---

**Note:** This is an academic prototype for monitoring and demonstration. It is not a certified medical device.
