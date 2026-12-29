# Digital Anaesthesia Digitizer

A local, camera-first computer vision system that reads vital signs (HR, SpO2, NIBP, EtCO2) from anaesthesia monitor displays and turns them into timestamped case records.

> **Disclaimer:** Academic research and demonstration prototype. This is **not** a certified medical device and must not be used for clinical decisions or patient care.

## Demo Video

[![Watch the demo](https://img.youtube.com/vi/Cu6y5Kq858g/hqdefault.jpg)](https://youtu.be/Cu6y5Kq858g)

## Features

- Input from a USB webcam, screen share or the built-in monitor simulator
- One-time region-of-interest (ROI) calibration
- Offline OCR using RapidOCR (ONNX Runtime) and OpenCV seven-segment recognition
- Glare detection and physiological range validation
- SQLite storage, live Chart.js dashboard and PDF/HTML reports
- Accuracy verification against simulator ground truth
- Optional cloud vision fallback, disabled by default (`ENABLE_CLOUD_VISION=false`)

## Architecture

```text
Monitor / Webcam / Simulator
          |
Capture App (ROI calibration, 1-second crops)
          |
FastAPI backend (preprocessing, OCR, validation)
          |
SQLite -> Dashboard, Reports, Verification page
```

## Tech Stack

Python, FastAPI, OpenCV, RapidOCR, ONNX Runtime, SQLite, JavaScript, Chart.js

## Getting Started

```bash
git clone https://github.com/riddhishelke/anaesthesia-digitizer.git
cd anaesthesia-digitizer
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

| Page | URL |
|---|---|
| Capture app | http://localhost:8000/app/index.html |
| Dashboard | http://localhost:8000/app/dashboard.html |
| Verification | http://localhost:8000/app/verify.html |
| Simulator | http://localhost:8000/simulator/index.html |
| API docs | http://localhost:8000/docs |

## Usage

1. Open the simulator and the capture app side by side.
2. Select your webcam or screen share.
3. Draw boxes around HR, SpO2, NIBP and EtCO2.
4. Click **Start Case**.
5. View trends and download reports from the dashboard.

## Project Structure

```text
backend/      API, OCR, validation, database, reports
capture-app/  Capture, dashboard and verification pages
simulator/    Monitor simulator
```

## Future Work

- Encryption, role-based access and audit logs
- HL7 v2 / FHIR export
- Automatic ROI detection and tracking
- Docker setup for easier PDF rendering on Windows
