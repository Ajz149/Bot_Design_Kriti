# Autonomous Rover for Navigation & Real-Time Image Recognition (Kriti 2026)

Three-tier autonomous ground rover built by **Team 2613** for the **Kriti 2026 Bot Design Challenge** (sponsored by Keus Smart Home) at IIT Guwahati — awarded **Bronze**.

The rover navigates a `15 ft × 20 ft` floor-marked arena autonomously, avoids a `250 mm` cube obstacle using IMU-guided `90°` turns, identifies `16` A4-format image cards completely onboard (no cloud dependency), and streams live camera frames and detections over Wi-Fi to an operator dashboard.

---

## System Architecture

```text
┌───────────────────────────────────────────────────────────────────┐
│ Tier 3: Raspberry Pi 5  (Vision + ML Inference + Web Dashboard)   │
│  • camera_pipeline.py   : rpicam-vid capture, Laplacian sharpness │
│                           buffer, Canny/adaptive A4 crop          │
│  • recognize_mobilenet.py: YOLOv8n + MobileNetV3 + face_recog +   │
│                           pyzbar QR + OCR ensemble                │
│  • dashboard/app.py     : Flask-SocketIO live feed & 0/16 grid    │
└───────────────────────────────▲───────────────────────────────────┘
                                │ GPIO Handshake (toPI:23 / fromPI:34)
┌───────────────────────────────▼───────────────────────────────────┐
│ Tier 2: ESP32 DevModule  (FreeRTOS Dual-Core Perception Engine)   │
│  • Core 0 (imu)   : MPU6050 bias cal (1000 samples) + complementary│
│                     filter (α=0.9), streams IMU:<angle> @ ~50 Hz  │
│  • Core 1 (radar) : 30°–150° SG90 radar sweep + 3× HC-SR04        │
│                     (<40 cm trigger), front IR, MG90S camera pan  │
└───────────────────────────────▲───────────────────────────────────┘
                                │ UART2 @ 9600 baud + GPIO Triggers
                                │ (A2: IMU_Reset, A4: RadarScan)
┌───────────────────────────────▼───────────────────────────────────┐
│ Tier 1: Arduino Uno  (Real-Time Navigation & Motor Control)       │
│  • 5-sensor IR cascade (LL-L-M-R-RR) + lastRight junction memory  │
│  • Side IR (obsL/obsR) & front obstacle U-bypass routines         │
│  • L298N differential-drive PWM control + 3 s avoidance cooldown  │
└───────────────────────────────────────────────────────────────────┘
```

---

## Key Highlights & Constraints

- **Competition Envelope:** `≤ 25 cm × 25 cm × 25 cm`, `≤ 3 kg`, `5-minute` autonomous runs, 100% onboard battery & compute.
- **IMU-Guided Precision Turning:** `RotateTill90()` cuts motor drive at `|Δyaw| ≥ 70°` so rotational inertia completes an `88°–92°` turn; dual-mode avoidance handles both side-triggered (`obsAvoid`) and front-triggered (`obsAvoidFront` U-bypass) obstacles.
- **Onboard Vision Pipeline:** Combines A4 perspective correction (`find_a4_contour` / `detect_a4_sheet`), Laplacian sharpness frame selection, **YOLOv8-nano** (`yolov8n.pt`), **MobileNetV3-Small** `576`-dim embedding matching (`db/embeddings.pkl`), `face_recognition` (`db/face_encodings.pkl`), `pyzbar` QR decoding, and OCR.
- **Live Operator Dashboard:** Streams JPEG frames and timestamped recognition logs (`dashboard_log.txt`) via **Flask-SocketIO** (`app.py`).

---

## Repository Structure

