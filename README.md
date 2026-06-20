<div align="center">

# 👁️ AI Crowd Detection System

### 🛰️ Real-Time Crowd Detection, Tracking & Safety Intelligence Platform

**An advanced AI-powered system for monitoring large gatherings, managing crowd density, and detecting anomalies before they become incidents.**

![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Detection-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-Dashboard-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-success?style=for-the-badge)

</div>

<br>

<div align="center">

## 🎯 95%+ Detection Accuracy · 45+ FPS on GPU · 4-Level Alert Escalation

</div>

<br>

## 📌 Overview

**AI Crowd Detection System** is an advanced, AI-powered real-time platform that monitors large gatherings, manages crowd density, provides safety alerts, and detects behavioral anomalies in populated areas.

Built on **YOLOv8** detection and **SORT** multi-object tracking, it fuses computer vision with predictive analytics to give operators a single, real-time command view of crowd safety — from a single CCTV feed to a full multi-zone event.

<br>

---

## 🏆 Key Features

### 🔍 Core Detection & Tracking

| | Capability | Detail |
|---|---|---|
| 🎯 | **Real-Time Person Detection** | YOLOv8-based, 95%+ accuracy |
| 🔗 | **Multi-Object Tracking** | SORT algorithm with persistent ID assignment |
| 🧭 | **Trajectory History** | Full movement history per detected person |
| ⚡ | **GPU Acceleration** | CUDA / ONNX support for high-speed inference |

<br>

### 📊 Crowd Analysis

| | Capability | Detail |
|---|---|---|
| 🗺️ | **Density Monitoring** | Grid-based density + occupancy tracking |
| 🔥 | **Heatmap Generation** | Visual representation of crowd concentration |
| 🚧 | **Capacity Management** | Automatic thresholds and alerts |
| 🧩 | **Zone-Based Analysis** | Customizable restricted & safe zones |

<br>

### 🚨 Safety & Alerts

<div align="center">

### `SAFE` → `WARNING` → `DANGER` → `CRITICAL`

</div>

- 🧠 **Smart Escalation** — context-aware alert escalation logic
- 📢 **Multi-Channel Notifications** — HUD overlay, text-to-speech, voice announcements, Email/SMS (Twilio), web push

<br>

### 🧬 Advanced Intelligence

| | | |
|---|---|---|
| 🕵️ Behavioral Classification | 📏 Social Distance Monitoring | 🧒 Lost Child Detection |
| 🔊 Acoustic Anomaly Detection | 🚫 Restricted Zone Enforcement | 🌦️ Weather Correlation |
| 🌊 Crowd Flow Prediction | 🏗️ Digital Twin (3D) | 🧠 AI Explainability (LIME/SHAP) |

<br>

### 🖥️ Web Dashboard

- 📡 Live MJPEG video stream with overlaid detections
- 📈 Real-time metrics — density, crowd level, alert status
- 🗺️ Interactive zone map + heat mapping
- 📱 Fully responsive, mobile-ready
- ⚡ Sub-100ms WebSocket updates

<br>

---

## 🏗️ System Architecture
                ╔══════════════════════════════════╗
                ║         📡 INPUT SOURCES           ║
                ║  Webcam · RTSP · Video · Simulator ║
                ╚═══════════════════╤════════════════╝
                                    │
                                    ▼
                ┌────────────────────────────────────┐
                │   🎞️ VIDEO CAPTURE & PREPROCESSING   │
                └───────────────────┬────────────────┘
                                    │
                                    ▼
                ┌────────────────────────────────────┐
                │   🎯 YOLOv8 PERSON DETECTION          │
                │   95%+ Accuracy · 45+ FPS (GPU)       │
                └───────────────────┬────────────────┘
                                    │
                                    ▼
                ┌────────────────────────────────────┐
                │   🔗 SORT MULTI-OBJECT TRACKING       │
                │   Persistent IDs + Trajectories       │
                └───────────────────┬────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐

│  🗺️ DENSITY         │       │  🕵️ BEHAVIORAL       │       │  🌊 MOVEMENT         │

│  ANALYTICS          │       │  CLASSIFIER          │       │  ANALYSIS            │

└─────────┬────────┘       └─────────┬────────┘       └─────────┬────────┘

└───────────────────────────┼───────────────────────────┘

▼

┌────────────────────────────────────┐

│  🚨 ALERT ENGINE & ESCALATION LOGIC   │

│  SAFE → WARNING → DANGER → CRITICAL   │

└───────────────────┬────────────────┘

│

┌──────────────┬────────────┴───────────┬──────────────┐

▼              ▼                        ▼              ▼

┌──────────┐  ┌──────────────┐        ┌──────────────┐ ┌──────────┐

│ 🖥️ HUD     │  │ 🗣️ VOICE       │        │ 🔊 AUDIO       │ │ 📲 TWILIO  │

│ OVERLAY   │  │ ALERTS         │        │ ALERTS         │ │ NOTIFY     │

