# e-Swasthya (SIH) — Migrant Worker Digital Health Record & Surveillance Platform

> A full-stack, multilingual digital healthcare portal designed to give Kerala's migrant workforce portable medical records, OCR-parsed prescriptions, AI health summaries, emergency assistance, and infectious-disease hotspot tracking—aligned with the UN Sustainable Development Goals (SDGs).

---

## Table of Contents

1. [Problem & Motivation](#problem--motivation)
2. [System Architecture](#system-architecture)
3. [Key Features](#key-features)
4. [Tech Stack](#tech-stack)
5. [Directory Structure](#directory-structure)
6. [Frontend Pages & Routes (`client/`)](#frontend-pages--routes-client)
7. [API Reference (`server/` — `/api/v1`)](#api-reference-server--apiv1)
8. [Data Models (`server/models/`)](#data-models-servermodels)
9. [Environment Variables](#environment-variables)
10. [Setup & Running Locally](#setup--running-locally)

---

## Problem & Motivation

Kerala hosts a large migrant worker population, many of whom lack centralized or portable health records across clinics and districts. This creates gaps in continuity of care, medication tracking, language accessibility, and public-health disease surveillance.

**e-Swasthya** addresses this by giving workers, doctors, and health agencies a unified digital platform for:
- Portable, verified health identities (DigiLocker / Aadhaar-linked onboarding & Google OAuth)
- Digitized prescriptions (LLMWhisperer OCR + structured medication summaries)
- AI-assisted clinical summaries, PDF exports, and symptom-based guidance
- Multilingual UI and medical translation across regional Indian languages
- Geolocation-aware disease hotspot maps and emergency contact/hospital escalation

---

## System Architecture

```mermaid
graph TD
    Client["React Frontend (client/, Port 3000)"] -->|REST API /api/v1/*| Server["Node.js + Express 5 API (server/, Port 5000)"]
    Server -->|Mongoose ODM| MongoDB[("MongoDB")]
    Server -->|POST /translate| Translator["Flask Translation Service (translation_service/, Port 5005)"]
    Translator -->|Cache Hit/Miss| Cache[("translation_cache.json")]
    Translator -->|Fallback| DeepTranslator["GoogleTranslator / MyMemoryTranslator"]
    Server -->|Health Summaries & Q&A| Gemini["Google Gemini API"]
    Server -->|Prescription OCR| LLMWhisperer["LLMWhisperer OCR"]
    Server -->|Identity Verification| DigiLocker["DigiLocker / API Setu"]
    Server -->|Emails & Summaries| SMTP["Nodemailer SMTP"]
    Client -->|Hotspot & Nearby Maps| Maps["Google Maps API"]
    Client -->|Image Uploads| Cloudinary["Cloudinary"]
```

---

## Key Features

### 1. Dual Authentication & Verification
- **Patient Onboarding:** Three-step DigiLocker verification (`/initiate-digilocker`, `/get-digilocker-data`, `/set-password`), credential login, and Google OAuth2 via Passport.js.
- **Doctor Portal:** Verified doctor registration, login, and role-protected endpoints (`/api/v1/doctors/*`, `/api/v1/verify/*`).

### 2. Medical Records, Vitals & OCR Prescriptions
- **OCR Prescription Scanning (`/api/v1/ocr-prescriptions`):** Processes uploaded prescription documents using `llmwhisperer-client`, extracts structured medicines, and aggregates patient medication summaries (`/patient/medication-summary`).
- **Daily Readings & Disease History (`/api/v1/readings`, `/api/v1/history`):** Tracks blood pressure and daily vitals, longitudinal disease history, clinical notes (`/api/v1/notes`), and prescriptions (`/api/v1/prescriptions`).
- **Appointments (`/api/v1/appointments`):** Patients can book appointments with doctors and track appointment status (`BookAppointmentPage`, `PatientAppointmentsPage`, `DoctorDashboard`).

### 3. AI Health Summaries, Reporting & Symptom Tools
- **AI Health Summaries (`/api/v1/summary`):** Generates structured clinical summaries (`Overview`, `Key Medical History`, `Current Status`, `Medication Review`) via Google Gemini, supports interactive Q&A (`/api/v1/summary/query`), and emails summaries directly to patients (`/api/v1/summary/generate-and-email`).
- **PDF Health Reports (`/api/v1/report/generate`):** Generates downloadable PDF summaries via `pdfkit`.
- **Symptom & Disease Prediction:** Frontend workflows (`/disease-prediction`, `/disease-symptom-prediction`) backed by AI/API responses.

### 4. Emergency Escalation & Disease Hotspot Surveillance
- **Emergency Contacts & Alerts (`/api/v1/emergency`, `/api/v1/emergency-contacts`, `/api/v1/emergency-doctors`, `/api/v1/emergency-hospitals`):** Manage emergency contacts and trigger emergency alerts.
- **Hotspot Mapping (`/api/v1/hotspots`, `/api/v1/history/hotspots`, `/hotspot-map`):** Visualizes regional outbreak clusters on Google Maps (`@react-google-maps/api`) using the server-provided Maps API key endpoint (`/api/v1/config/maps`).

### 5. Multilingual Translation Microservice (`translation_service/`)
- Flask API exposing `POST /translate`, `GET /health`, and `GET /` (default port `5005`, Gunicorn-ready for Render).
- Uses an in-memory + disk-persisted `translation_cache.json` protected by a `threading.Lock`, falling back to `deep-translator` (`GoogleTranslator` / `MyMemoryTranslator` with chunking for long texts) and an offline pre-generation script (`generate_translations.py`).

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend (`client/`)** | React 19 (Create React App), React Router v6, Tailwind CSS, React Bootstrap, Framer Motion, Chart.js, Recharts, Three.js, `@react-google-maps/api`, React Joyride, `axios`, `jwt-decode` |
| **Backend (`server/`)** | Node.js, Express 5, MongoDB + Mongoose, Passport.js (`passport-google-oauth20`), `express-session`, `jsonwebtoken`, `bcryptjs`, `@google/generative-ai`, `llmwhisperer-client`, `pdfkit`, `nodemailer`, `xml2js` |
| **Translation (`translation_service/`)** | Python 3, Flask, `flask-cors`, `deep-translator`, `requests`, `gunicorn` |

---

## Directory Structure

```text
SIH/
├── client/                                 # React 19 frontend (Create React App)
│   ├── .env.example
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── common/                     # NavBar, Footer, HotspotMap, DiseaseSymptomPrediction, GuideModal
│       │   ├── doctor/                     # DoctorAuth, DoctorDashboard
│       │   ├── landing/                    # LandingPage
│       │   ├── patient/                    # PatientDashboard, PatientProfile, DiseaseHistory, DailyReadingsPage, EmergencyManagement
│       │   ├── AuthPage.jsx
│       │   ├── PrescriptionUploadPage.jsx
│       │   ├── PrescriptionListPage.jsx
│       │   └── PrescriptionResultPage.jsx
│       ├── context/                        # AuthContext, LangContext, ThemeContext
│       ├── pages/                          # PatientMedicationSummaryPage, BookAppointmentPage, PatientAppointmentsPage
│       └── App.jsx
├── server/                                 # Express 5 REST API
│   ├── .env.example
│   ├── config/                             # db.js, passport.js
│   ├── controllers/                        # Auth, patients, doctors, appointments, readings, OCR, summaries, reports, translation
│   ├── middleware/                         # authMiddleware.js (JWT protection for patients & doctors)
│   ├── models/                             # 15 Mongoose models
│   ├── routes/                             # /api/v1/* Express routers
│   ├── services/                           # aiService, authService, digilockerService, doctorService, emailService, geminiService, notificationService, patientService
│   └── server.js                           # Entrypoint + /api/v1/config/maps + /api/v1/health
├── translation_service/                    # Flask translation microservice
│   ├── app.py                              # /translate, /health, /
│   ├── extract_base_texts.js               # Extracts UI strings from React client
│   ├── generate_translations.py            # Pre-populates translation_cache.json
│   ├── translation_cache.json
│   └── requirements.txt
└── README.md
```

---

## Frontend Pages & Routes (`client/`)

| Route | Component | Purpose |
| --- | --- | --- |
| `/` | `LandingPage` | Public landing page and feature overview |
| `/auth` | `AuthPage` | Patient DigiLocker/credential sign-up, login & Google OAuth |
| `/doctor/auth` | `DoctorAuth` | Doctor login and verified registration |
| `/patient/dashboard` | `PatientDashboard` | Patient overview, vitals, and quick actions |
| `/doctor/dashboard` | `DoctorDashboard` | Doctor schedule, patient lookup, and clinical tools |
| `/patient/:id` | `PatientProfile` | Patient profile and medical summary view |
| `/patient/history` | `DiseaseHistory` | Patient disease history logs |
| `/patient/readings` | `DailyReadingsPage` | Daily health readings tracker |
| `/patient/medication-summary` | `PatientMedicationSummaryPage` | Consolidated medications from OCR prescriptions |
| `/patient/book-appointment` & `/patient/my-appointments` | `BookAppointmentPage` / `PatientAppointmentsPage` | Appointment booking & status tracking |
| `/prescriptions`, `/prescription/process`, `/prescription/result/:id` | `PrescriptionListPage` / `PrescriptionUploadPage` / `PrescriptionResultPage` | OCR prescription upload & parsed results |
| `/disease-prediction`, `/disease-symptom-prediction` | `DiseasePrediction` / `DiseaseSymptomPrediction` | AI-assisted symptom & image screening |
| `/hotspot-map` | `HotspotMap` | Google Maps infectious-disease hotspot visualization |
| `/emergency` | `EmergencyManagement` | Emergency contact management and alerts |

---

## API Reference (`server/` — `/api/v1`)

### System & Config
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/v1/health` | Server health, uptime, and ISO timestamp |
| `GET` | `/api/v1/config/maps` | Returns configured Google Maps API key to client |
| `POST` | `/api/v1/translate` | Proxies translation requests to `PYTHON_TRANSLATE_URL` |

### Authentication & Doctor Verification
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/v1/auth/initiate-digilocker` | Starts DigiLocker verification flow |
| `POST` | `/api/v1/auth/get-digilocker-data` | Fetches verified DigiLocker identity payload |
| `POST` | `/api/v1/auth/set-password` | Completes patient registration with password |
| `POST` | `/api/v1/auth/login` | Patient login (`uid`, `name`, `password`) |
| `GET` | `/api/v1/auth/google` & `/callback` | Google OAuth2 login flow |
| `POST` | `/api/v1/verify/verify-doctor` | Doctor verification check |
| `POST` | `/api/v1/doctors/register`, `/login`, `/verify-doctor` | Doctor registration, login, and verification |
| `GET` | `/api/v1/doctors` | List doctors (excluding password hashes) |

### Patients, Appointments & Readings
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/v1/patients/statistics`, `/analytics/registrations`, `/search`, `/`, `/:id` | Patient directory, search, stats, and registration analytics |
| `POST` | `/api/v1/appointments` | Book an appointment |
| `GET` | `/api/v1/appointments/doctor/:doctorId`, `/patient/:patientId`, `/patient/:patientId/count` | Fetch doctor/patient appointments |
| `PATCH` | `/api/v1/appointments/:appointmentId/status` | Update appointment status |
| `POST`, `GET`, `PUT`, `DELETE` | `/api/v1/readings`, `/readings/patient/:patientId`, `/readings/:id` | Manage daily patient vitals/readings |

### Medical History, Prescriptions, OCR & AI Summaries
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST`, `GET` | `/api/v1/ocr-prescriptions`, `/:id`, `/patient/:patientId`, `/patient/:patientId/count`, `/patient/:patientId/medicines` | Upload/run OCR prescription parsing and aggregate medicines *(Protected)* |
| `POST`, `GET`, `PUT`, `DELETE` | `/api/v1/history`, `/hotspots`, `/patient/:patientId`, `/patient/:patientId/summary`, `/:id` | Disease history CRUD & hotspot aggregation |
| `GET` | `/api/v1/hotspots` | Disease hotspot dataset |
| `GET`, `POST` | `/api/v1/summary/patient/:patientId`, `/generate`, `/query`, `/generate-and-email` | Gemini clinical summary generation, Q&A, and email delivery |
| `POST` | `/api/v1/report/generate` | Generate downloadable PDF report (`pdfkit`) |

### Emergency
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/v1/emergency/alert` | Trigger emergency alert |
| `POST`, `GET`, `PUT`, `DELETE` | `/api/v1/emergency-contacts`, `/patient/:patientId`, `/:id` | Manage patient emergency contacts |

*(Additional routers mounted under `/api/v1/prescriptions`, `/api/v1/notes`, `/api/v1/emergency-doctors`, `/api/v1/emergency-hospitals`.)*

---

## Data Models (`server/models/`)

- **Core Users:** `User.js`, `patientModel.js`, `Doctor.js`
- **Clinical Records:** `appointmentModel.js`, `prescriptionModel.js`, `ocrPrescriptionModel.js`, `diseaseHistoryModel.js`, `dailyReadingModel.js`, `patientNoteModel.js`, `symptomModel.js`
- **Summaries:** `healthSummaryModel.js`, `summaryModel.js`
- **Emergency:** `emergencyContactModel.js`, `emergencyDoctorModel.js`, `emergencyHospitalModel.js`

---

## Environment Variables

### Backend (`server/.env`)
Copy `server/.env.example` to `server/.env`:

| Variable | Purpose |
| --- | --- |
| `PORT` / `NODE_ENV` | Express server port (default `5000`) & environment |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` / `SESSION_SECRET` | JWT signing secret & Express session secret |
| `BASE_URL` / `FRONTEND_URL` | Backend & frontend origins (for OAuth callbacks) |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth2 credentials |
| `GEMINI_API_KEY` | Google Gemini API key for AI summaries & Q&A |
| `GOOGLE_MAPS_API_KEY` | Google Maps API key served via `/api/v1/config/maps` |
| `API_KEY` / `API_SECRET` | DigiLocker / API Setu client credentials |
| `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_USER` / `EMAIL_PASS` | Nodemailer SMTP settings |
| `PYTHON_TRANSLATE_URL` | URL of `translation_service` (e.g. `http://localhost:5005`) |

### Frontend (`client/.env`)
Copy `client/.env.example` to `client/.env`:

| Variable | Purpose |
| --- | --- |
| `REACT_APP_BACKEND_URL_E` | Backend API base URL including `/api/v1` |
| `REACT_APP_BACKEND_WITHOUT_V1` | Backend root URL (without `/api/v1`) |
| `REACT_APP_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for uploads |
| `REACT_APP_CLOUDINARY_UPLOAD_PRESET` | Cloudinary unsigned upload preset |

---

## Setup & Running Locally

### 1. Start the Translation Microservice (`translation_service/`)
```bash
cd translation_service
pip install -r requirements.txt
python app.py
# Listening on http://0.0.0.0:5005 (or PORT env var)
```
*(In production/Render, run with Gunicorn: `gunicorn app:app`.)*

### 2. Configure & Start the Backend (`server/`)
```bash
cd ../server
cp .env.example .env
# Fill in MongoDB, JWT, Gemini, Google OAuth/Maps, DigiLocker, and SMTP keys
npm install
npm start
# Listening on http://localhost:5000
```

### 3. Configure & Start the Frontend (`client/`)
```bash
cd ../client
cp .env.example .env
npm install
npm start
# Opens http://localhost:3000
```
