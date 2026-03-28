💗 Sukh Sathi — AI-Powered Health Intelligence Platform
> *"Sukh Sathi" (سکھ ساتھی) — Your Companion in Wellness*
Sukh Sathi is a locally-hosted, privacy-first health monitoring web application that uses the Framingham 2008 cardiovascular risk model and DeepSeek R1 (running on-premise via Ollama) to predict 10-year CVD risk, estimate biological age, and generate personalised health suggestions — all with medical-grade data encryption.
---
📋 Table of Contents
Features
Tech Stack
Project Structure
Setup & Installation
Running the App
How It Works
Security Architecture
API Reference
Daily / Weekly Update Flow
Configuration
Known Limitations
---
✨ Features
Feature	Description
🫀 CVD Risk Calculator	Framingham 2008 ASCVD model — clinically validated 10-year risk
🧬 Biological Age Engine	DeepSeek R1 AI with rule-based fallback
💡 AI Health Suggestions	Personalised recommendations from DeepSeek R1
📅 Daily / Weekly Updates	Log habit changes, watch predictions update in real-time
⚡ Live Prediction Preview	See bio-age & CVD changes before saving an update
📈 Health Timeline	Historical trend charts (Chart.js) across all snapshots
🔒 AES-256-GCM Encryption	All medical fields encrypted at rest
🔑 bcrypt Password Hashing	No plaintext passwords ever stored
📂 Source & Algorithms Link	In-app docs link to `http://192.168.2.98:8000`
📱 Fully Responsive	Fluid layout across mobile, tablet, and widescreen
---
🛠 Tech Stack
Backend
Python 3.11+ with Flask (lightweight REST API)
SQLite (local database — no external DB required)
cryptography library (`AES-256-GCM` via `AESGCM`)
bcrypt (password hashing)
requests (DeepSeek R1 via Ollama HTTP API)
Frontend
Vanilla HTML + CSS + JavaScript (no framework)
Chart.js 4.4.1 (CDN — health timeline charts)
Google Fonts — Syne (headings) + DM Sans (body)
AI Layer
DeepSeek R1 (local LLM via Ollama at `192.168.2.174:11434`)
Graceful fallback: rule-based calculations if AI unavailable
Algorithms
Framingham 2008 ASCVD — 10-year CVD risk (gender-specific log-linear model)
Multi-factor Biological Age — lifestyle-adjusted chronological age (AI or rule-based)
---
📁 Project Structure
```
health_app/
├── backend/
│   ├── app.py                  # Flask app & all API routes
│   ├── crypto.py               # AES-256-GCM encrypt/decrypt helpers
│   ├── database/
│   │   ├── db.py               # SQLite init & connection pooling
│   │   └── health.db           # SQLite database file (auto-created)
│   └── models/
│       ├── ai_client.py        # DeepSeek R1 / Ollama HTTP client
│       ├── biological_age_model.py   # Bio-age AI + rule-based
│       ├── cvd_risk_model.py         # Framingham 2008 CVD model
│       ├── current_health_model.py   # Returns decrypted health snapshot
│       ├── health_data_model.py      # Save/retrieve health data (encrypted)
│       ├── prediction_model.py       # 10yr prediction wrapper
│       ├── suggestion_model.py       # AI health suggestions
│       └── user_model.py             # Register / login with bcrypt
├── frontend/
│   ├── css/
│   │   └── style.css           # Full design system (dark theme)
│   ├── js/                     # (empty — all JS inline per page)
│   └── pages/
│       ├── login.html          # Login page
│       ├── register.html       # Registration page
│       ├── questionnaire.html  # First-time health profile
│       ├── dashboard.html      # Main analytics dashboard
│       └── update.html         # Daily/weekly habit update + live preview
├── requirements.txt
└── README.md
```
---
⚙️ Setup & Installation
Prerequisites
Python 3.11 or higher
pip
Ollama running on your local network with DeepSeek R1 (optional — app works without it)
1. Install Python dependencies
```bash
cd health_app
pip install -r requirements.txt
```
`requirements.txt` contents:
```
flask
bcrypt
cryptography
requests
```
2. (Optional) Configure Ollama / DeepSeek R1
Edit `backend/models/ai_client.py` and update:
```python
OLLAMA_BASE_URL = "http://<your-ollama-host>:11434"
MODEL_NAME = "deepseek-r1:latest"
```
If Ollama is not available, the app automatically falls back to rule-based calculations — no crash.
3. (Optional) Set environment variables
```bash
# Production encryption key — change this!
set ENCRYPTION_KEY=your-strong-secret-key-here

# Flask session secret
set FLASK_SECRET_KEY=another-strong-random-key
```
If not set, development defaults are used (not safe for production).
---
🚀 Running the App
```bash
cd health_app/backend
python app.py
```
Then open your browser at: http://127.0.0.1:5000
The server starts on port 5000 in debug mode. Press `Ctrl+C` to stop.
---
🔬 How It Works
1. User Registration & Login
User registers with a username and password
Password is hashed with bcrypt (work factor 12) before storage
Sessions use a cryptographically random `secret_key`
2. Initial Health Profile (Questionnaire)
The user fills in:
Field	Type	Used In
Gender	Male / Female / Other	CVD model coefficients
Age	Number (1–120)	All models
Total Cholesterol	mg/dL	CVD risk, suggestions
HDL Cholesterol	mg/dL	CVD risk, suggestions
Systolic BP	mmHg	CVD risk, bio-age, suggestions
BP Medication	Yes / No	CVD risk adjustment
Smoking Status	Yes / No	CVD risk, bio-age (×5 yrs)
Diabetes	Yes / No	CVD risk
Activity Level	Low / Moderate / High	Bio-age, suggestions
Diet Quality	Poor / Average / Good	Bio-age, suggestions
Sleep Hours	0–24 hrs	Bio-age, suggestions
All numerical medical fields are AES-256-GCM encrypted before being stored in SQLite.
3. CVD Risk Calculation (Framingham 2008)
The model uses the Framingham Heart Study 2008 risk score:
```
LP = β₁·ln(age) + β₂·ln(TC) + β₃·ln(HDL) + β₄·ln(SBP) + β₅·smoker + β₆·diabetes − group_mean
10yr Risk = 1 − S₀^exp(LP)
```
Where `S₀` (baseline survival) and all `β` coefficients are gender-specific. Risk is capped at 30% per clinical convention.
Risk Categories:
Range	Category
< 5%	Low
5% – 7.5%	Borderline
7.5% – 20%	Intermediate
≥ 20%	High
4. Biological Age Estimation
Primary: DeepSeek R1 analyses all health fields holistically
Fallback (rule-based adjustments to chronological age):
Factor	Positive (adds years)	Negative (reduces years)
Activity Level	Low: +4 yrs	High: −3 yrs
Diet Quality	Poor: +3 yrs	Good: −2 yrs
Sleep	< 6 hrs: +2-3 yrs	7–9 hrs: −1 yr
Smoking	Active: +5 yrs	—
Systolic BP	≥ 140: +2 yrs	Normal: 0
5. Daily/Weekly Update & Live Preview
Each update creates a new database snapshot (not overwriting)
The Live Preview panel computes predictions client-side in < 600ms using a local port of the Framingham and bio-age formulas
On save, the backend re-runs all models with the new data
The Health Timeline chart plots all historical snapshots showing how habits changed predictions over time
---
🔐 Security Architecture
```
User Password ──► bcrypt (work factor 12) ──► hash stored in DB

Medical Data ──► AES-256-GCM (per-field) ──► base64 ciphertext in DB
                      ▲
              PBKDF2-SHA256 key derivation
              (480,000 iterations from ENCRYPTION_KEY env var)
              96-bit random nonce per record

HTTP Sessions ──► HttpOnly + SameSite=Lax cookie
                  256-bit random Flask secret key

HTTP Headers ──► X-Frame-Options: DENY
                 X-Content-Type-Options: nosniff
                 Content-Security-Policy (strict)
                 Cache-Control: no-store on medical endpoints
                 X-XSS-Protection: 1; mode=block
```
The 🔒 Encrypted badge in the dashboard UI opens a modal explaining all these layers to the user.
---
🌐 API Reference
All endpoints require an active session cookie (set after `/login`).
Method	Endpoint	Auth	Description
`POST`	`/register`	✗	Register new user
`POST`	`/login`	✗	Login & create session
`GET`	`/logout`	✓	Clear session
`GET`	`/check-user-data`	✓	Auth check + has data flag
`POST`	`/submit-health-data`	✓	Save initial health profile
`POST`	`/update-health-data`	✓	Save new update snapshot
`GET`	`/current-health`	✓	Latest decrypted health fields
`GET`	`/biological-age`	✓	AI/rule-based bio-age result
`GET`	`/cvd-risk`	✓	Framingham CVD risk result
`GET`	`/suggestions`	✓	AI/rule-based health tips
`GET`	`/history`	✓	All historical snapshots (limit 30)
`GET`	`/security-info`	✓	Current security configuration
`POST`	`/reset-data`	✓	Delete all health data for user
---
📅 Daily / Weekly Update Flow
```
User visits /pages/update.html
        │
        ▼
Form pre-fills with current saved values
        │
        ▼
User changes any field (habit or clinical value)
        │
        ▼
JS instantly re-computes bio-age & CVD risk locally (< 600ms)
Live Preview panel shows:  ▲ +2.1 yrs (red)  or  ▼ -3.0 yrs (green)
        │
        ▼
User clicks "Save Update & Recalculate"
        │
        ▼
POST /update-health-data  →  encrypted snapshot saved to DB
        │
        ▼
Redirect to dashboard → all panels refresh with new predictions
        │
        ▼
Health Timeline chart adds new data point (visible trend)
```
---
🔧 Configuration
Variable	Default	Description
`ENCRYPTION_KEY`	`sukh-sathi-dev-key-change-in-prod`	AES-256-GCM key source
`FLASK_SECRET_KEY`	Random 256-bit at startup	Flask session signing key
`OLLAMA_BASE_URL`	`http://192.168.2.174:11434`	DeepSeek R1 server
`MODEL_NAME`	`deepseek-r1:latest`	Ollama model name
`TIMEOUT`	`120` seconds	AI response timeout
---
⚠️ Known Limitations
DeepSeek R1 latency: On first inference, R1 can take 30–120 seconds. Subsequent calls are faster. The app gracefully falls back to rule-based models if a timeout occurs.
Age range: The Framingham model is validated for ages 30–74. The app computes risk outside this range but shows a disclaimer.
SQLite: Not intended for multi-user concurrent production use. For production, migrate to PostgreSQL.
HTTPS: The dev server runs on HTTP. For production, deploy behind Nginx with TLS.
Single-node Ollama: If the Ollama server at `192.168.2.174` is down, all AI features fall back automatically to rule-based.
---
📜 License
This project was built for a health hackathon. Please consult a qualified healthcare professional for any medical decisions — this tool is for educational and informational purposes only.