```text
Bot_Design_Kriti/
├── Documentation_Deliverables/
│   └── 2613_BotDesignChallenge_Documentation.pdf   # 38-page system architecture, BOM, pinout & code report
├── Code_and_Media/
│   ├── 2613_BotDesignChallenge_Dependencies.pdf    # Full hardware/software dependency matrix
│   └── 2613_BotDesignChallenge_Links.pdf           # Demo video & vision codebase links
└── Software_Deliverables/
    ├── 2613_BotDesignChallenge_Arduino/
    │   └── 2613_BotDesignChallenge_Arduino.ino     # Arduino Uno line-following & obstacle avoidance firmware
    ├── 2613_BotDesignChallenge_ESPKriti.ino        # ESP32 FreeRTOS dual-core IMU + radar + Pi handshake firmware
    └── 2613_BotDesignChallenge_Codebase/
        └── robotvision-main/
            ├── camera_pipeline.py                  # RPi camera capture, A4 tracker & SocketIO streamer
            ├── recognize_mobilenet.py              # Multi-model image recognition pipeline
            ├── start_rpi.sh                        # RPi setup, run, stream & test launcher
            ├── requirements.txt
            ├── yolov8n.pt
            ├── app.py                              # Flask-SocketIO server
            ├── db/                                 # Pre-built embeddings.pkl & face_encodings.pkl
            └── dashboard/                          # Web UI (HTML/CSS/JS) & dashboard requirements
```

---

## Quick Start

### 1. Firmware (Arduino Uno & ESP32)
- Flash [2613_BotDesignChallenge_Arduino.ino](./Software_Deliverables/2613_BotDesignChallenge_Arduino/2613_BotDesignChallenge_Arduino.ino) to the **Arduino Uno**.
- Flash [2613_BotDesignChallenge_ESPKriti.ino](./Software_Deliverables/2613_BotDesignChallenge_ESPKriti.ino) to the **ESP32 DevModule** (requires `ESP32Servo`, `MPU6050`, and `Wire`).
- Pin mappings and power isolation details (`12 V` LiPo for motors/Arduino, `18650` for ESP32, `5 V / 3 A` power bank for Raspberry Pi 5) are documented in [2613_BotDesignChallenge_Documentation.pdf](./Documentation_Deliverables/2613_BotDesignChallenge_Documentation.pdf).

### 2. Vision & Dashboard (Raspberry Pi 5)
```bash
cd Software_Deliverables/2613_BotDesignChallenge_Codebase/robotvision-main

# One-time Raspberry Pi setup (system packages, venv, PyTorch CPU, YOLO, dlib)
chmod +x start_rpi.sh
./start_rpi.sh setup

# Start the Flask-SocketIO dashboard server (runs on port 8080 in app.py)
python3 app.py

# In another terminal, run the autonomous camera pipeline (+ web stream)
./start_rpi.sh stream

# Or test recognition on a single image
./start_rpi.sh test path/to/image.jpg
```

---

## Documentation & Media

- **Full Technical Report:** [2613_BotDesignChallenge_Documentation.pdf](./Documentation_Deliverables/2613_BotDesignChallenge_Documentation.pdf)
- **Dependency Reference:** [2613_BotDesignChallenge_Dependencies.pdf](./Code_and_Media/2613_BotDesignChallenge_Dependencies.pdf)
- **Demo Video & External Links:** [2613_BotDesignChallenge_Links.pdf](./Code_and_Media/2613_BotDesignChallenge_Links.pdf)

### Implementation vs. Report Notes
- Both `app.py` and `camera_pipeline.py` default to port **`8080`** for the Socket.IO operator dashboard (the competition report PDF references `5000` in an earlier draft).
- `2613_BotDesignChallenge_Arduino.ino` sets the lost-line counter limit to `f < 160` (`~3.2 s` at `20 ms`/step), vs. `75` noted in the report table.
- The shipped Raspberry Pi inference script in `robotvision-main/` is [recognize_mobilenet.py](./Software_Deliverables/2613_BotDesignChallenge_Codebase/robotvision-main/recognize_mobilenet.py) (updated from earlier CLIP notes in the nested README).
