# 🚦 AI-Powered Traffic Violation Detection System (AITVDS)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.116.1-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB.svg?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF.svg?style=for-the-badge&logo=yolo&logoColor=black)](https://docs.ultralytics.com/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

An enterprise-grade, end-to-end automated traffic surveillance and violation enforcement system powered by State-of-the-Art Computer Vision and Deep Learning pipelines.

---

## 📌 Executive Summary

Modern urban environments demand intelligent traffic management. **AITVDS** automates multi-camera video feed processing to detect real-time traffic infractions, extract motor vehicle license plates via OCR, estimate vehicle speeds, and trigger automated alerts via cloud-native webhooks.

### Key Highlights
- **Multi-Class Detection**: Detects vehicles, riders, safety helmets, traffic signals, and license plates simultaneously.
- **Robust Tracking Engine**: Leverages ByteTrack for high-accuracy multi-object trajectory association under heavy occlusion.
- **Automatic License Plate Recognition (ALPR)**: Customized YOLO-OCR pipeline tailored for structured and unstructured license plate layouts.
- **Event-Driven Microservices**: Containerized architecture designed with FastAPI, React, MongoDB, and N8N workflow automation.

---

## 📐 System Architecture

```
                                  +-----------------------+
                                  |   RTSP Camera Stream  |
                                  +-----------+-----------+
                                              |
                                              v
                              +---------------+---------------+
                              |    Inference Engine (YOLO)    |
                              |  - Vehicle & Helmet Detector  |
                              |  - Stop Line & Red-Light Logic|
                              |  - Speed Estimator (ByteTrack)|
                              +---------------+---------------+
                                              |
                                              v
                              +---------------+---------------+
                              |   FastAPI Orchestrator Engine |
                              +-------+---------------+-------+
                                      |               |
                                      v               v
                     +----------------+--+         +--+----------------+
                     |  MongoDB Storage  |         |  N8N Automation   |
                     |  & Violations DB  |         |  Discord Webhook  |
                     +-------------------+         +-------------------+
```

---

## 🌟 Core Capabilities

| Capability | Technical Description |
| :--- | :--- |
| **🚨 Red-Light Enforcement** | Monitors designated virtual stop-lines; tracks vehicle bounding box centroids relative to traffic signal states. Includes dynamic right-turn filtering. |
| **🪖 Safety Helmet Audit** | Classifies rider-motorcycle associations to detect non-helmet wearing occupants in real time. |
| **⚡ Speed Estimation** | Utilizes pixel-to-meter camera calibration and optical flow trajectory tracking via ByteTrack to measure instant vehicle speed. |
| **💳 ALPR / OCR Extraction** | Bounding box cropping and secondary inference pipeline for robust text extraction on license plates. |
| **🖥️ Central Command Dashboard** | Interactive multi-stream live monitoring UI with automated flag review, audit logs, and analytics metrics. |

---

## 🛠️ Technology Stack

```
├── Computer Vision & AI : PyTorch, YOLOv8 (Ultralytics), OpenCV, ByteTrack
├── Backend Framework    : Python 3.10+, FastAPI, Pydantic, Uvicorn
├── Frontend Stack       : React 18, TypeScript, Ant Design, Zustand
├── Data Storage         : MongoDB
├── Automation & Alerts  : N8N Webhook Service, Discord API
└── Infrastructure      : Docker, Docker Compose, Shell Scripting
```

---

## ⚡ Quick Start Guide

### Prerequisites
- [Docker Engine](https://docs.docker.com/engine/install/) `v20.10+` and [Docker Compose](https://docs.docker.com/compose/install/) `v2.0+`
- NVIDIA GPU with CUDA support *(recommended for multi-stream realtime inference)*

### 1. Repository Setup & Model Weights

```bash
# Clone the repository
git clone https://github.com/trantrungtien-git/AI-Powered-Traffic-Violation-Detection-System.git
cd AI-Powered-Traffic-Violation-Detection-System

# Ensure the weights directory exists
mkdir -p backend/models
```
> **Note**: Place your trained weight files (`best.pt` for object detection and `license_plate.pt` for ALPR OCR) into the `backend/models/` directory before starting.

### 2. Deployment via Orchestration Script

```bash
# Spin up all containerized microservices
bash run.sh up
```

Alternatively, deploy individual services using Docker Compose:

```bash
docker compose -f docker-compose.mongo.yml up -d       # Database Layer
docker compose -f docker-compose.backend.yml up -d     # AI Core & REST API
docker compose -f docker-compose.frontend.yml up -d    # Control Panel UI
docker compose -f docker-compose.n8n.yml up -d         # Alert Engine (Optional)
```

---

## 🖥️ Application Gateways

Once deployed, access individual services through the following local endpoints:

| Service | Portal URL | Description |
| :--- | :--- | :--- |
| **Control Dashboard** | `http://localhost:3000` | Real-time surveillance & violation audit panel |
| **REST API Server** | `http://localhost:8000` | Backend API service |
| **Interactive API Docs**| `http://localhost:8000/docs` | OpenAPI / Swagger API reference |
| **MongoDB Portal** | `http://localhost:8002` | Database management portal |
| **N8N Workflow** | `http://localhost:8001` | Automated notification workflow engine |

---

## 🤖 N8N Automation Setup

1. Launch N8N at `http://localhost:8001` and create an administrator profile.
2. Select **Workflows -> Import from File**.
3. Choose `n8n/workflows/chat discord.json`.
4. Configure your target **Discord Webhook URL** within the HTTP node settings and toggle the workflow to **Active**.
5. Test integration:
   ```bash
   bash test_n8n_webhook.sh
   ```

---

## 🔌 Core API Specifications

```http
GET /api/stream?src={rtsp_url}&fps=30&detection=true
```
> Opens an optimized RTSP video stream with active object detection overlays.

```http
GET /api/violations?status=unverified&page=1
```
> Retrieves paginated records of unconfirmed violation incidents for human audit.

For comprehensive endpoint specifications and schema definitions, visit the interactive Swagger UI at `http://localhost:8000/docs`.

---

## 📂 Project Architecture

```
AI-Powered-Traffic-Violation-Detection-System/
├── backend/                  # FastAPI Core Application & Inference Engine
│   ├── api/                 # REST Controller Endpoints
│   ├── core/                # Detection, Tracking, and Analytics Modules
│   ├── config/              # Application Configurations & Environmental Vars
│   └── models/              # Neural Network Model Weights (.pt)
├── frontend/                # React Dashboard UI
│   └── src/
│       ├── pages/           # LiveMonitor, Violations, Reports, Settings
│       └── components/      # Modular UI Widgets & Controls
├── mongo-service/           # Database Access Layer
├── n8n/                     # Webhook Automation Definitions
└── docker-compose.*.yml     # Multi-Container Compose Manifests
```

---

## 📝 License

Distributed under the **MIT License**. See `LICENSE` for more information.
