# 🏥 Hospital Management System — Healthcare Operations & Patient Records Platform

## Layered FastAPI Backend Architecture for Patient, Doctor & Appointment Management

A structured Hospital Management System built with Python and FastAPI that streamlines patient registration, doctor scheduling, appointment booking, and medical record management using a clean N-tier layered architecture (`models/`, `repositories/`, `services/`, `data/`).

The system combines:

- Modular REST API backend developed using Python and FastAPI (`main.py`)
- Clean Layered Architecture separating domain models, data persistence, and healthcare business logic (`models/`, `repositories/`, `services/`)
- Structured healthcare data storage & validation (`data/`, Pydantic schemas)

---

# 📌 Project Overview

Hospital and clinic administrative workflows often become inefficient due to:

- Fragmented patient registration, doctor availability, and appointment records
- Scheduling conflicts and manual tracking of clinical visits
- Tightly coupled backend code where database logic mixes with API routes
- Difficulty maintaining data consistency and auditability across healthcare records

This system solves hospital operations management by organizing patient, doctor, and appointment workflows into a clean, scalable FastAPI backend.

The management operations are powered by:

- FastAPI REST API endpoints (`main.py`)
- Healthcare business logic & scheduling rules (`services/`)
- Clean data access & persistence layer (`repositories/` & `data/`)
- Strict Pydantic domain models (`models/`)

---

# 🎯 Project Objectives

The objectives of this system are:

- Digitize and streamline patient registration, doctor profiles, and appointment scheduling
- Implement a clean, maintainable Layered Architecture (`API` $\rightarrow$ `Services` $\rightarrow$ `Repositories` $\rightarrow$ `Models`)
- Prevent scheduling overlaps and enforce data validation rules
- Separate storage operations cleanly inside `repositories/` for easy database migration
- Deliver a reliable, well-documented REST API with interactive Swagger/OpenAPI docs

---

# 🧠 System & Backend Architecture

## Layered Architecture Pattern

### FastAPI + Repository & Service Layer Separation

The system uses a structured `models` / `repositories` / `services` / `data` architecture because:

- Isolates HTTP request handling (`main.py`) from hospital business rules (`services/`)
- Abstracts all data read/write operations inside `repositories/` and `data/`
- Enforces strict schema validation across patient, doctor, and appointment payloads via `models/`
- Simplifies unit testing, feature expansion, and future database upgrades (e.g., PostgreSQL / SQLite)

---

# 🔍 Core Healthcare Modules & Features

The platform manages hospital workflows across dedicated domain layers.

## Patient & Doctor Management

Includes:

- Patient registration, profile updates, and medical ID tracking
- Doctor directory with specialization, department, and availability details
- Structured lookup by patient ID, doctor ID, or medical department

---

## Appointment Scheduling & Records

Hospital visits are coordinated through validated service rules:

- Appointment booking, rescheduling, and cancellation workflows
- Doctor availability and conflict prevention checks
- Visit status tracking (Scheduled, Completed, Cancelled) and clinical notes

---

## Data Validation & Integrity

The backend maintains reliable healthcare records by:

- Validating all incoming requests and outgoing responses via Pydantic (`models/`)
- Centralizing persistence operations inside `repositories/` and `data/`
- Returning clear HTTP status codes and structured error messages for invalid operations

---

# 🏗 System Architecture

```text
Client / Frontend Application
 ↓
FastAPI REST API Endpoints (main.py)
 ↓
Healthcare Business Logic Layer (services/)
 ↓
Data Access & Repository Layer (repositories/)
 ↓
Structured Data Store (data/) & Validated Domain Models (models/)
 ↓
Patient, Doctor & Appointment Management Output
```

---

# 🖥 API & Interactive Documentation

The backend exposes interactive API documentation out of the box via FastAPI:

## Swagger UI & ReDoc

Users and developers can test every hospital endpoint directly in the browser without writing manual HTTP scripts:

- Interactive Swagger UI at `/docs`
- Structured ReDoc documentation at `/redoc`
- Full CRUD operations for Patients, Doctors, and Appointments

---

# ✨ System Features

## Core Healthcare Endpoints

The system supports:

- Patient onboarding & record retrieval
- Doctor profile & specialization management
- Appointment scheduling, updates & status tracking
- Department and schedule filtering

---

## Request Processing Flow

The application:

1. Receives HTTP request in FastAPI (`main.py`)
2. Validates payload structure against Pydantic schemas (`models/`)
3. Executes scheduling and hospital business rules (`services/`)
4. Reads or updates records through the repository layer (`repositories/` $\rightarrow$ `data/`)
5. Returns structured JSON responses to the client

---

## Output

The application delivers:

- Validated JSON records for patients, doctors, and appointments
- Clear confirmation and conflict-handling responses
- Interactive OpenAPI schema documentation

---

# 🛠 Technology Stack

## Programming

- Python

## Backend & API

- FastAPI (`main.py`)
- Uvicorn
- Pydantic (`models/`)

## Architecture & Persistence

- Layered Architecture (`services/`, `repositories/`, `models/`)
- Structured File/JSON Data Store (`data/`)

## Development Tools

- Visual Studio Code
- Git

---

# 📂 Project Structure

```text
Hospital-Management-System/
│
├── data/
│     Structured storage for patient, doctor & appointment records
│
├── models/
│     Pydantic schemas & healthcare domain data models
│
├── repositories/
│     Data access & persistence layer (CRUD operations)
│
├── services/
│     Core hospital business logic, scheduling & validation rules
│
├── main.py
│     FastAPI application entry point & REST API routes
│
├── .gitignore
│     Git ignore rules
│
└── README.md
```

---

# ⚙ Installation

## 1. Install dependencies

```bash
pip install fastapi uvicorn pydantic
```

*(Or run `pip install -r requirements.txt` if a requirements file is present in your local setup.)*

---

# ▶ Run Application

## Start the FastAPI server

```bash
uvicorn main:app --reload
```

Open your browser and navigate to:

- **API Root:** `http://127.0.0.1:8000`
- **Interactive Swagger UI:** `http://127.0.0.1:8000/docs`

---

# 🔄 System Workflow

```text
Incoming Hospital Request
        ↓
FastAPI Route Handler (main.py)
        ↓
Pydantic Model Validation (models/)
        ↓
Healthcare Service Rules (services/)
        ↓
Repository Persistence (repositories/ → data/)
        ↓
Validated JSON API Response
```

---

# 📊 System Evaluation

The Hospital Management System is evaluated using:

## Architectural Cleanliness

Verifies strict separation of concerns across API routes, services, repositories, and models.

---

## Data & Schema Integrity

Ensures 100% Pydantic validation across patient, doctor, and appointment records.

---

## API Response Latency

Measures fast CRUD turnaround times across FastAPI endpoints.

---

# 🌐 Repository Visibility

This is a **Public Repository**.

The source code, layered FastAPI backend (`models/`, `repositories/`, `services/`), and data structures are open for portfolio review and demonstration.

---

# 🚀 Future Improvements

Future upgrades:

- Interactive Streamlit hospital admin & receptionist dashboard
- PostgreSQL / SQLAlchemy database integration
- Role-based authentication (Admin, Doctor, Receptionist, Patient)
- Automated patient appointment reminders via email/SMS
- Billing, prescription, and lab report modules
- Cloud deployment with Docker

---

# 👨‍💻 Developed By

 FastAPI + Layered Architecture Hospital Management System Built ❤️ by <a href="https://github.com/IleeshaUdari"><strong>M.G.Ileesha Udari Sasmitha</strong></a>
````[cite: 16]
