# 🏠 Trust Management Portal

A modern **full-stack web application** designed to simplify the day-to-day management of trusts, orphanages, old-age homes, and shelter homes.

The portal provides administrators with a secure and centralized system to manage residents, attendance, staff, visitors, reports, and organizational records—all through an intuitive dashboard.

---

## 📌 Project Overview

Managing resident information manually can be time-consuming and prone to errors. The **Trust Management Portal** digitizes the entire workflow by providing a secure platform where administrators can efficiently manage all essential operations in one place.

This project focuses on improving data organization, reducing paperwork, and making administrative tasks faster and more reliable.

---

# ✨ Key Features

### 🔐 Secure Authentication
- JWT-based administrator login
- Protected routes for secure access
- Encrypted password storage using bcrypt

### 📊 Interactive Dashboard
- Real-time overview of important statistics
- Summary cards and visual analytics
- Responsive interface for desktop and mobile devices

### 👥 Member Management
- Add, update, delete, and search residents
- Store personal, medical, emergency, and address details
- Government ID and document management
- QR Code generation
- Printable resident ID cards

### 📅 Attendance Management
- Daily attendance tracking
- Member search and filters
- Attendance history
- Status management

### 👨‍💼 Staff & Visitor Management
- Staff information management
- Visitor records and tracking

### 📑 Reports
- Generate structured reports
- JSON API support
- Ready for PDF, Excel, and CSV exports

### ⚙️ Administration
- Change administrator password
- Create additional admin accounts
- Backup and restore workflow
- Activity logs

### 🌙 User Experience
- Responsive design
- Dark mode support
- Clean and intuitive user interface

---

## 🏗️ System Architecture

```text
                    User
                      │
                      ▼
          ┌────────────────────┐
          │   React Frontend   │
          │  (Tailwind CSS UI) │
          └────────────────────┘
                      │
                 HTTP Requests
                 (Axios Client)
                      │
                      ▼
          ┌────────────────────┐
          │   FastAPI Backend  │
          │ REST API + JWT Auth│
          └────────────────────┘
                      │
             SQLAlchemy ORM
                      │
                      ▼
          ┌────────────────────┐
          │      SQLite        │
          │     Database       │
          └────────────────────┘
```

---

## 📸 Screenshots

### 🔐 Login Page
![Login Page](screenshots/login-page.png)

### 📊 Dashboard
![Dashboard](screenshots/Dashboard.png)

### 👥 Member Management
![Member Management](screenshots/Member-detail.png)

### 📅 Attendance Portal
![Attendance Portal](screenshots/Attendance-portal.png)

### 👨‍💼 Staff Management
![Staff Management](screenshots/Staff-management.png)

### 🚶 Visitor Management
![Visitor Management](screenshots/Visitors.png)

### 📈 Reports
![Reports](screenshots/Report.png)

### ⚙️ Settings
![Settings](screenshots/Settings.png)

---

# 🛠️ Technology Stack

## Frontend
- React.js
- React Router
- Tailwind CSS
- Axios
- Recharts
- Lucide React

## Backend
- FastAPI
- SQLAlchemy
- JWT Authentication
- bcrypt Password Hashing

## Database
- SQLite (Development)
- Compatible with MySQL & PostgreSQL

---

# 📂 Project Structure

```
Trust-Management-Portal
│
├── frontend/          # React Application
├── backend/           # FastAPI REST API
├── database/          # Database & Seed Data
├── assets/            # Images and Resources
└── README.md
```

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/trust-management-portal.git

cd trust-management-portal
```

---

## 2️⃣ Backend Setup

```bash
cd backend

python3 -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

python -m app.db.seed

uvicorn app.main:app --reload
```

Backend API:

```
http://127.0.0.1:8000
```

API Documentation:

```
http://127.0.0.1:8000/docs
```

### Default Administrator

| Username | Password |
|----------|----------|
| admin | admin123 |

---

## 3️⃣ Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend:

```
http://127.0.0.1:5173
```

---

# 🔒 Production Recommendations

Before deploying the application:

- Replace the default `SECRET_KEY`
- Configure a production database (MySQL or PostgreSQL)
- Enable HTTPS
- Configure CORS for the frontend domain
- Use Alembic migrations instead of automatic table creation
- Store uploaded files in secure cloud/object storage

---

# 🎯 Project Highlights

- Full-Stack Web Application
- RESTful API Architecture
- Secure JWT Authentication
- Responsive UI
- Real-Time Dashboard
- QR Code Integration
- Resident ID Card Generation
- Attendance Tracking
- Reports & Analytics
- Scalable Architecture

---

# 🤝 Contributing

Contributions, suggestions, and improvements are always welcome.

Feel free to fork the repository, open an issue, or submit a pull request.

---

# 📄 License

This project is developed for educational and community service purposes.

---
