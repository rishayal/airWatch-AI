# AirWatch AI 🌍
A hackathon MVP for community-powered local air-quality awareness.
# 🌍 AirWatch AI – Community-Powered Air Quality Monitoring

**Making air pollution visible, understandable, and reportable through data and community participation.**

AirWatch AI is an environmental monitoring platform designed to help citizens understand local air pollution, identify potential pollution hotspots, analyze air-quality trends, and report environmental concerns.

The platform combines air-quality data from the Open-Meteo Air Quality API with community-submitted observations and Python-based statistical analysis to provide meaningful environmental insights.

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [AI Tools and Statistical Analysis](#-ai-tools-and-statistical-analysis)
- [Technology Stack](#-technology-stack)
- [Data Sources](#-data-sources)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [API Endpoints](#-api-endpoints)
- [Environmental Rights Centre](#-environmental-rights-centre)
- [Demo Video](#-demo-video)
- [Future Improvements](#-future-improvements)
- [Limitations and Data Transparency](#-limitations-and-data-transparency)
- [License](#-license)

---

## 🚨 Problem Statement

Air pollution is a growing environmental concern that affects public health, communities, and the environment.

However, citizens often face difficulties accessing understandable, location-specific air-quality information. They may also lack a platform to report local pollution activities and monitor environmental concerns.

Existing air-quality information does not always provide an easy way for communities to connect environmental data with their own observations.

## 💡 Our Solution

AirWatch AI addresses this problem through a community-powered environmental monitoring platform.

It brings together:

- Location-based air-quality information.
- Historical pollution trend analysis.
- Statistical identification of unusual pollution changes.
- Pollution hotspot comparison.
- Community-based environmental reporting.
- Environmental awareness and rights information.

Our goal is to make environmental information accessible and encourage communities to participate in identifying and reporting pollution concerns.

---

## ✨ Key Features

### 1. Interactive Air Quality Map

- Interactive map powered by Leaflet.
- View air-quality information for different geographical locations.
- Select predefined locations.
- Browser-based geolocation through the "Use My Location" feature.
- View important pollution indicators, including US AQI, PM2.5, and PM10.

### 2. Air Quality Monitoring

Retrieve location-specific air-quality information using the Open-Meteo Air Quality API.

The dashboard displays:

- US Air Quality Index (AQI).
- PM2.5 concentration.
- PM10 concentration.
- Historical air-quality readings.

### 3. Historical Pollution Trends

- Visualize hourly air-quality readings.
- Understand how pollution levels change over time.
- Identify possible patterns in historical pollution data.

### 4. Statistical Anomaly Detection

AirWatch AI uses statistical analysis to identify unusual changes in air-quality readings.

- Compare readings against a calculated baseline.
- Flag readings that show unusual deviations.
- Present statistical insights to help users understand pollution changes.

### 5. Pollution Hotspot Comparison

- Compare modeled AQI readings across multiple locations.
- Identify areas with relatively higher pollution levels.
- Explore pollution differences around a selected geographical location.

### 6. Community Pollution Reporting

Citizens can contribute environmental observations by submitting reports about:

- Smoke
- Dust
- Industrial emissions
- Other pollution-related concerns

Each report includes relevant information such as its category, description, and location.

Reports can be monitored through different statuses:

- **Pending:** Report submitted and awaiting review.
- **Verified:** Report reviewed and verified.
- **Rejected:** Report reviewed but not accepted.

### 7. Community Pattern Analysis

AirWatch AI analyzes submitted community reports to:

- Identify frequently reported pollution categories.
- Understand recurring community concerns.
- Present patterns in reported environmental issues.
- Suggest relevant awareness or environmental actions.

### 8. Environmental Rights Centre

An information section designed to improve environmental awareness.

It provides information about environmental rights, international environmental principles, and ways citizens can participate in environmental protection.

---

## 🤖 AI Tools and Statistical Analysis

AirWatch AI uses AI-assisted development and Python-based statistical analysis to build an environmental monitoring and analytics platform.

### AI Development Tool

**Claude by Anthropic**

Claude was used as an AI development assistant during the development of AirWatch AI.

It supported:
- Code development and implementation.
- Debugging and troubleshooting.
- Problem-solving and technical guidance.
- Improving code structure and development workflows.

### Python-Based Statistical Analysis

The application uses statistical analysis and data-driven techniques to extract meaningful insights from environmental information.

| Capability | Description |
|---|---|
| Trend Analysis | Examines historical AQI readings to identify pollution patterns. |
| Anomaly Detection | Flags unusual changes by comparing readings against a statistical baseline. |
| Hotspot Analysis | Compares modeled AQI values across different geographical locations. |
| Community Pattern Analysis | Identifies frequently reported pollution categories. |
| Environmental Insights | Provides data-driven summaries and suggested actions. |

**AI approach:** AI-assisted software development using Claude, combined with Python-based statistical analysis, anomaly detection, and data-driven pattern identification.

**Integration note:** Claude assisted in the development process. It is not currently integrated as an external generative AI API within the application.

---

## 🛠️ Technology Stack

### Frontend

- **React.js** – Building the interactive user interface.
- **Vite** – Frontend development and build tool.
- **Leaflet / React Leaflet** – Interactive geographical maps.
- **Recharts** – Data visualization and trend charts.
- **CSS** – Application styling and responsive interface.
- **Lucide React** – Interface icons.

### Backend

- **Python** – Backend processing and statistical analysis.
- **FastAPI** – REST API development.
- **SQLAlchemy** – Database interaction and ORM.
- **Uvicorn** – ASGI server.

### Database

- **SQLite** – Local development database.
- **PostgreSQL** – Optional database for deployment.

### External Services and AI Tools

- **Open-Meteo Air Quality API** – Air-quality information.
- **Copernicus Atmosphere Monitoring Service (CAMS)** – Underlying atmospheric data used by the Open-Meteo air-quality service.
- **Claude (Anthropic)** – AI-assisted development, coding, debugging, and problem-solving.

---

## 🌐 Data Sources

AirWatch AI retrieves air-quality information through the Open-Meteo Air Quality API.

Data includes:

- US AQI
- PM2.5
- PM10
- Historical hourly readings

**API documentation:** https://open-meteo.com/en/docs/air-quality-api

The application uses modeled atmospheric data rather than direct street-level sensor measurements.

---

## 📁 Project Structure

```text
airWatch-AI/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   └── ...
│   │
│   ├── requirements.txt
│   ├── .env.example
│   └── airwatch.db
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── api.js
│   │   ├── main.jsx
│   │   ├── style.css
│   │   └── EnvironmentalRights.jsx
│   │
│   ├── index.html
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these instructions to run AirWatch AI locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/rishayal/airWatch-AI.git
```

Navigate into the project:

```bash
cd airWatch-AI
```

### Step 2: Set Up the Backend

Open a terminal:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell:**

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

If an `.env.example` file is available, copy it to `.env` and configure the required settings.

For local development, SQLite is used by default.

Example:

```env
DATABASE_URL=sqlite:///./airwatch.db
FRONTEND_ORIGIN=http://localhost:5173
```

### Step 4: Start the Backend Server

From the `backend` directory, run:

```bash
python -m uvicorn app.main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

To access interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 5: Set Up the Frontend

Open a second terminal and navigate to the project frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

For Windows PowerShell, if the npm script execution policy causes an issue, use:

```powershell
npm.cmd install
```

### Step 6: Start the Frontend

Run:

```bash
npm run dev
```

Or, in PowerShell:

```powershell
npm.cmd run dev
```

Open the application in your browser:

**http://localhost:5173**

The frontend and backend should now be running together.

---

## 🔌 API Endpoints

AirWatch AI provides REST API endpoints through FastAPI.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check backend health. |
| GET | `/api/locations` | Retrieve available locations. |
| GET | `/api/air-quality` | Retrieve air-quality readings. |
| GET | `/api/insights` | Retrieve statistical insights. |
| GET | `/api/geocode` | Search for geographical locations. |
| GET | `/api/hotspots` | Compare pollution levels across locations. |
| GET | `/api/community-insights` | Analyze community report patterns. |
| GET | `/api/reports` | Retrieve community reports. |
| POST | `/api/reports` | Submit a new community report. |
| PATCH | `/api/reports/{id}/verify` | Update a report's review status. |

### Example API Requests

Retrieve air quality for Lahore:

```text
GET /api/air-quality?latitude=31.5204&longitude=74.3587&past_days=2
```

Retrieve environmental insights:

```text
GET /api/insights?latitude=31.5204&longitude=74.3587
```

Search for a city:

```text
GET /api/geocode?q=London
```

Retrieve community insights:

```text
GET /api/community-insights
```

For complete API documentation, visit:

http://127.0.0.1:8000/docs

---

## 🌱 Environmental Rights Centre

AirWatch AI also focuses on environmental awareness and citizen participation.

The Environmental Rights Centre provides information about:

- Environmental protection.
- International environmental principles.
- Citizen awareness and participation.
- Reporting environmental concerns.
- The importance of protecting clean air and a healthy environment.

Our vision is to help citizens become more informed and active participants in environmental protection.

---

## 🎥 Demo Video

**Project Demonstration:**

https://youtu.be/J8B7FQNcQfo?si=nTs7izKDrUEHv3bv

The demonstration will showcase:

1. Introduction to AirWatch AI.
2. Interactive air-quality map.
3. Location selection and AQI readings.
4. Historical pollution trends.
5. Statistical anomaly detection.
6. Pollution hotspot comparison.
7. Community pollution reporting.
8. Community insights and Environmental Rights Centre.

---

## 🚀 Future Improvements

We aim to expand AirWatch AI with additional capabilities:

- Integration with physical air-quality sensors for more localized measurements.
- Improved statistical models for pollution trend analysis.
- More advanced short-term forecasting when sufficient data is available.
- Stronger community report verification and moderation.
- Secure user authentication and moderator roles.
- More detailed environmental insights.
- Expanded geographical coverage and environmental datasets.
- Improved reporting and complaint tracking.

---

## ⚠️ Limitations and Data Transparency

- Air-quality values obtained through Open-Meteo are modeled grid estimates, not direct street-level sensor readings.
- Community reports represent observations submitted by users and are not automatically verified.
- Statistical anomaly detection identifies unusual data patterns but does not independently establish the cause of pollution.
- Claude was used as a development assistant and is not an integrated AI service in the deployed application.
- The current report verification endpoint is intended for a local hackathon demonstration and requires moderator authentication before production deployment.

We believe transparency about environmental data and technology is essential for building trust.

---

## 📜 License

This project was developed as a hackathon MVP.



---

**AirWatch AI – Turning Environmental Data into Community Action. 🌍**

## Features
- Interactive Leaflet map
- Open-Meteo air-quality readings (US AQI, PM2.5, PM10)
- Hourly trend chart
- Community reports with pending/verified/rejected status
- Statistical anomaly flag and transparent baseline estimate\n- Browser geolocation (only after the visitor chooses “Use my location”) with city search and presets (worldwide)\n- modeled-AQI hotspot comparison around any chosen area\n- Community report category patterns and suggested actions
- FastAPI + SQLAlchemy; SQLite locally, PostgreSQL in deployment

**Important data note:** Open-Meteo air-quality values are model-based grid estimates, not street-level sensor readings. Community reports are observations, not measurements, and remain unverified until reviewed. The included verification endpoint is intentionally unauthenticated for a local hackathon demo; protect it with moderator authentication before deployment.

## Requirements
Python 3.10+, Node.js 18+, Git. PostgreSQL is optional locally; SQLite is used by default.

## Start backend (VS Code terminal 1)
```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# Optional: copy .env.example to .env and edit DATABASE_URL
uvicorn app.main:app --reload
```
API: http://127.0.0.1:8000 · Swagger: http://127.0.0.1:8000/docs

## Start frontend (VS Code terminal 2)
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. For location-specific readings, press **Use my location** and allow the browser permission prompt. If permission is declined or unavailable, search for your city (or pick a preset). Browser geolocation generally requires HTTPS or localhost.

## PostgreSQL
Create database `airwatch`, then set in `backend/.env`:
```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/airwatch
FRONTEND_ORIGIN=http://localhost:5173
```

## API
- `GET /api/health`
- `GET /api/locations`
- `GET /api/air-quality?latitude=31.5204&longitude=74.3587&past_days=2`
- `GET /api/insights?latitude=31.5204&longitude=74.3587`\n- `GET /api/geocode?q=London` (city search)\n- `GET /api/hotspots?latitude=..&longitude=..&name=..` (six query points around any location; Lahore demo points if omitted)\n- `GET /api/community-insights` (report category counts and suggested action)
- `GET /api/reports`
- `POST /api/reports`
- `PATCH /api/reports/{id}/verify?decision=verified` (demo-only; secure before deployment)

## Push to GitHub
Create an empty GitHub repository named `airwatch-ai`, then run from this folder:
```bash
git init
git add .
git commit -m "Build AirWatch AI MVP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/airwatch-ai.git
git push -u origin main
```

## Before production
Add authentication/roles, protected moderator routes, rate limits, input moderation, image storage with size/type checks, migrations (Alembic), tests, logging, privacy policy, and deployment secrets. Add a trusted sensor network if you need street-level measured readings.

Data source and attribution: Open-Meteo Air Quality API / Copernicus Atmosphere Monitoring Service (CAMS): https://open-meteo.com/en/docs/air-quality-api. Check current terms and attribution requirements before deployment.
