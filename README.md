# 💗 Sukh Sathi — AI-Powered Health Intelligence Platform

> **"Sukh Sathi" (سکھ ساتھی)** — *Your Companion in Wellness*

Sukh Sathi is a locally-hosted, privacy-first health monitoring web application. It integrates the **Framingham 2008 Cardiovascular Risk Model** and **DeepSeek R1** (running on-premise via Ollama) to predict 10-year CVD risk, estimate biological age, and generate personalized health interventions—all secured with medical-grade AES-256-GCM encryption.

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![Flask](https://img.shields.io/badge/flask-v3.0-green.svg)
![Security](https://img.shields.io/badge/Security-AES--256--GCM-red.svg)
![AI](https://img.shields.io/badge/AI-DeepSeek--R1-purple.svg)

---

## 📋 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup & Installation](#-setup--installation)
- [How It Works](#-how-it-works)
- [Security Architecture](#-security-architecture)
- [API Reference](#-api-reference)
- [Known Limitations](#-known-limitations)

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| **🫀 CVD Risk Calculator** | Clinically validated 10-year risk via Framingham 2008 ASCVD model. |
| **🧬 Biological Age Engine** | DeepSeek R1 AI analysis with logic-based fallback. |
| **💡 AI Health Suggestions** | Hyper-personalized lifestyle interventions from local LLM. |
| **📅 Timeline Tracking** | Log habit changes and watch health metrics evolve in real-time. |
| **⚡ Live Preview** | Instant client-side re-computation of risk scores before saving updates. |
| **📈 Data Visualization** | Historical trend charts powered by Chart.js. |
| **🔒 Extreme Privacy** | AES-256-GCM encryption at rest; medical data never leaves your network. |

---

## 🛠 Tech Stack

### Backend
* **Language:** Python 3.11+
* **Framework:** Flask (Restful API)
* **Database:** SQLite (Local, lightweight)
* **Security:** `cryptography` (AES-256-GCM), `bcrypt` (Password hashing)
* **AI Integration:** `requests` (Local Ollama API)

### Frontend
* **UI:** Vanilla HTML5, CSS3 (Custom Dark Theme), JavaScript
* **Charts:** Chart.js 4.4.1
* **Typography:** Syne (Headings), DM Sans (Body)

### AI & Algorithms
* **Local LLM:** DeepSeek R1 via Ollama (`11434`)
* **Clinical Model:** Framingham 2008 ASCVD (Gender-specific log-linear model)

---

## 📁 Project Structure

```text
health_app/
├── backend/
│   ├── app.py                # Main Entry Point & API Routes
│   ├── crypto.py             # AES-256-GCM Encryption Logic
│   ├── database/
│   │   ├── db.py             # SQLite Initialization
│   │   └── health.db         # Local Encrypted Database
│   └── models/
│       ├── ai_client.py      # DeepSeek R1 / Ollama Interface
│       ├── cvd_risk_model.py # Framingham 2008 Implementation
│       └── user_model.py     # Auth & bcrypt Logic
├── frontend/
│   ├── css/style.css         # Global Design System
│   └── pages/                # UI Templates (Dashboard, Update, etc.)
├── requirements.txt
└── README.md