└──────────┘  └──────────────┘        └──────────────┘ └──────────┘

│

▼

┌────────────────────────────────────┐

│  🔮 PREDICTION & FORECASTING          │

└───────────────────┬────────────────┘

│

▼

┌────────────────────────────────────┐

│  🌐 WEB DASHBOARD & API SERVER        │

│  FastAPI + WebSocket (Real-Time)      │

└───────────────────┬────────────────┘

│

▼

┌────────────────────────────────────┐

│  🧾 LOGGING & AUTOMATED REPORTING      │

│  PDF / HTML Incident Reports          │

└────────────────────────────────────┘

<br>

---

## 🚨 Alert Levels

<div align="center">

| 🟢 SAFE | 🟡 WARNING | 🟠 DANGER | 🔴 CRITICAL |
|:---:|:---:|:---:|:---:|
| `0–70%` | `70–85%` | `85–95%` | `95%+` |
| Normal capacity | Approaching limit | High risk | Immediate action |

</div>

<br>

---

## 🧰 Tech Stack

<div align="center">

| Layer | Technology |
|:---:|:---:|
| 🎯 **Detection** | YOLOv8 (Ultralytics) |
| 🔗 **Tracking** | SORT (Kalman Filter + Hungarian Algorithm) |
| 🐍 **Backend** | Python, FastAPI, WebSocket |
| 🌐 **Dashboard** | HTML5, MJPEG Streaming, Responsive UI |
| ⚡ **Acceleration** | CUDA, ONNX Runtime |
| 📲 **Notifications** | Twilio (SMS/Email), Text-to-Speech |
| 🗄️ **Storage** | SQLite |

</div>

<br>

---

## ⚙️ Installation

**Requirements:** Python 3.8+ · 8GB RAM (16GB recommended) · Optional NVIDIA GPU (CUDA)

```bash
git clone https://github.com/kirishipathi/AI_CROWD__.git
cd AI_CROWD_DETECTION

# Automated setup
chmod +x setup.sh && ./setup.sh

# OR manual setup
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

<br>

---

## 🚀 Quick Start

```bash
# Run with webcam
python main.py

# Run with video file
python main.py --video path/to/video.mp4

# Run with RTSP stream
python main.py --rtsp rtsp://camera-ip:554/stream

# Run with simulator (testing)
python main.py --simulator
```

<div align="center">

| Endpoint | Purpose |
|:---:|:---:|
| `http://localhost:8000` | 🖥️ Live Dashboard |
| `ws://localhost:8000/ws` | ⚡ Real-Time WebSocket Feed |

</div>

<br>

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/metrics` | 📊 Current crowd metrics |
| `GET` | `/api/alerts/history` | 🚨 Recent alert history |
| `GET` | `/api/zones/status` | 🧩 Zone status |
| `GET` | `/api/reports/latest` | 📄 Download latest report (PDF) |
| `WS` | `/ws` | 🔌 Live metrics + alert stream |

<br>

---

## ⚡ Performance Benchmarks *(RTX 3060 GPU)*

<div align="center">

| Metric | Result |
|:---:|:---:|
| **Detection (YOLOv8m)** | 45–60 FPS |
| **Tracking** | 60+ FPS |
| **Full Pipeline** | 25–45 FPS |
| **Inference Time** | ~22ms / frame |
| **Memory Usage** | 4–6 GB |

</div>

<br>

---

## 📂 Project Structure
AI_CROWD_DETECTION/

├── main.py                 # Pipeline orchestrator

├── launch.py                # Application launcher

│

├── config/                  # Settings, zones, alert config

│

├── src/                      # Core intelligence modules

│   ├── detector.py            # YOLOv8 detection

│   ├── tracker.py             # SORT tracking

│   ├── density.py             # Crowd density analytics

│   ├── behavior_classifier.py # Anomaly detection

│   ├── alerts.py               # Escalation engine

│   ├── digital_twin.py         # 3D simulation

│   ├── predictor.py            # Forecasting

│   └── reporter.py             # PDF/HTML reports

│

└── web/                      # FastAPI dashboard + UI

├── server.py

└── templates/

<br>

---

<div align="center">

## 🎯 Why It Matters

</div>

<div align="center">

| 🛡️ | ⏱️ | 🧠 | 📊 |
|---|---|---|---|
| **Prevents crowd-crush incidents before they happen** | **Sub-100ms real-time response** | **Explainable AI, not a black box** | **Turns raw video into actionable safety intelligence** |

</div>

<br>

---

## 🤝 Contributing

```bash
git checkout -b feature/amazing-feature
git commit -m "Add amazing feature"
git push origin feature/amazing-feature
```

Then open a Pull Request — contributions are welcome!

<br>

---

<div align="center">

## 👤 Author

### **Kirishipathi**

📌 *Project: AI Crowd Detection System*

</div>

<br>

---

<div align="center">

## 📜 License

This project is licensed under the **MIT License**.

<br>

# ⭐ Star this repository if you found it useful!

</div>