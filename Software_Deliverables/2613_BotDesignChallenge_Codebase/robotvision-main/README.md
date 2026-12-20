# Kriti 2026 — Keus Bot Vision Pipeline (MobileNetV3 Edition)

Onboard multi-model image recognition and live streaming pipeline for the Raspberry Pi 5, built for the **Kriti 2026 Bot Design Challenge** (Team 2613). It captures frames via `rpicam-vid`, selects the sharpest frame from a rolling buffer, crops A4 sheets via contour/perspective detection, classifies target items, and streams live frames and results to a Flask-SocketIO dashboard.

## Pipeline Architecture

```text
Frame Selection (Laplacian variance)
  → A4 Sheet Detection & Perspective Warp
  → Image Number OCR
  → YOLOv8-nano Detection (vehicles, pets, furniture, parcels)
  → MobileNetV3-Small Embedding Match (logos, smart switches — 576-d)
  → Face Recognition (dlib / face_recognition encodings)
  → QR Code Decode (pyzbar)
  → Number Plate OCR
  → Merge & Stream Results (:8080)
```

## Key Files

- `recognize_mobilenet.py` — Multi-model inference pipeline (YOLOv8n + MobileNetV3-Small + `face_recognition` + `pyzbar` + OCR) and `--build-db` database builder.
- `camera_pipeline.py` — `rpicam-vid` MJPEG reader, temporal A4 stability tracker, background inference worker, and Socket.IO client streaming to `http://127.0.0.1:8080`.
- `app.py` — Flask-SocketIO web server (`0.0.0.0:8080`) powering the live operator dashboard (`dashboard/`) and logging detections to `dashboard_log.txt`.
- `start_rpi.sh` — Setup, headless run, stream, image test, and camera check helper script for Raspberry Pi OS.
- `db/` — Pre-built reference embeddings (`embeddings.pkl`, `face_encodings.pkl`).
- `yolov8n.pt` — YOLOv8-nano weights.

## Installation (Raspberry Pi)

```bash
chmod +x start_rpi.sh
./start_rpi.sh setup
```

Or manually:

```bash
sudo apt-get install -y libzbar0
pip install -r requirements.txt
pip install -r dashboard/requirements.txt
```

## Usage

### 1. Start the Operator Dashboard (`:8080`)
```bash
python3 app.py
```

### 2. Run the Camera Pipeline
```bash
# Headless auto-trigger + live dashboard stream
./start_rpi.sh stream

# Or directly via camera_pipeline.py
python3 camera_pipeline.py --auto --stream --headless --db-dir ./db
python3 camera_pipeline.py --manual    # SPACE to capture
python3 camera_pipeline.py --test      # A4 contour detection test only
```

### 3. Single-Image / Folder Inference
```bash
python3 recognize_mobilenet.py --image photo.jpg
python3 recognize_mobilenet.py --test-folder ./test/
python3 recognize_mobilenet.py --build-db --dataset ./dataset
```
