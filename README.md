# LifeBridge 🛡️
**Advanced Fall Detection & Medical Monitoring System**

LifeBridge is a modular, edge-oriented system designed to detect, process, and react to critical fall events in real time. Built for privacy and reliability, all sensor data is processed locally using physics-based algorithms, ensuring immediate response without cloud dependency.

> Team project developed at Shenkar College.

## Key Features
* **Physics-Based Detection** – analyzes 3D acceleration (X, Y, Z) to distinguish between normal walking and high-G impacts using the Signal Vector Magnitude (SVM) algorithm.
* **Secure Caregiver Dashboard** – authenticated web interface (FastAPI + JWT/session) with real-time multi-line charts (Chart.js) and system status.
* **Emergency Interlock** – automatically pauses monitoring and locks the UI on fall detection until a caregiver formally *acknowledges* and *resolves* the alert.
* **Smart Alerting & Deduplication** – prevents caregiver alert fatigue through cooldown windows and state management.
* **Edge-First Architecture** – lightweight FastAPI backend with an asynchronous simulation engine and zero-config SQLite persistence.

## 🛠️ Technical Overview
The detection engine uses the **Signal Vector Magnitude (SVM)** formula to normalize 3D impact forces into a single scalar:

$$Total\ Acceleration = \sqrt{x^2 + y^2 + z^2}$$

* **Walking baseline:** rhythmic oscillations around 9.8 m/s² (1G).
* **Fall signature:** sharp spikes above 24.0 m/s² (>2.4G) followed by an inactivity window.

## Tech Stack
Python · FastAPI · SQLite · Chart.js · JWT · HTML/CSS/JavaScript

## Installation & Setup

**1. Create and activate a virtual environment (recommended)**
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# Mac / Linux
python3 -m venv venv
source venv/bin/activate
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Configure environment variables**
```bash
cp .env.example .env
```

**4. Run the server**
```bash
uvicorn app.main:app --reload
```

Then open: http://127.0.0.1:8000/login

## Demo Checklist
- Login / register
- Simulate a fall
- Acknowledge + resolve the alert
- View activity
- Export logs

## API Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/login` | GET / POST | Caregiver authentication portal. |
| `/api/status` | GET | Current system state (Normal vs. Danger). |
| `/api/activity` | GET | Historical X, Y, Z and SVM data for chart rendering. |
| `/api/alerts` | GET | Active and resolved fall alerts. |
| `/api/events` | POST | Webhook that ingests raw sensor data from edge devices. |

## Documentation
Detailed architecture and design documents are in the `/docs` folder:
- Project Book & Maintenance Manual
- System Architecture & LDD
- API & Endpoint Mapping
- Database Schema

## Repository Structure
```text
app/        Core application code (api routes, db models, services logic)
docs/       Technical documentation and architectural decisions
scripts/    Utility scripts, including the physics-based motion simulator
static/     Frontend assets (.js, .css, images)
templates/  HTML views rendered by the server
```
