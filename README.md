# 🚦 AI-Powered Traffic Violation Detection System

An automated traffic violation detection and recording system leveraging YOLO, Computer Vision, and Artificial Intelligence.

![Python](https://img.shields.io/badge/python-3.10%2B-brightgreen)
![FastAPI](https://img.shields.io/badge/FastAPI-0.116.1-009688)
![React](https://img.shields.io/badge/React-18-blue)
![YOLO](https://img.shields.io/badge/YOLO-v8-yellow)

---

## 📋 Key Features

### 🎯 Violation Detection
- **Red Light Running**: Automatically detects vehicles running red lights (includes filtering for legal right turns).
- **Helmetless Riding**: Identifies motorcycle riders not wearing safety helmets.
- **Speeding Detection**: Measures vehicle speeds and triggers speeding alerts.

### 🤖 AI & Computer Vision
- **YOLO Detector**: Detects 10 object classes (vehicles, helmets, traffic lights, license plates, etc.).
- **ByteTrack**: Multi-object tracking for robust vehicle trajectory monitoring.
- **YOLO OCR**: Optical Character Recognition for automatic license plate recognition (ALPR).
- **Stop Line Detection**: Automatically identifies stop line coordinates.

### 💻 Interface & Management
- **Live Dashboard**: Real-time multi-camera stream monitoring.
- **Violation Management**: Review, verify, and manage recorded violations.
- **Analytics & Reporting**: Interactive statistical reporting with visual charts.
- **Notification Integration**: Integrated with Discord and N8N for automated alert dispatching.

---

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Python 3.10+ (if running locally)
- Node.js 18+ (for frontend development)

### Step 1: Prepare Weights / Models

```bash
# Create models directory if it doesn't exist
mkdir -p backend/models

# Place model weight files into backend/models/:
# - best.pt (YOLO detection weights)
# - license_plate.pt (YOLO OCR license plate weights)
```

### Step 2: Run System

```bash
# Clone repository
git clone https://github.com/trantrungtien-git/AI-Powered-Traffic-Violation-Detection-System.git
cd AI-Powered-Traffic-Violation-Detection-System

# Start all services via script
bash run.sh up

# Or start services individually using Docker Compose:
docker compose -f docker-compose.mongo.yml up -d       # MongoDB
docker compose -f docker-compose.backend.yml up -d     # Backend API
docker compose -f docker-compose.frontend.yml up -d    # Frontend
docker compose -f docker-compose.n8n.yml up -d         # N8N (optional)
```

### Step 3: Access Applications

```
Frontend:     http://localhost:3000
Backend API:  http://localhost:8000
API Docs:     http://localhost:8000/docs
MongoDB Admin:http://localhost:8002
N8N:          http://localhost:8001
```

### Stop System

```bash
bash run.sh down
```

---

## 🤖 N8N Automation (Optional)

N8N handles automated notification dispatching whenever a violation is confirmed.

### Setup Instructions:

1. **Access N8N UI**: Open `http://localhost:8001`
2. **Account Setup**: Register an admin account (first-time initialization).
3. **Import Workflow**:
   - Navigate to Menu → Import workflow
   - Select file: `n8n/workflows/chat discord.json`
   - Save and Activate the workflow.
4. **Discord Webhook Configuration**: Configure your Discord Webhook URL within the node settings.

### Test Notifications:

```bash
bash test_n8n_webhook.sh
```

---

## 📡 API Endpoints

### Streaming
```
GET /api/stream?src={rtsp_url}&fps=30&detection=true
```

### Cameras
```
GET    /api/cameras           # Get camera list
POST   /api/cameras           # Add a new camera
DELETE /api/cameras/{id}      # Delete a camera
```

### Violations
```
GET /api/violations                    # Get violation records
PUT /api/violations/{track_id}         # Update violation status
```

For full API documentation, visit: `http://localhost:8000/docs`

---

## 🛠️ Tech Stack

- **Backend**: FastAPI, YOLOv8, ByteTrack, OpenCV, PyTorch
- **Frontend**: React 18, TypeScript, Ant Design, Zustand
- **Database**: MongoDB
- **Automation**: N8N
- **DevOps & Infrastructure**: Docker, Docker Compose

---

## 📁 Project Structure

```
traffic-violation/
├── backend/              # FastAPI backend service
│   ├── api/             # REST API endpoints
│   ├── core/            # Core AI logic (detection, tracking, violations)
│   ├── config/          # Configurations
│   └── models/          # YOLO weight files
├── frontend/            # React frontend application
│   └── src/
│       ├── pages/       # LiveMonitor, Violations, Reports, Settings
│       └── components/  # Reusable UI components
├── mongo-service/       # MongoDB service API
├── n8n/                 # N8N workflows
│   └── workflows/       # JSON workflow definitions
└── docker-compose.*.yml # Service container configs
```

---

## 🐛 Troubleshooting

### Model Weights Not Found
```bash
# Verify model weight files exist
ls backend/models/best1.pt
ls backend/models/license_plate.pt
```

### MongoDB Connection Failed
```bash
# Check running containers
docker compose ps

# Restart MongoDB container
docker compose -f docker-compose.mongo.yml restart
```

### View Service Logs
```bash
# All running services
docker compose logs -f

# Specific backend service
docker compose logs -f backend
```

### Rebuild Environment
```bash
docker compose down
docker compose build --no-cache
docker compose up -d
```

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.
