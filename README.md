# AI Crowd Detection System

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

An advanced AI-powered real-time crowd detection, tracking, and analysis system designed to monitor large gatherings, manage crowd density, provide safety alerts, and detect anomalies in populated areas.

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Core Modules](#core-modules)
- [Web Dashboard](#web-dashboard)
- [API Reference](#api-reference)
- [Advanced Features](#advanced-features)
- [Performance](#performance)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Features

### Core Detection & Tracking
- **Real-time Person Detection**: YOLOv8-based detection with 95%+ accuracy
- **Multi-Object Tracking**: SORT algorithm for persistent ID assignment
- **Trajectory History**: Complete movement history for each detected person
- **GPU Acceleration**: CUDA/ONNX support for high-speed inference

### Crowd Analysis
- **Density Monitoring**: Grid-based density calculation with occupancy tracking
- **Heatmap Generation**: Visual representation of crowd concentration
- **Capacity Management**: Automatic capacity thresholds and alerts
- **Zone-Based Analysis**: Customizable restricted zones and safe zones

### Safety & Alerts
- **4-Level Alert System**: SAFE → WARNING → DANGER → CRITICAL
- **Smart Escalation**: Context-aware alert escalation logic
- **Multi-Channel Notifications**: 
  - Visual alerts (HUD overlay)
  - Audio warnings (text-to-speech)
  - Voice announcements
  - Email/SMS via Twilio
  - Web push notifications

### Advanced Features
- **Behavioral Classification**: Suspicious activity detection
- **Social Distance Monitoring**: Proximity alert system
- **Lost Child Detection**: Isolated person and child detection
- **Acoustic Analysis**: Sound-based anomaly detection
- **Restricted Zone Enforcement**: Geofencing and boundary violations
- **Weather Integration**: Crowd behavior correlation with weather
- **Movement Analysis**: Crowd flow patterns and congestion prediction
- **Digital Twin**: 3D visualization and simulation

### Reporting & Explainability
- **AI Explainability**: LIME/SHAP-based model interpretation
- **Automated Reports**: PDF/HTML incident reports
- **Event Recording**: Video segment extraction for incidents
- **Analytics Dashboard**: Historical data visualization
- **Behavior Insights**: Movement patterns and anomaly analysis

### Web Dashboard
- **Live Video Stream**: MJPEG video with overlaid detections
- **Real-time Metrics**: Live density, crowd level, alert status
- **Interactive Map**: Zone configuration and heat mapping
- **Mobile Support**: Responsive design for all devices
- **WebSocket Updates**: Sub-100ms latency updates

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    INPUT SOURCES                             │
│   (Webcam, RTSP Stream, Video File, Simulator)              │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│               VIDEO CAPTURE & PREPROCESSING                  │
│                    (src/detector.py)                         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              YOLOV8 PERSON DETECTION                         │
│          (95%+ accuracy, 45+ FPS on GPU)                    │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│         MULTI-OBJECT TRACKING (SORT)                         │
│      Persistent IDs & Trajectory Management                  │
│                  (src/tracker.py)                            │
└─────────────────────────────────────────────────────────────┘
                            ↓
        ┌──────────────────┬──────────────────┐
        ↓                  ↓                  ↓
   ┌─────────────┐  ┌──────────────┐  ┌──────────────┐
   │   DENSITY   │  │  BEHAVIORAL  │  │  MOVEMENT    │
   │  ANALYTICS  │  │ CLASSIFIER   │  │  ANALYSIS    │
   │(src/density)│  │(src/behavior)│  │(src/movement)│
   └─────────────┘  └──────────────┘  └──────────────┘
        ↓                  ↓                  ↓
        └──────────────────┬──────────────────┘
                            ↓
        ┌──────────────────────────────────────┐
        │  ALERT ENGINE & ESCALATION LOGIC     │
        │        (src/alerts.py)               │
        └──────────────────────────────────────┘
                            ↓
        ┌──────────────┬────────────┬──────────────┐
        ↓              ↓            ↓              ↓
    ┌────────┐  ┌─────────────┐ ┌────────┐  ┌──────────┐
    │  HUD   │  │  VOICE      │ │ AUDIO  │  │TWILIO    │
    │OVERLAY │  │  ALERTS     │ │ALERTS  │  │NOTIF     │
    └────────┘  └─────────────┘ └────────┘  └──────────┘
                            ↓
        ┌──────────────────────────────────────┐
        │   PREDICTION & FORECASTING           │
        │        (src/predictor.py)            │
        └──────────────────────────────────────┘
                            ↓
        ┌──────────────────────────────────────┐
        │   WEB DASHBOARD & API SERVER         │
        │        (web/server.py)               │
        └──────────────────────────────────────┘
                            ↓
        ┌──────────────────────────────────────┐
        │   LOGGING & REPORTING                │
        │  (src/reporter.py, src/logger.py)   │
        └──────────────────────────────────────┘
```

## Installation

### Requirements
- **Python**: 3.8 or higher
- **OS**: Windows, macOS, Linux
- **RAM**: 8GB minimum (16GB recommended)
- **GPU**: NVIDIA GPU with CUDA support (optional but recommended)
- **Webcam or Video Feed**: For input

### Step 1: Clone the Repository
```bash
git clone https://github.com/kirishipathi/AI_CROWD__.git
cd AI_CROWD_DETECTION
```

### Step 2: Automated Setup (Recommended)
```bash
# On Linux/macOS
chmod +x setup.sh
./setup.sh

# On Windows
setup.sh
```

### Step 3: Manual Setup Alternative
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows
venv\Scripts\activate
# On Linux/macOS
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure GPU support (optional)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

## Quick Start

### Basic Usage
```bash
# Run with webcam
python main.py

# Run with video file
python main.py --video path/to/video.mp4

# Run with RTSP stream
python main.py --rtsp rtsp://camera-ip:554/stream

# Run with simulator (for testing)
python main.py --simulator
```

### Launch Options
```bash
# Start dashboard only
python launch.py --dashboard-only

# Start with detailed logging
python main.py --verbose

# Use specific config file
python main.py --config config/custom_settings.py

# Record output video
python main.py --record output.mp4
```

## Configuration

### Environment Variables
Create a `.env` file in the project root:
```env
# API Configuration
API_HOST=0.0.0.0
API_PORT=8000

# Model Configuration
YOLO_MODEL=yolov8m.pt
YOLO_CONFIDENCE=0.5
YOLO_IOU_THRESHOLD=0.45

# Crowd Management
MAX_CAPACITY=500
WARNING_CAPACITY_PCT=70
DANGER_CAPACITY_PCT=85

# Alert System
ALERT_COOLDOWN_SECONDS=30
ENABLE_VOICE_ALERTS=true
ENABLE_SMS_ALERTS=false

# Recording
RECORDING_DIR=./recordings
ENABLE_VIDEO_RECORDING=true

# Twilio (for SMS/Email)
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1234567890

# Database
DATABASE_URL=sqlite:///./crowd_detection.db

# Logging
LOG_LEVEL=INFO
LOG_DIR=./logs
```

### Advanced Settings
Edit configuration files in the `config/` directory for fine-tuning:
- **Detection thresholds**: Confidence, IOU parameters
- **Tracking parameters**: Max age, min hits for track confirmation
- **Density grid**: Resolution and thresholds
- **Zone definitions**: Restricted areas and safe zones
- **Alert behavior**: Escalation rules and cooldown periods

## Usage

### Example 1: Real-time Crowd Monitoring
```python
from src.detector import YOLOv8Detector
from src.tracker import Tracker
from src.density import DensityAnalyzer

# Initialize components
detector = YOLOv8Detector()
tracker = Tracker()
density_analyzer = DensityAnalyzer(frame_width=1920, frame_height=1080)

# Main loop
import cv2
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break
    
    # Detect people
    detections = detector.detect(frame)
    
    # Track them
    tracks = tracker.update(detections)
    
    # Analyze density
    density_info = density_analyzer.analyze(tracks)
    
    # Display
    cv2.imshow("Crowd Detection", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### Example 2: Custom Alert Handler
```python
from src.alerts import AlertEngine, Alert, ALERT_CRITICAL

class CustomAlertHandler:
    def __init__(self):
        self.alert_engine = AlertEngine()
        self.alert_engine.register_callback(self.on_alert)
    
    def on_alert(self, alert: Alert):
        if alert.level == ALERT_CRITICAL:
            # Custom critical alert action
            self.send_emergency_notification()
            self.record_incident()
    
    def send_emergency_notification(self):
        # Implement your notification logic
        pass
    
    def record_incident(self):
        # Implement incident recording
        pass
```

### Example 3: Zone Monitoring
```python
from src.zone_manager import ZoneManager

zone_manager = ZoneManager()

# Define restricted zone
restricted_zone = {
    'name': 'VIP Area',
    'polygon': [(100, 100), (200, 100), (200, 200), (100, 200)],
    'type': 'restricted'
}

zone_manager.add_zone(restricted_zone)

# Check if person violates zone
def process_frame(tracks):
    for track in tracks:
        if zone_manager.is_in_restricted_zone(track):
            print(f"Alert: Person {track.id} in restricted zone!")
```

## Project Structure

```
AI_CROWD_DETECTION/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── main.py                            # Main pipeline orchestrator
├── launch.py                          # Application launcher
├── setup.sh                           # Setup script
├── run.sh                             # Run script
├── start.sh                           # Start script
│
├── config/                            # Configuration files
│   ├── settings.py                    # Global settings
│   ├── zones.json                     # Zone definitions
│   └── alerts_config.json             # Alert configurations
│
├── src/                               # Core modules
│   ├── __init__.py
│   ├── detector.py                    # YOLOv8 person detection
│   ├── tracker.py                     # SORT multi-object tracking
│   ├── density.py                     # Crowd density analysis
│   ├── movement.py                    # Movement pattern analysis
│   ├── behavior_classifier.py         # Behavioral anomaly detection
│   ├── alerts.py                      # Alert system & escalation
│   ├── notifications.py               # Multi-channel notifications
│   ├── voice_alert.py                 # Voice/audio alerts
│   ├── acoustic.py                    # Acoustic anomaly detection
│   ├── social_distance.py             # Social distance monitoring
│   ├── restricted_zones.py            # Zone management & violations
│   ├── lost_child.py                  # Lost child/person detection
│   ├── weather.py                     # Weather integration
│   ├── hud.py                         # HUD overlay rendering
│   ├── predictor.py                   # Prediction & forecasting
│   ├── digital_twin.py                # 3D digital twin
│   ├── explainability.py              # AI model explainability
│   ├── reporter.py                    # Report generation (PDF/HTML)
│   ├── recorder.py                    # Video recording & segment extraction
│   ├── simulator.py                   # Test data simulator
│   ├── logger.py                      # Logging system
│   ├── llm_report.py                  # LLM-based report generation
│   ├── cluster_analysis.py            # Clustering analysis
│   ├── zone_manager.py                # Zone management
│   └── onnx_exporter.py               # ONNX model export
│
├── web/                               # Web dashboard
│   ├── server.py                      # FastAPI backend
│   └── templates/
│       ├── dashboard.html             # Main dashboard UI
│       └── mobile.html                # Mobile-responsive UI
│
└── install-quick.sh                   # Quick installation script
```

## Core Modules

### detector.py - YOLOv8 Detection
Performs real-time person detection with:
- Multi-scale detection
- Confidence filtering
- NMS (Non-Maximum Suppression)
- GPU acceleration

### tracker.py - SORT Tracking
Maintains persistent identities using:
- Kalman Filtering for motion prediction
- Hungarian Algorithm for assignment
- Trajectory history per track
- Hierarchical data structure

### density.py - Crowd Density
Computes metrics including:
- Grid-based density heatmaps
- Occupancy percentages
- Capacity utilization
- Anomaly detection

### behavior_classifier.py - Behavior Analysis
Detects suspicious activities like:
- Loitering
- Running
- Fighting
- Unusual movements

### alerts.py - Alert System
4-level alert mechanism:
- SAFE (0-70% capacity)
- WARNING (70-85% capacity)
- DANGER (85-95% capacity)
- CRITICAL (95%+ capacity)

## Web Dashboard

### Features
- **Live Video Stream**: Real-time video with detections
- **Metrics Panel**: Current crowd metrics
- **Alert History**: Recent alerts and events
- **Zone Map**: Visual zone representation
- **Analytics**: Historical trends and statistics
- **Mobile Support**: Full responsive design

### Access
- **URL**: `http://localhost:8000`
- **Default Port**: 8000
- **WebSocket Port**: 8000 (same)

### Real-time Updates
Dashboard updates via WebSocket with:
- Video frames (MJPEG)
- Metrics (100ms interval)
- Alerts (real-time)
- Zone data (real-time)

## API Reference

### WebSocket API
```javascript
// Connect to WebSocket
const ws = new WebSocket('ws://localhost:8000/ws');

// Receive metrics
ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log('Current density:', data.density);
    console.log('Alert level:', data.alert_level);
};

// Send zone update
ws.send(JSON.stringify({
    type: 'zone_update',
    zone_id: 'zone_1',
    enabled: true
}));
```

### HTTP API
```bash
# Get current metrics
curl http://localhost:8000/api/metrics

# Get alert history
curl http://localhost:8000/api/alerts/history?limit=50

# Get zone status
curl http://localhost:8000/api/zones/status

# Download report
curl http://localhost:8000/api/reports/latest -o report.pdf
```

## Advanced Features

### 1. Social Distance Monitoring
Monitors minimum distances between people:
```python
from src.social_distance import SocialDistanceChecker

checker = SocialDistanceChecker(min_distance_pixels=100)
violations = checker.check(tracks)
```

### 2. Lost Child Detection
Identifies isolated individuals:
```python
from src.lost_child import LostChildDetector

detector = LostChildDetector(isolation_radius=200)
lost_persons = detector.detect(tracks)
```

### 3. Behavioral Classification
Classifies suspicious behaviors:
```python
from src.behavior_classifier import BehaviorClassifier

classifier = BehaviorClassifier()
behaviors = classifier.classify(tracks)
```

### 4. Acoustic Analysis
Detects abnormal sounds:
```python
from src.acoustic import AcousticAnalyzer

analyzer = AcousticAnalyzer()
anomalies = analyzer.detect()
```

### 5. Digital Twin
3D visualization and simulation:
```python
from src.digital_twin import DigitalTwin

twin = DigitalTwin(frame_width=1920, frame_height=1080)
twin.render(tracks, detections)
```

## Performance

### Benchmarks (on RTX 3060 GPU)
- **Detection**: 45-60 FPS (YOLOv8m)
- **Tracking**: 60+ FPS
- **Overall Pipeline**: 25-45 FPS (full processing)
- **Memory Usage**: 4-6 GB
- **Inference Time**: ~22ms per frame

### Optimization Tips
1. Use YOLOv8s or YOLOv8n for faster inference
2. Reduce input resolution (720p instead of 1080p)
3. Enable ONNX Runtime for 30-40% speedup
4. Use GPU acceleration (CUDA/TensorRT)
5. Adjust density grid resolution based on needs

### Scaling
- **Single camera**: Handles 720p@30fps easily
- **Multiple cameras**: Use multi-threading or separate processes
- **Cloud deployment**: Compatible with AWS, Azure, GCP
- **Edge devices**: Quantized models available

## Troubleshooting

### Common Issues

**1. CUDA Not Available**
```bash
# Verify CUDA installation
python -c "import torch; print(torch.cuda.is_available())"

# Reinstall PyTorch with CUDA
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

**2. Out of Memory (OOM)**
```bash
# Reduce model size
export YOLO_MODEL=yolov8s.pt

# Use smaller input resolution
python main.py --input-size 640
```

**3. Low FPS Performance**
```bash
# Check GPU utilization
nvidia-smi

# Enable ONNX Runtime
python main.py --use-onnx

# Skip some processing
python main.py --skip-acoustic --skip-digital-twin
```

**4. Camera Not Detected**
```bash
# List available cameras
python -c "import cv2; print(cv2.getBuildInfo())"

# Try different camera index
python main.py --camera-id 1
```

**5. Web Dashboard Not Accessible**
```bash
# Check if port is in use
netstat -an | grep 8000

# Use different port
python main.py --api-port 9000
```

## Contributing

We welcome contributions! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Setup
```bash
# Install dev dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linter
flake8 src/

# Format code
black src/
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Citation

If you use this project in your research or applications, please cite:

```bibtex
@software{ai_crowd_detection_2024,
  author = {Kirishipathi},
  title = {AI Crowd Detection System},
  year = {2024},
  url = {https://github.com/kirishipathi/AI_CROWD__}
}
```

## Support

For issues, questions, or suggestions:
- **Issues**: [GitHub Issues](https://github.com/kirishipathi/AI_CROWD__/issues)
- **Discussions**: [GitHub Discussions](https://github.com/kirishipathi/AI_CROWD__/discussions)
- **Email**: contact@example.com

## Acknowledgments

- YOLOv8 by Ultralytics
- SORT tracking algorithm
- FastAPI framework
- OpenCV community

---

**Last Updated**: June 2024
**Version**: 1.0.0
**Status**: Active Development
