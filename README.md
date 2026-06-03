# 🚁 ESP32 UAV Flight Controller

A fully functional UAV (drone) flight controller built from scratch using the **ESP32 microcontroller**, featuring a **custom-designed PCB** (Eagle EDA), real-time **PID/PI control**, and **FreeRTOS**-based firmware.

---

## 📌 Project Overview

This project implements a complete flight controller system for a quadcopter UAV. The hardware and firmware were designed, built, and validated entirely from scratch — including schematic design, PCB layout, firmware development, and hardware testing using professional test equipment.

---

## ✨ Features

- ✅ Real-time PID/PI control loop for stable flight
- ✅ FreeRTOS-based multitasking firmware
- ✅ Custom PCB designed in Eagle EDA
- ✅ IMU sensor integration (accelerometer + gyroscope)
- ✅ PWM motor control for quadcopter configuration
- ✅ Validated using oscilloscope and logic analyzer
- ✅ Modular and configurable firmware architecture

---

## 🛠️ Hardware

| Component | Details |
|---|---|
| Microcontroller | ESP32 (Dual-core, 240 MHz) |
| IMU Sensor | MPU-6050 (Accelerometer + Gyroscope) |
| Motor Drivers | PWM-based ESC control |
| PCB Design Tool | Eagle EDA (Custom PCB) |
| Power Supply | LiPo Battery with voltage regulation |
| Test Equipment | Oscilloscope, Logic Analyzer |

---

## 💻 Software & Firmware

| Technology | Usage |
|---|---|
| FreeRTOS | Real-time multitasking |
| PID / PI Control | Stabilization algorithm |
| ESP-IDF / Arduino Core | Firmware development |
| C / C++ | Programming language |
| Eagle EDA | PCB schematic and layout |

---

## 📁 Repository Structure

```
esp32-uav-flight-controller/
│
├── firmware/               # ESP32 firmware source code
│   ├── main.c              # Main application entry
│   ├── pid_controller.c    # PID control implementation
│   ├── imu_driver.c        # IMU sensor driver
│   └── motor_control.c     # PWM motor control
│
├── pcb/                    # Eagle EDA PCB design files
│   ├── schematic.sch       # Circuit schematic
│   └── board.brd           # PCB layout
│
├── docs/                   # Documentation and images
│   └── block_diagram.png   # System block diagram
│
└── README.md
```

---

## ⚙️ How It Works

1. **IMU Sensor** reads accelerometer and gyroscope data
2. **PID Controller** calculates correction values based on desired vs actual orientation
3. **FreeRTOS Tasks** run sensor reading, PID calculation, and motor control in parallel
4. **PWM Signals** are sent to ESCs to control motor speeds
5. Result: **Stable, controlled flight**

---

## 🔬 Testing & Validation

- Signal integrity verified using **oscilloscope**
- Communication protocols validated using **logic analyzer**
- PID tuning done through real-time serial monitoring
- PCB tested for continuity and correct voltage levels

---

## 🚀 Getting Started

### Prerequisites
- ESP-IDF or Arduino IDE installed
- ESP32 development board or custom PCB
- Git installed on your system

### Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/esp32-uav-flight-controller.git
cd esp32-uav-flight-controller
```

### Flash Firmware
```bash
# Using Arduino IDE: Open firmware/main.ino and upload
# Using ESP-IDF:
idf.py build
idf.py flash
```

---

## 📊 Block Diagram

```
[Remote Control] → [ESP32 Flight Controller]
                         │
              ┌──────────┼──────────┐
              ↓          ↓          ↓
           [IMU]     [FreeRTOS]  [PID Loop]
                         │
              ┌──────────┼──────────┐
              ↓          ↓          ↓
           [ESC1]     [ESC2]     [ESC3/4]
              ↓          ↓          ↓
           [Motor1]  [Motor2]  [Motor3/4]
```

---

## 👨‍💻 Author

**Mayur Patharvat**
- 📧 mayurpatharwat015@gmail.com
- 🎓 B.E. Electronics & Telecommunication Engineering (CGPA: 8.84)
- 🏫 SSBT's COET Jalgaon, Maharashtra, India (2022)
- 💼 Open to: Embedded Systems | Firmware Development | Hardware Engineering roles

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

> ⭐ If you found this project useful, please give it a star!
