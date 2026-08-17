# 🤖 Pet Robot

> **ESP32-Powered Quadruped Robot with 8-Servo Locomotion, OLED Facial Expressions & Wi-Fi Control**

An interactive quadruped pet robot built using an ESP32, 8 MG90S servo motors, and an SSD1306 OLED display. The firmware provides coordinated locomotion, expressive facial animations, Wi-Fi connectivity, and an HTTP API for remote control.

![Arduino](https://img.shields.io/badge/Arduino-ESP32-00979D)
![C++](https://img.shields.io/badge/Language-C%2B%2B-blue)
![Servos](https://img.shields.io/badge/Servos-8%20%C3%97%20MG90S-orange)
![OLED](https://img.shields.io/badge/Display-SSD1306-black)
![WiFi](https://img.shields.io/badge/WiFi-802.11%20b%2Fg%2Fn-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## ✨ Features

- 8 × MG90S servo motor control with PWM
- Coordinated quadruped locomotion
- Walking, dancing, bowing, waving, crab, push-up, swimming, standing, resting and other poses
- SSD1306 128×64 OLED facial expressions
- Wi-Fi HTTP control
- REST API for robot commands and status
- mDNS local network discovery
- Designed for external AI control using Ollama + Gemma 3:4B

## 🛠️ Hardware

| Component | Model | Quantity | Purpose |
|---|---|---:|---|
| Microcontroller | ESP32 Dev Module | 1 | Robot controller |
| Servo Motors | MG90S | 8 | Quadruped movement |
| OLED | SSD1306 128×64 | 1 | Facial expressions |
| Servo Power Supply | Regulated 5–6V | 1 | Servo power |
| Robot Chassis | Quadruped frame | 1 | Mechanical structure |

## 🔌 Servo Pin Mapping

### Pet Robot Firmware V1

```text
Servo    GPIO
----------------
R1       GPIO 15
R2       GPIO 2
L1       GPIO 23
L2       GPIO 19
R4       GPIO 4
R3       GPIO 16
L3       GPIO 17
L4       GPIO 18
```

### Servo Wiring

```text
MG90S
├── Brown/Black   → GND
├── Red           → External 5–6V
└── Orange/Yellow → ESP32 GPIO
```

**Important:** Do not power all 8 MG90S servos directly from the ESP32. Use a suitable external regulated servo supply and connect its GND to ESP32 GND.

## 🖥️ OLED Wiring

For an I2C SSD1306 OLED:

```text
OLED       ESP32
----------------
VCC   →    3.3V
GND   →    GND
SDA   →    I2C SDA
SCL   →    I2C SCL
```

Typical SSD1306 I2C address:

```text
0x3C
```

## 🌐 Wi-Fi & HTTP API

Available endpoints:

```text
GET  /api/status
POST /api/command
```

Example command:

```json
{
  "command": "wave",
  "face": "happy"
}
```

The robot also supports mDNS, for example:

```text
http://pet-robot.local/
```

## 🎮 Available Robot Commands

```text
walk
rest
swim
dance
wave
point
stand
cute
pushup
freaky
bow
worm
shake
shrug
dead
crab
idle
stop
```

Example:

```bash
curl -X POST http://PET_ROBOT_IP/api/command \
-H "Content-Type: application/json" \
-d '{"command":"wave","face":"happy"}'
```

Stop:

```bash
curl -X POST http://PET_ROBOT_IP/api/command \
-H "Content-Type: application/json" \
-d '{"command":"stop"}'
```

## 🧠 AI Integration

The ESP32 firmware can be controlled by an external Python companion application using local AI:

```text
Voice / Text
     ↓
Python Companion App
     ↓
Ollama + Gemma 3:4B
     ↓
Robot Command
     ↓
Wi-Fi HTTP
     ↓
ESP32
     ↓
8 Servos + OLED
```

The ESP32 handles the embedded side: command processing, servo control, OLED faces, Wi-Fi, and robot status.

## 🚀 Getting Started

### Requirements

- Arduino IDE
- ESP32 board support
- ESP32 Dev Module
- ESP32Servo library
- Adafruit GFX Library
- Adafruit SSD1306 library

### Upload Firmware

Keep the four firmware files in the same directory:

```text
pet-robot/
├── pet-robot-firmware-main.ino
├── face-bitmaps.h
├── movement-sequences.h
└── captive-portal.h
```

Open `pet-robot-firmware-main.ino` in Arduino IDE.

Select:

```text
Tools → Board → ESP32 Arduino → ESP32 Dev Module
```

Select the correct serial port and click **Upload**.

Open Serial Monitor at **115200 baud** after uploading.

## 🧪 Testing

Recommended order:

1. Test each MG90S servo individually.
2. Verify servo direction and mechanical limits.
3. Test individual poses.
4. Test individual movements.
5. Test complete locomotion.
6. Test Wi-Fi/API control.

For initial movement tests, keep the robot lifted from the ground.

## 📁 Repository Structure

This repository intentionally contains only the ESP32 firmware:

```text
pet-robot/
├── pet-robot-firmware-main.ino
├── face-bitmaps.h
├── movement-sequences.h
├── captive-portal.h
└── README.md
```

### `pet-robot-firmware-main.ino`

Main ESP32 firmware containing Wi-Fi, HTTP server, API endpoints, servo initialization, OLED initialization, command processing, and robot state management.

### `face-bitmaps.h`

OLED facial bitmap data and expression rendering data.

### `movement-sequences.h`

Robot poses, locomotion sequences, dance, crab, bow, wave, push-up and other movement actions.

### `captive-portal.h`

Wi-Fi configuration and captive-portal functionality.

## 📊 Technical Specifications

| Specification | Value |
|---|---|
| Microcontroller | ESP32 Dev Module |
| Language | C++ |
| Servo Count | 8 |
| Servo Type | MG90S |
| Servo Control | PWM |
| Display | SSD1306 128×64 OLED |
| Communication | Wi-Fi |
| Protocol | HTTP / REST |
| Discovery | mDNS |
| AI Integration | Ollama + Gemma 3:4B |

## ⚠️ Safety

- Test servos individually before full movement.
- Keep the robot lifted during initial testing.
- Use a regulated external power supply for servos.
- Do not exceed servo mechanical limits.
- Connect ESP32 GND and servo-supply GND together.
- Disconnect power immediately if a servo stalls or overheats.

## 👤 Author

**Kethavath Nithin Naik**

Computer Science & Engineering  
IIT Bombay

GitHub: [@nithinkethavath0304-beep](https://github.com/nithinkethavath0304-beep)

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you find this project interesting, consider starring the repository!
