# 🔔 Proximity-Based Access Alarm System

An **STM32F401CCU6**-based security system that detects unauthorized approach using ultrasonic sensing, providing multi-stage visual and audible alerts with real-time status display.

## 📋 Table of Contents
- [Features](#-features)
- [Hardware Requirements](#-hardware-requirements)
- [Pin Connections](#-pin-connections)
- [Alert Logic](#-alert-logic)
- [Project Structure](#-project-structure)
- [Building & Flashing](#-building--flashing)
- [Workflow](#-workflow)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features
- **Real-time Distance Measurement**: HC-SR04 ultrasonic sensor with 2cm-400cm range
- **Three-Stage Alert System**: Safe/Warning/Danger zones with distinct indicators
- **Multi-Output Feedback**: 
  - Visual: Green/Red LEDs
  - Audible: Active buzzer with pattern-based alerts
  - Display: I²C 16x2 LCD for real-time status
- **Interrupt-Based Timing**: Precise SysTick timer for responsive control
- **Error Handling**: Robust detection for out-of-range or faulty readings

## 🛠️ Hardware Requirements
| Component | Specification | Quantity |
|-----------|--------------|----------|
| Microcontroller | STM32F401CCU6 Development Board | 1 |
| Ultrasonic Sensor | HC-SR04 | 1 |
| Display | 16x2 I²C LCD (Address: 0x27/0x3F) | 1 |
| Buzzer | Active Buzzer (5V) | 1 |
| LEDs | Red & Green (with 220Ω resistors) | 2 each |
| Power | USB 5V or 3.3V regulated supply | 1 |
| Connections | Breadboard & jumper wires | As needed |

## 🔌 Pin Connections
| Component | Pin/Label | STM32F401 Pin | Function |
|-----------|-----------|---------------|----------|
| **HC-SR04 Sensor** | VCC | 3.3V | Power |
| | GND | GND | Ground |
| | TRIG | PA1 | Trigger Output |
| | ECHO | PA2 | Echo Input |
| **I²C LCD** | VCC | 3.3V | Power |
| | GND | GND | Ground |
| | SDA | PB7 | I²C Data |
| | SCL | PB6 | I²C Clock |
| **Buzzer** | + | PA3 | Sound Output |
| | - | GND | Ground |
| **LEDs** | Red (Anode) | PB1 (via 220Ω) | Alarm Indicator |
| | Green (Anode) | PB0 (via 220Ω) | Safe Indicator |

*Full pinout available in [`docs/pinout.md`](docs/pinout.md)*

## 🚨 Alert Logic
| Distance Range | Status | Green LED | Red LED | Buzzer | LCD Display |
|----------------|---------|-----------|---------|---------|-------------|
| **> 15 cm** | ✅ SAFE | **ON** | OFF | OFF | `Status: SAFE` |
| **7 - 15 cm** | ⚠️ WARNING | OFF | **BLINKING** (400ms) | **BEEP-BEEP** | `Status: WARNING` |
| **< 7 cm** | 🚨 DANGER | OFF | **SOLID ON** | **CONTINUOUS** | `Status: DANGER!` |
| **Error/No Object** | ⏹️ NO OBJ | OFF | OFF | OFF | `No Object Detect` |

## 📁 Project Structure
proximity-access-alarm/
├── src/ # Source code
│ └── main.c # Main application (developed in Keil MDK)
├── keil-project/ # Keil uVision project files
│ ├── Project.uvprojx # Keil project file
│ └── startup_stm32f401xx.s
├── docs/ # Documentation
│ ├── pinout.md # Detailed pin connections
│ └── workflow.md # Program flow & logic
├── images/ # Visual documentation
│ ├── circuit-diagram.png
│ └── hardware-setup.jpg
├── README.md # This file
└── .gitignore # Git ignore rules

text

## 🔨 Building & Flashing
This project was developed using **Keil MDK-ARM** (uVision IDE).

### Using Keil uVision:
1. Open `keil-project/Project.uvprojx`
2. Build the project (F7 or Project → Build)
3. Connect STM32F401 via ST-Link/V2
4. Flash using Flash → Download (F8)

## 🔄 Workflow
1. **Initialization** → GPIO, SysTick (1ms), I²C peripherals
2. **Distance Measurement** → Trigger pulse → Echo time capture → Calculate cm
3. **Decision Logic** → Compare against threshold zones (15cm, 7cm)
4. **Output Control** → Update LEDs, buzzer patterns, LCD display
5. **Continuous Loop** → Repeat every 150ms for real-time monitoring

*Detailed workflow in [`docs/workflow.md`](docs/workflow.md)*

## 🎯 Applications
- **Restricted Area Security**: Labs, equipment rooms, exhibit zones
- **Safety Systems**: Machinery proximity warning
- **Smart IoT Devices**: Presence detection for automation
- **Educational Tool**: Embedded systems learning platform

## 📈 Future Enhancements
- [ ] Wireless alert notification (Wi-Fi/Bluetooth)
- [ ] Data logging to SD card
- [ ] Mobile app dashboard
- [ ] Multi-sensor array for wider coverage
- [ ] Battery backup with low-power modes

## 🤝 Contributing
Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

## 👩💻 Author
**Leena Sri K**
- GitHub: [@leena0110](https://github.com/leena0110)
- Portfolio: [leena0110.github.io/portfolio-leena](https://leena0110.github.io/portfolio-leena)
- LinkedIn: [Leena Sri K](https://linkedin.com/in/leena-sri-k-65828a393)

---
*🔬 Developed as part of embedded systems exploration | 🎓 B.Tech Computer Science & Engineering*