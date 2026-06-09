# Color Sorting Robot - ESP32-CAM Project

A 5-day project to build an automated color-sorting robot using ESP32-CAM, IR sensors, a robotic arm, and Firebase.

## 📋 Project Overview

**Hardware Stack:**
- ESP32-CAM (AI Thinker)
- ESP32 Dev Board
- 4-DOF Robotic Arm (4 servos)
- IR Sensor
- Conveyor Belt
- Servo Power Supply (5V, 2A–5A)

**Software Stack:**
- Arduino IDE + ESP32 libraries
- Firebase Realtime Database
- Python 3.10+
- Streamlit (Dashboard)

## 🎯 5-Day Execution Plan

| Day | Tasks |
|-----|-------|
| **Day 1** | Firebase setup, ESP32-CAM, IR Sensor |
| **Day 2** | Color Detection algorithm |
| **Day 3** | Dashboard (Streamlit) |
| **Day 4** | Robotic Arm control |
| **Day 5** | Integration & Testing |

## 📁 Project Structure

```
esp-cam/
├── README.md
├── docs/
│   ├── HARDWARE_SETUP.md
│   ├── FIREBASE_SETUP.md
│   └── 5DAY_PLAN.md
├── firmware/
│   ├── esp32_cam/
│   │   └── color_sort_cam.ino
│   └── esp32_arm/
│       └── robotic_arm.ino
├── dashboard/
│   ├── app.py
│   ├── requirements.txt
│   └── firebase-key.json (add to .gitignore)
└── .gitignore
```

## 🚀 Quick Start

### Step 1: Clone & Setup
```bash
git clone https://github.com/70177103-design/esp-cam.git
cd esp-cam
```

### Step 2: Install Dependencies
```bash
pip install -r dashboard/requirements.txt
```

### Step 3: Configure Firebase
1. Create project at [firebase.google.com](https://firebase.google.com)
2. Download service key → `dashboard/firebase-key.json`
3. Create Realtime Database with structure in `docs/FIREBASE_SETUP.md`

### Step 4: Upload Arduino Sketches
- Use Arduino IDE with ESP32 board package
- Upload `firmware/esp32_cam/color_sort_cam.ino` to ESP32-CAM
- Upload `firmware/esp32_arm/robotic_arm.ino` to ESP32 Dev Board

### Step 5: Run Dashboard
```bash
streamlit run dashboard/app.py
```

## 📚 Documentation

- [Hardware Setup Guide](docs/HARDWARE_SETUP.md)
- [Firebase Configuration](docs/FIREBASE_SETUP.md)
- [Detailed 5-Day Plan](docs/5DAY_PLAN.md)

## ⚙️ Key Components

### Color Detection
Captures image → Analyzes RGB values → Determines RED/GREEN/BLUE

### Sorting Logic
Block Arrives → IR Sensor → Detect Color → Move Arm → Drop in Bin → Return Home

### Dashboard
Real-time statistics: Total count, color counts, last detected color, arm status

## 📌 Important Notes

- Use **external 5V power supply** for servos (NOT ESP32 pins)
- **Mount camera** directly above conveyor for best color detection
- **Test color thresholds** before full integration
- **Servo angles** may need calibration based on physical setup

## 🛠 Troubleshooting

- **ESP32-CAM won't connect:** Check WiFi credentials & board selection
- **Servo doesn't move:** Verify power supply & GPIO pins
- **Firebase connection fails:** Check API key & database URL
- **Color detection inaccurate:** Adjust lighting or RGB thresholds

## 📞 Support

Refer to inline code comments and documentation for detailed explanations.

---

**Status:** 🚀 Ready to start development
