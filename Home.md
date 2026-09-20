<h1 align="center">
  <br/>
  🛰️ AeroVision Wiki
  <br/>
</h1>

<h4 align="center">
  India's Premier Geospatial Atmospheric Intelligence Platform
</h4>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.2.1-7c3aed?style=flat-square"/>
  <img alt="FastAPI" src="https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi"/>
  <img alt="React" src="https://img.shields.io/badge/Frontend-React%2019-61dafb?style=flat-square&logo=react"/>
  <img alt="Three.js" src="https://img.shields.io/badge/3D%20WebGL-Three.js-black?style=flat-square&logo=three.js"/>
  <img alt="Supabase" src="https://img.shields.io/badge/Database-Supabase%20%2B%20SQLite%20Fallback-3ecf8e?style=flat-square&logo=supabase"/>
</p>

<p align="center">
  <strong>Lead Developer / Student Researcher:</strong> Aaryan Kasaudhan (<a href="mailto:aaryankasaudhan91@gmail.com">aaryankasaudhan91@gmail.com</a>)<br/>
  <em>Academic Student Research Project · Non-Commercial Open Science Demonstration</em>
</p>

---

## 🌐 About AeroVision

AeroVision is a full-stack, real-time geospatial intelligence platform for atmospheric monitoring, air quality analysis, and public health risk assessment across the Indian subcontinent. It fuses satellite telemetry (NASA FIRMS, ESA Sentinel-5P NRTI TROPOMI), CPCB ground sensor networks, and AI/ML spatial models into a high-performance command-center interface.

The project aligns with the **National Clean Air Programme (NCAP)**, **UN SDG 11.6**, and atmospheric science research mandates.

---

## 📖 Wiki Navigation

### 📦 Getting Started
| Page | Description |
|---|---|
| [[Installation & Setup]] | Step-by-step local development environment setup |
| [[Environment Variables & API Keys]] | How to obtain all required credentials and API keys |

### 🏗️ Architecture & Design
| Page | Description |
|---|---|
| [[System Architecture]] | Full technical architecture — backend, frontend, data flow |
| [[Database Schema]] | Supabase PostgreSQL/PostGIS schema and Local SQLite fallback architecture |
| [[API Reference]] | Complete REST API documentation for all 18 endpoints |

### 🛰️ Data & Machine Learning
| Page | Description |
|---|---|
| [[Data Sources & Ingestion Pipelines]] | Satellite, ground, and weather data acquisition pipelines |
| [[ML Models & Algorithms]] | AQI engine, HCHO hotspot detection, CNN-LSTM, transport analysis |

### 🖥️ Feature Guides
| Page | Description |
|---|---|
| [[Dashboard Modules Guide]] | User guide for all 9 dashboard views including Real-Time Live HCHO Stream |
| [[Mapping Engine]] | 2D Leaflet (IDW + wind streamlines) and 3D Three.js WebGL spatial visualization |
| [[Health Impact Early Warning System]] | Composite health risk scoring system |
| [[AI Insights & Report Generation]] | Gemini AI analysis and scientific PDF reports |

### ⚙️ Operations
| Page | Description |
|---|---|
| [[Deployment Guide]] | Production deployment and cloud hosting instructions |
| [[Troubleshooting & Known Issues]] | Common problems, offline fallback, and solutions |

---

## 🔧 Tech Stack Overview

| Layer | Technology |
|---|---|
| **Backend** | Python 3.11+, FastAPI 0.115, Uvicorn |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4 |
| **Database** | Supabase (PostgreSQL + PostGIS) + Embedded SQLite Fallback (`aerovision.db`) |
| **Maps** | Leaflet + react-leaflet (2D GIS), Three.js WebGL (3D Atmospheric Canvas) |
| **Charts** | Recharts (Area, Line, Bar, Radar) |
| **ML/AI** | scikit-learn, TensorFlow, PyTorch, Google Gemini |
| **Geospatial** | GeoPandas, xarray, Rasterio, PySAL, Google Earth Engine |
| **Data Sources** | NASA FIRMS, ESA TROPOMI (Offline & NRTI Stream), CPCB, ECMWF ERA5 |

---

## 📊 Key Metrics

- **29** real CPCB ground monitoring stations
- **18** REST API endpoints (including `/api/hcho/live`)
- **9** interactive dashboard modules
- **4** spatial ML anomaly detection algorithms (Percentile, DBSCAN, Getis-Ord Gi*, Moran's I)
- **320** animated atmospheric wind streamline particles in 3D WebGL
- **5s / 10s / 30s** customizable live telemetry polling cadence
- **15-second** auto-refresh global sync engine

---

## 📌 Version History

| Version | Date | Highlights |
|---|---|---|
| V1.2.1 | September 2026 | 3D WebGL overhaul (India vector masking, continuous wind particles, smooth camera lerp, full-screen portal), Real-Time Live HCHO Telemetry Stream (`/api/hcho/live`), hybrid DB resilience (Supabase + Local SQLite fallback), student research project terms & attribution |
| V1.2.0 | June 2026 | Production release — Health Impact System, Transport Analysis, AI Insights |
| V1.1.0 | May 2026 | HCHO hotspot detection, Fire correlation, Weather forecasts |
| V1.0.0 | April 2026 | Initial release — AQI dashboard, Pollutant maps, 2D/3D mapping |

---

<p align="center">
  Built with ❤️ by Aaryan Kasaudhan for India's atmospheric intelligence mission
</p>
