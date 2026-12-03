# Trust Management Portal (SUKI HOMES TRUST)

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Vite](https://img.shields.io/badge/Vite-Latest-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)

A full-stack administrative web application built for **SUKI HOMES TRUST** to centralize resident management, staff records, staff attendance tracking, visitor logs, operational analytics, and report generation within a unified, JWT-authenticated portal.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Directory Structure](#project-directory-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Application Workflow](#application-workflow)
- [API Documentation](#api-documentation)
- [Database Design](#database-design)
- [Screenshots and Deployment](#screenshots-and-deployment)
- [Usage Instructions](#usage-instructions)
- [Security Considerations](#security-considerations)
- [Future Enhancements](#future-enhancements)
- [Contribution Guidelines](#contribution-guidelines)
- [License](#license)
- [Author and Maintainer](#author-and-maintainer)

---

## Project Overview

Trusts, shelter homes, orphanages, and residential care facilities routinely manage sensitive resident profiles, medical details, daily attendance, staff rosters, and visitor entries across disconnected spreadsheets or paper registers. Manual record keeping increases administrative overhead, slows down audits, and introduces data inconsistencies.

The **Trust Management Portal** digitizes and standardizes these workflows using a decoupled client-server architecture:

- **Backend**: A Python REST API built with **FastAPI**, **Pydantic v2**, and **SQLAlchemy 2.0**, providing structured validation, OAuth2 password authentication with JWT bearer tokens, automated entity code generation (`MEM001`, `STF001`), and multi-format report exports.
- **Frontend**: A responsive **React** Single-Page Application (SPA) styled with **Tailwind CSS**, featuring protected routing, interactive **Recharts** analytics, QR code generation, printable resident ID layouts, and persistent light/dark mode support.

---

## Key Features

### Implemented Capabilities

- **Authentication and Admin Management**
  - OAuth2 password-flow login (`POST /api/auth/login`) issuing HS256 JWT access tokens.
  - Password hashing using `pbkdf2_sha256` via `passlib`.
  - Protected frontend routes (`ProtectedRoute`) and active-account status validation on every API request.
  - Multi-administrator creation and listing (`Administrator` and `Super Admin` roles).

- **Operational Dashboard**
  - Real-time KPI summary cards: Total Members, Present Today, Absent Today, Visitors Today, Staff Count, New Members (last 7 days), and Upcoming Birthdays (current month).
  - Interactive data visualizations using Recharts: 7-day Attendance Summary bar chart, Monthly Admissions bar chart, and Blood Group Distribution pie chart.

- **Member (Resident) Management**
  - Full CRUD operations (`GET`, `POST`, `PUT`, `DELETE`) with search filtering by name, member ID, or Aadhaar number.
  - Sequential `MEM###` identifier auto-generation when no custom ID is provided.
  - Comprehensive intake form covering Personal Details, Government IDs (Aadhaar, PAN), Medical Information (blood group, allergies, medical conditions, disability, medications), Contact & Emergency Details, Full Address, and Trust Information (admission date, room number, guardian, education, occupation, status).
  - Client-side member photo upload preview (stored as a Base64 Data URL), QR code generation (`qrcode.react`) linking to the member's portal URL, and browser print support for resident ID cards.

- **Staff Management and Staff Attendance Portal**
  - Full CRUD operations for staff records (`STF###` auto-generated IDs, position, mobile, email, address, joining date, salary, status).
  - Dedicated Staff Attendance Portal supporting staff search (by name, ID, or position), daily attendance upsert per staff member and date (`Present`, `Absent`, `Leave`, `Hospital`), remarks, and history filtering (`today`, `yesterday`, `weekly`, `monthly`, and `custom` date range via API).

- **Visitor Management**
  - Log visitor entries and exits with mobile number, visit purpose, associated resident `member_id`, timestamps, and remarks.
  - Supports daily filtering (`today=true`) and record deletion.

- **Reports and Data Export**
  - Downloadable reports across seven report types: `attendance`, `members`, `visitors`, `staff`, `blood-group`, `birthday-list`, and `admission` (up to 500 records per request).
  - Export formats supported by the API and UI: **JSON**, **CSV**, **Excel** (`.xls` tabular export), and **PDF** (generated lightweight PDF-1.4 text export).

- **Settings and Audit Trail**
  - In-app password change (`POST /api/settings/change-password`) with current password verification.
  - Automatic server-side `ActivityLog` persistence recording administrative mutations (login, member/staff/attendance/visitor CRUD, password changes, and admin creation).
  - Persistent light and dark theme toggle in the application shell.

> **Implementation Notes**
> - The Settings page exposes **Backup Database** and **Restore Database** actions (`POST /api/settings/backup` and `POST /api/settings/restore`), which currently return operational guidance and a guarded workflow stub rather than automated snapshot/import execution.
> - While the `members` schema includes document path columns (`aadhaar_copy`, `medical_certificate`, `other_documents`) and `backend/app/uploads/` exists, multipart file upload endpoints for supporting documents are not yet wired to the frontend `Documents` input.
> - The `attendance` table stores resident attendance (seeded and aggregated by Dashboard and Reports), whereas the current Attendance Portal UI and `/api/attendance/*` endpoints manage the `staff_attendance` table.

---

## System Architecture

The application follows a layered three-tier architecture separating the presentation layer (React SPA), the application/API layer (FastAPI), and the persistence layer (SQLAlchemy ORM).

```mermaid
flowchart LR
    User["Administrator Browser"] -->|HTTPS / HTTP| Frontend["React SPA (Vite + Tailwind CSS)"]
    Frontend -->|"Axios + Bearer JWT (/api/*)"| API["FastAPI Application (Uvicorn ASGI)"]

    subgraph Backend["Backend Services (backend/app)"]
        API --> Auth["Auth & JWT Dependency (deps.py / security.py)"]
        Auth --> Routers["API Routers (auth, dashboard, members, attendance, staff, visitors, reports, settings)"]
        Routers --> Schemas["Pydantic v2 Schemas (common.py)"]
        Routers --> Services["ID Generator & Export Builders (ids.py / reports.py)"]
        Routers --> ORM["SQLAlchemy 2.0 Session & Models"]
    end

    ORM --> DB[("SQLite (Dev) / PostgreSQL or MySQL (Prod)")]
```

### Component Interaction

1. **Frontend (`frontend/`)**: Built with React and Vite. `src/api/client.js` configures an Axios instance pointing to `VITE_API_URL` (falling back to `http://127.0.0.1:8000/api` in development and `/api` in production) and attaches `Authorization: Bearer <token>` from `localStorage` to every request.
2. **Backend (`backend/`)**: `app/main.py` initializes database metadata on startup, configures CORS via `BACKEND_CORS_ORIGINS` and `cors_origin_regex` (allowing `*.vercel.app` origins by default), and mounts all domain routers under `/api`.
3. **Database (`backend/app/db/`)**: `session.py` manages the SQLAlchemy engine and per-request `SessionLocal` dependency. SQLite runs with `check_same_thread=False` in local development; any SQLAlchemy-compatible PostgreSQL or MySQL URI can be supplied via `DATABASE_URL`.

---

## Technology Stack

### Frontend

| Technology | Purpose | Reference |
| :--- | :--- | :--- |
| React | Component-based UI framework | `frontend/package.json` |
| React Router DOM | Client-side routing and protected routes | `frontend/src/main.jsx` |
| Tailwind CSS | Utility-first styling with class-based dark mode | `frontend/tailwind.config.js` |
| Axios | HTTP client with JWT request interceptor | `frontend/src/api/client.js` |
| Recharts | Dashboard bar and pie charts | `frontend/src/pages/Dashboard.jsx` |
| Lucide React | Iconography across navigation and forms | `frontend/src/components/Layout.jsx` |
| qrcode.react | QR code canvas rendering for member records | `frontend/src/pages/Members.jsx` |
| Vite | Frontend development server and bundler | `frontend/vite.config.js` |

### Backend

| Technology | Purpose | Reference |
| :--- | :--- | :--- |
| FastAPI (`>=0.115.6`) | Asynchronous REST API framework and OpenAPI docs | `backend/requirements.txt` |
| Uvicorn (`>=0.34.0`) | ASGI server | `backend/requirements.txt` |
| SQLAlchemy (`>=2.0.36`) | ORM and database session management | `backend/app/db/session.py` |
| Pydantic (`>=2.10.4`) & `pydantic-settings` | Request/response validation and `.env` configuration | `backend/app/schemas/common.py` |
| python-jose (`>=3.3.0`) | HS256 JWT token generation and verification | `backend/app/core/security.py` |
| passlib (`>=1.7.4`) | Password hashing (`pbkdf2_sha256`) | `backend/app/core/security.py` |
| python-multipart (`>=0.0.20`) | OAuth2 `application/x-www-form-urlencoded` login parsing | `backend/app/api/auth.py` |
| Alembic (`>=1.14.0`) | Production database migration support | `backend/migrations/README.md` |

### Database and Deployment Tooling

| Technology | Purpose | Reference |
| :--- | :--- | :--- |
| SQLite | Default local development database (`trust_portal.db`) | `backend/.env.example` |
| Docker | Container definitions for backend (`python:3.11-slim`) and frontend (`node:20-alpine`) | `backend/Dockerfile`, `frontend/Dockerfile` |
| Vercel | SPA rewrite configuration for frontend hosting | `frontend/vercel.json` |
| Inno Setup & PowerShell | Optional Windows desktop installer and prerequisite checker | `installer/` |

---

## Project Directory Structure

```text
Trust-Management-Portal/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── attendance.py       # Staff attendance search, upsert, filter, and delete endpoints
│   │   │   ├── auth.py             # Login, current admin profile, and admin user management
│   │   │   ├── dashboard.py        # Aggregated KPI statistics and chart datasets
│   │   │   ├── deps.py             # OAuth2 bearer token decoding and active admin dependency
│   │   │   ├── members.py          # Member CRUD and search endpoints
│   │   │   ├── reports.py          # Report serialization and JSON/CSV/Excel/PDF exports
│   │   │   ├── settings.py         # Password update and database backup/restore stubs
│   │   │   ├── staff.py            # Staff CRUD endpoints
│   │   │   └── visitors.py         # Visitor entry/exit CRUD endpoints
│   │   ├── core/
│   │   │   ├── config.py           # Pydantic BaseSettings configuration loader
│   │   │   └── security.py         # pbkdf2_sha256 hashing and JWT helper functions
│   │   ├── db/
│   │   │   ├── seed.py             # Initial admin, member, attendance, staff, and visitor seed script
│   │   │   └── session.py          # SQLAlchemy engine, Base, and get_db dependency
│   │   ├── models/
│   │   │   └── entities.py         # ORM models (Admin, Member, Attendance, Staff, StaffAttendance, Visitor, ActivityLog)
│   │   ├── schemas/
│   │   │   └── common.py           # Pydantic v2 request/response schemas
│   │   ├── services/
│   │   │   └── ids.py              # Sequential code generator (MEM001, STF001)
│   │   ├── uploads/                # Reserved local directory for file uploads
│   │   └── main.py                 # FastAPI application entrypoint, CORS, and router registration
│   ├── migrations/
│   │   └── README.md               # Alembic initialization instructions for production
│   ├── .env.example                # Environment variable template
│   ├── Dockerfile                  # Backend container image definition
│   └── requirements.txt            # Python dependencies
├── frontend/
│   ├── public/
│   │   └── assets/                 # SUKI Homes Trust logo assets
│   ├── src/
│   │   ├── api/
│   │   │   └── client.js           # Configured Axios client and auth token interceptor
│   │   ├── components/
│   │   │   ├── Layout.jsx          # Responsive sidebar, top bar, dark mode toggle, logout
│   │   │   ├── ProtectedRoute.jsx  # Authenticated route guard
│   │   │   └── ui.jsx              # Shared UI primitives (PageHeader, Card, Field, Button)
│   │   ├── context/
│   │   │   └── AuthContext.jsx     # Auth state provider (login, logout, /auth/me verification)
│   │   ├── pages/
│   │   │   ├── Attendance.jsx      # Staff Attendance Portal page
│   │   │   ├── Dashboard.jsx       # KPI summary and Recharts analytics page
│   │   │   ├── Login.jsx           # Administrator login page
│   │   │   ├── Members.jsx         # Member CRUD, photo preview, QR code, and ID print page
│   │   │   ├── Reports.jsx         # Report type & export format downloader page
│   │   │   ├── Settings.jsx        # Password change, admin creation, and DB workflow page
│   │   │   ├── Staff.jsx           # Staff directory management page
│   │   │   └── Visitors.jsx        # Visitor register page
│   │   ├── styles/
│   │   │   └── index.css           # Tailwind directives and print utility styles
│   │   └── main.jsx                # React DOM mount and route definitions
│   ├── Dockerfile                  # Frontend container image definition
│   ├── index.html                  # HTML entry point
│   ├── package.json                # Node dependencies and npm scripts
│   ├── tailwind.config.js          # Tailwind theme and dark mode configuration
│   ├── vercel.json                 # Vercel SPA rewrite rules
│   └── vite.config.js              # Vite configuration (port 5173)
├── installer/
│   ├── README_INSTALLER.md         # Build instructions for Inno Setup Windows installer
│   ├── TrustPortalInstaller.iss    # Inno Setup script
│   └── install_prereqs.ps1         # PowerShell Python/Node.js winget prerequisite checker
├── screenshots/                    # UI screenshots for documentation
├── start.bat                       # Windows one-click development launcher
├── start.sh                        # macOS/Linux one-click development launcher
└── README.md
```

---

## Installation and Setup

### Prerequisites

- **Python**: `3.11+` (container builds use `python:3.11-slim`)
- **Node.js**: `20+` and `npm` (container builds use `node:20-alpine`)
- **Git**: For cloning the repository

### 1. Clone the Repository

```bash
git clone https://github.com/sriramprasath1209/trust-management-portal.git
cd trust-management-portal
```

### 2. Backend Setup

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python -m app.db.seed
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

### Alternative: Quick Start Scripts

Root-level launcher scripts automate virtual environment creation, dependency installation, database seeding, and starting both servers:

- **macOS / Linux**:
  ```bash
  chmod +x start.sh
  ./start.sh
  ```
  Logs are written to `logs/backend.log` and `logs/frontend.log`.

- **Windows**:
  ```bat
  start.bat
  ```

### Alternative: Docker Builds

Individual `Dockerfile` definitions are included in `backend/` and `frontend/`:

```bash
# Build and run backend (seeds database during image build)
docker build -t trust-portal-backend ./backend
docker run -d -p 8000:8000 --env-file ./backend/.env trust-portal-backend

# Build and run frontend
docker build -t trust-portal-frontend ./frontend
docker run -d -p 5173:5173 trust-portal-frontend
```

### Alternative: Windows Desktop Installer

See [installer/README_INSTALLER.md](installer/README_INSTALLER.md) for instructions on compiling `installer/TrustPortalInstaller.iss` with Inno Setup 6 (`ISCC.exe`) and using `installer/install_prereqs.ps1` to verify Python and Node.js prerequisites via `winget`.

---

## Environment Configuration

### Backend (`backend/.env`)

Copy `backend/.env.example` to `backend/.env` and update values for your environment:

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `APP_NAME` | `Trust Management Portal` (`.env.example`) / `SUKI HOMES TRUST` (`config.py`) | Application title displayed in FastAPI OpenAPI docs and `/api/health` |
| `DATABASE_URL` | `sqlite:///./trust_portal.db` | SQLAlchemy connection string (SQLite for dev; PostgreSQL/MySQL URI for prod) |
| `SECRET_KEY` | `change-this-secret-in-production` | Cryptographic secret used to sign HS256 JWT tokens |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `480` | JWT expiration duration in minutes (8 hours by default) |
| `BACKEND_CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma-separated list of allowed frontend origins |
| `CORS_ORIGIN_REGEX` | `https://.*\.vercel\.app` | Regex pattern for allowed preview/production origins (`Settings.cors_origin_regex` in `config.py`; `.env.example` lists `BACKEND_CORS_ORIGIN_REGEX`) |

### Frontend (`frontend/.env`)

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `VITE_API_URL` | Unset (dev: `http://127.0.0.1:8000/api`, prod: `/api`) | Base URL for Axios API requests (e.g., `https://your-backend.onrender.com/api`) |

---

## Running the Application

Start the backend and frontend servers in separate terminals (or use `start.sh` / `start.bat`):

**Terminal 1 — Backend API**
```bash
cd backend
source .venv/bin/activate
uvicorn app.main:app --reload
```

**Terminal 2 — Frontend Dev Server**
```bash
cd frontend
npm run dev
```

| Service | Local URL |
| :--- | :--- |
| Frontend Application | `http://127.0.0.1:5173` |
| Backend REST API | `http://127.0.0.1:8000` |
| Interactive Swagger Docs | `http://127.0.0.1:8000/docs` |
| Health Check Endpoint | `http://127.0.0.1:8000/api/health` |

### Default Seeded Credentials

Running `python -m app.db.seed` creates or resets the default administrator account and populates sample member, attendance, staff, and visitor records (`MEM001`, `MEM002`, `STF001`, `STF002`):

| Username | Password | Role | Status |
| :--- | :--- | :--- | :--- |
| `admin` | `admin123` | `Super Admin` | `Active` |

> **Note**: Change the default administrator password immediately after first login in any shared or deployed environment.

---

## Application Workflow

The following sequence diagram illustrates the end-to-end authentication, request validation, and audit logging flow across the portal:

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant UI as React Frontend
    participant API as FastAPI Backend
    participant Auth as JWT & Security Layer
    participant DB as SQLAlchemy Database

    Admin->>UI: Submit username & password (/login)
    UI->>API: POST /api/auth/login (form-urlencoded)
    API->>DB: Query Admin by username
    API->>Auth: Verify pbkdf2_sha256 password hash
    Auth-->>API: Valid (status == Active)
    API->>DB: Update last_login & insert ActivityLog
    API-->>UI: 200 OK { access_token, token_type, admin }
    UI->>UI: Store token & admin in localStorage

    Admin->>UI: Navigate to protected module (e.g. Members / Attendance)
    UI->>API: HTTP Request + Authorization: Bearer <token>
    API->>Auth: Decode JWT & validate active Admin
    Auth-->>API: Authenticated Admin object
    API->>DB: Execute domain query / mutation + insert ActivityLog
    DB-->>API: Persisted records
    API-->>UI: JSON response or downloadable report blob
```

---

## API Documentation

All endpoints under `/api` (except `GET /api/health` and `POST /api/auth/login`) require an `Authorization: Bearer <access_token>` header. Interactive OpenAPI documentation is available at `/docs` when the backend is running.

### Health & Authentication

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | No | Service health check returning `status` and `app` name |
| `POST` | `/api/auth/login` | No | OAuth2 form login (`username`, `password`); returns `Token` (`access_token`, `token_type`, `admin`) |
| `GET` | `/api/auth/me` | Yes | Returns the currently authenticated administrator (`AdminRead`) |
| `GET` | `/api/auth/admins` | Yes | Lists all administrator accounts ordered by creation date |
| `POST` | `/api/auth/admins` | Yes | Creates a new administrator (`username`, `password`, `role`, `status`) |

#### Example Authentication Request & Response

```bash
curl -X POST "http://127.0.0.1:8000/api/auth/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=admin123"
```

```json
{
  "access_token": "<jwt_token>",
  "token_type": "bearer",
  "admin": {
    "username": "admin",
    "role": "Super Admin",
    "status": "Active",
    "id": 1,
    "last_login": "2026-01-01T09:00:00Z",
    "created_at": "2026-01-01T08:00:00Z"
  }
}
```

### Dashboard

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/dashboard/stats` | Yes | Returns `DashboardStats`: member/staff/visitor/attendance counts, 7-day attendance breakdown, monthly admissions, and blood group distribution |

### Members

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/members` | Yes | Lists members with optional `q` (name/ID/Aadhaar search), `limit` (default `100`, max `500`), and `offset` |
| `GET` | `/api/members/{member_id}` | Yes | Retrieves a single member by `member_id` (e.g., `MEM001`) |
| `POST` | `/api/members` | Yes | Creates a member; auto-generates `MEM###` if `member_id` is omitted |
| `PUT` | `/api/members/{member_id}` | Yes | Updates an existing member record |
| `DELETE` | `/api/members/{member_id}` | Yes | Deletes a member record and cascades associated attendance records |

### Staff & Staff Attendance

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/staff` | Yes | Lists all staff members |
| `POST` | `/api/staff` | Yes | Creates a staff member; auto-generates `STF###` if `staff_id` is omitted |
| `PUT` | `/api/staff/{staff_id}` | Yes | Updates a staff member by `staff_id` |
| `DELETE` | `/api/staff/{staff_id}` | Yes | Deletes a staff member and cascades associated attendance records |
| `GET` | `/api/attendance/search-staff` | Yes | Searches staff by `q` (name, `staff_id`, or `position`; max 10 matches) |
| `GET` | `/api/attendance/staff` (`GET /api/attendance`) | Yes | Lists staff attendance filtered by `q`, `filter` (`today`, `yesterday`, `weekly`, `monthly`, `custom`), `start_date`, and `end_date` |
| `POST` | `/api/attendance/staff` (`POST /api/attendance`) | Yes | Creates or updates a staff attendance entry for a given `staff_id` and `date` |
| `PUT` | `/api/attendance/staff/{attendance_id}` (`PUT /api/attendance/{attendance_id}`) | Yes | Updates a staff attendance record by integer `attendance_id` |
| `DELETE` | `/api/attendance/staff/{attendance_id}` (`DELETE /api/attendance/{attendance_id}`) | Yes | Deletes a staff attendance record by integer `attendance_id` |

### Visitors

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/visitors` | Yes | Lists visitor entries ordered by `entry_time` descending; supports `?today=true` |
| `POST` | `/api/visitors` | Yes | Logs a new visitor entry (`visitor_name`, `phone`, `purpose`, `member_id`, `entry_time`, `exit_time`, `remarks`) |
| `PUT` | `/api/visitors/{visitor_id}` | Yes | Updates an existing visitor record (`exclude_none=True`) |
| `DELETE` | `/api/visitors/{visitor_id}` | Yes | Deletes a visitor record by `visitor_id` |

### Reports & Settings

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/reports/{report_type}` | Yes | Exports `attendance`, `members`, `visitors`, `staff`, `blood-group`, `birthday-list`, or `admission` via `?export=json\|csv\|excel\|pdf` |
| `POST` | `/api/settings/change-password` | Yes | Verifies `current_password` and updates the authenticated admin's password |
| `POST` | `/api/settings/backup` | Yes | Returns development SQLite backup guidance message |
| `POST` | `/api/settings/restore` | Yes | Returns guarded production restore workflow notice (stub) |

---

## Database Design

The data layer is defined in `backend/app/models/entities.py` using SQLAlchemy 2.0 declarative mappings.

```mermaid
erDiagram
    ADMINS {
        int id PK
        string username UK
        string password_hash
        string role
        string status
        datetime last_login
        datetime created_at
        datetime updated_at
    }

    MEMBERS {
        int id PK
        string member_id UK
        string name
        date dob
        string gender
        int age
        string aadhaar_no
        string pan_no
        string blood_group
        string phone
        string emergency_name
        string emergency_phone
        string room_number
        date admission_date
        string current_status
    }

    ATTENDANCE {
        int id PK
        string member_id FK
        date date
        string time
        string status
        text remarks
        datetime created_at
    }

    STAFF {
        int id PK
        string staff_id UK
        string name
        string position
        string phone
        string email
        text address
        date joining_date
        float salary
        string attendance
    }

    STAFF_ATTENDANCE {
        int id PK
        string staff_id FK
        date date
        string time
        string status
        text remarks
        datetime created_at
    }

    VISITORS {
        int id PK
        string visitor_name
        string phone
        string purpose
        string member_id
        datetime entry_time
        datetime exit_time
        text remarks
    }

    ACTIVITY_LOGS {
        int id PK
        string admin_username
        string action
        string entity
        datetime created_at
    }

    MEMBERS ||--o{ ATTENDANCE : "has records"
    STAFF ||--o{ STAFF_ATTENDANCE : "has records"
    MEMBERS ||--o{ VISITORS : "referenced by member_id"
    ADMINS ||--o{ ACTIVITY_LOGS : "audited by username"
```

### Schema & Migration Notes

- **Development**: `Base.metadata.create_all(bind=engine)` in `backend/app/main.py` automatically initializes tables on startup.
- **Production**: `alembic` is included in `backend/requirements.txt`, and `backend/migrations/README.md` documents initializing Alembic against `app.db.session.Base.metadata` for controlled schema migrations.

---

## Screenshots and Deployment

### Live Deployment (Placeholders)

- **Frontend (Vercel)**: `https://your-vercel-deployment-url.vercel.app`
- **Backend API (Render)**: `https://your-render-service-url.onrender.com`
- **API Swagger Docs**: `https://your-render-service-url.onrender.com/docs`

### Application Screenshots

#### Login Page
![Login Page](screenshots/login-page.png)

#### Dashboard
![Dashboard](screenshots/Dashboard.png)

#### Member Management
![Member Management](screenshots/Member-detail.png)

#### Staff Attendance Portal
![Attendance Portal](screenshots/Attendance-portal.png)

#### Staff Management
![Staff Management](screenshots/Staff-management.png)

#### Visitor Management
![Visitor Management](screenshots/Visitors.png)

#### Reports
![Reports](screenshots/Report.png)

#### Settings
![Settings](screenshots/Settings.png)

---

## Usage Instructions

1. **Authenticate**: Open the portal at `http://127.0.0.1:5173` and sign in using the seeded administrator credentials (or an admin account created in Settings).
2. **Monitor Operations**: Review daily metrics, weekly attendance trends, monthly admissions, and blood group breakdowns on the **Dashboard**.
3. **Manage Residents**: Open **Member Details** to register new residents, search existing profiles, update medical or emergency information, preview photos, generate resident QR codes, or print ID cards.
4. **Manage Staff & Attendance**: Add staff profiles under **Staff Management**, then use the **Attendance Portal** to search staff, mark daily attendance status (`Present`, `Absent`, `Leave`, `Hospital`), and review historical logs by time filter.
5. **Track Visitors**: Record visitor check-ins, check-outs, visit purpose, and linked `member_id` under **Visitors**.
6. **Export Reports**: Navigate to **Reports**, choose a dataset (`attendance`, `members`, `visitors`, `staff`, `blood-group`, `birthday-list`, or `admission`) and export format (`json`, `csv`, `excel`, or `pdf`), and click **Generate** to download the file.
7. **Administer Portal Access**: Use **Settings** to change your password or provision additional administrator accounts.

---

## Security Considerations

### Implemented Controls

- Passwords are never stored in plaintext; all credentials are hashed with `pbkdf2_sha256` (`passlib.context.CryptContext`).
- All domain routes enforce JWT verification via `get_current_admin`, checking both token signature/expiration and `Admin.status == "Active"`.
- CORS policies restrict origins to configured `BACKEND_CORS_ORIGINS` and `cors_origin_regex`.
- Administrative actions are logged to the `activity_logs` table with `admin_username`, `action`, `entity`, and UTC timestamp.

### Production Hardening Checklist

Before deploying to a production environment:

1. **Replace `SECRET_KEY`**: Generate a high-entropy secret key and store it securely in environment variables rather than using the default value.
2. **Rotate Default Credentials**: Change the seeded `admin` / `admin123` password immediately.
3. **Use a Production Database**: Replace SQLite (`sqlite:///./trust_portal.db`) with PostgreSQL or MySQL and manage schema changes with Alembic migrations instead of relying solely on `create_all`.
4. **Enforce HTTPS & Strict CORS**: Terminate TLS at the reverse proxy/platform edge and restrict `BACKEND_CORS_ORIGINS` and `CORS_ORIGIN_REGEX` to your exact frontend domain(s).
5. **Add Role-Based Authorization (RBAC)**: Currently, any active authenticated admin can create new admins or perform destructive deletes; restrict privileged operations to `Super Admin` before multi-user rollout.
6. **Externalize File Storage**: Move resident photos and identity/medical documents from Base64 strings or local disk into secured object storage with upload size and MIME-type validation.

---

## Future Enhancements

The following enhancements are planned or partially scaffolded in the codebase:

- **Document Upload Pipeline**: Wire the frontend `Documents` input (`Members.jsx`) to multipart FastAPI upload endpoints writing to secured storage (`backend/app/uploads/` or cloud object storage).
- **Resident Attendance UI**: Expose dedicated CRUD endpoints and UI views for resident `Attendance` alongside the existing `StaffAttendance` portal.
- **Automated Backup & Restore**: Replace the stubbed `/api/settings/backup` and `/api/settings/restore` endpoints with authenticated snapshot generation and validated restore workflows.
- **Activity Log Viewer**: Add a frontend audit log viewer querying the `activity_logs` table.
- **Dedicated Report Queries**: Add server-side filtering and specialized grouping for `blood-group`, `birthday-list`, and `admission` reports, along with formatted multi-page PDF layouts.
- **Automated Test Suite**: Add `pytest` backend integration tests and frontend component/E2E tests.

---

## Contribution Guidelines

Contributions, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a descriptive feature or fix branch (`git checkout -b feat/your-feature-name`).
3. Ensure your changes do not commit `.env` files, virtual environments, or local `.db` files.
4. Test both the backend (`uvicorn app.main:app --reload`) and frontend (`npm run dev` / `npm run build`) locally.
5. Open a pull request clearly describing the problem solved, changes made, and verification steps.

---

## License

This project is developed for **educational and community service purposes** (SUKI HOMES TRUST). Note that no standalone `LICENSE` file is currently included in this repository; please contact the maintainer before commercial redistribution.

---

## Author and Maintainer

**Sriramprasath R**
- GitHub: [@sriramprasath1209](https://github.com/sriramprasath1209)
- Email: [sriramprasath1209@gmail.com](mailto:sriramprasath1209@gmail.com)
- Repository: [github.com/sriramprasath1209/trust-management-portal](https://github.com/sriramprasath1209/trust-management-portal)
