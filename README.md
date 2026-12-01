# AI Career Guidance System (AURA v1)

![Node.js](https://img.shields.io/badge/Node.js-Express%204.19-339933?logo=node.js&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite3-003B57?logo=sqlite&logoColor=white)
![Offline Ready](https://img.shields.io/badge/Mode-100%25%20Offline%20Portable-blue)
![Port](https://img.shields.io/badge/Port-3005-orange)

An offline-first career navigation and placement matching platform built with **Node.js**, **Express**, and **SQLite**. Designed to guide learners from **10th Standard through PhD**, it pairs an A–Z academic course catalog with a weighted career matching engine and a searchable job directory.

---

## Core Capabilities

- **Tri-Factor Placement Matcher (`POST /api/guidance`)**  
  Evaluates candidate profiles across three weighted dimensions alongside academic qualification hierarchy (`10th` → `12th` / `Diploma` → `UG` → `PG` → `PhD`), stream alignment bonuses/penalties, and percentage/CGPA bonuses:
  - **ATS Resume & Skill Match (30%)**
  - **Practical Projects / GitHub Evidence (35%)**
  - **Technical Assessment Score (35%)**
- **A–Z Course Explorer & Heuristic Generator**  
  Browse courses filtered by stage, search keyword, or starting letter (`GET /api/courses`), add custom courses (`POST /api/courses`), or auto-generate structured course pathways—complete with duration, target careers, skills, and subjects—via `POST /api/courses/generate`.
- **Procedural 1,020+ Company Vacancy Directory**  
  Generates and serves paginated corporate listings (`GET /api/companies`) filterable by company name, required skills, industry sector, and minimum education level.
- **Persistent Application Tracking**  
  Candidates can submit applications (`POST /api/apply`) and review submitted records (`GET /api/applications`) stored directly in `careers.db`.
- **Portable Windows Bundle**  
  Includes an embedded `node.exe` runtime and launcher scripts so the app runs without pre-installing Node.js or external databases.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Server** | Node.js, Express (`^4.19.2`), CORS (`^2.8.5`) |
| **Database** | SQLite (`sqlite3 ^5.1.7`) with auto-seeding from `public/data.js` |
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (`public/`) |
| **Verification** | Node test scripts (`verify-backend.js`, `verify-app.js`, `verify-architect.js`) |

---

## Project Layout

```text
ai-career-guidance/
├── public/
│   ├── index.html          # Single-page dashboard, AI Matcher, Course Explorer & Job Directory
│   ├── app.js              # Client-side state, API integration, and rendering
│   ├── data.js             # Seed catalog for coursesCatalog and careersData
│   └── styles.css          # Application styling
├── server.js               # Express server, REST APIs, and procedural company generator
├── database.js             # SQLite schema setup (applications, courses, careers_meta) & seeder
├── careers.db              # Local SQLite database file
├── verify-backend.js       # Backend API verification script
├── LAUNCH.bat              # Portable launcher (auto-detects embedded or system Node.js)
├── run.bat                 # Wrapper invoking LAUNCH.bat
├── RUN_ON_ANY_PC.bat       # Standalone Windows launcher
└── package.json            # Dependencies and npm scripts
```

---

## Environment & Configuration

No `.env` file or external API keys are required. Everything runs locally on port `3005` by default:

- `PORT` *(optional)* — Defaults to `3005` in `server.js` (explicitly set to `3005` in `LAUNCH.bat`).

---

## Getting Started

### Option 1: One-Click Portable Launch (Windows)

Double-click **`LAUNCH.bat`** (or **`run.bat`**). It resolves `node.exe` locally, starts the server on `http://127.0.0.1:3005`, and opens your browser automatically.

### Option 2: Standard Node.js CLI

```bash
npm install
npm start
```

Open **`http://localhost:3005`** in your browser.

### Running Backend Verification

```bash
npm test
```

---

## REST API Overview

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/courses` | Query courses by `query`, `stage`, `letter`, `sort`, and `limit` |
| `POST` | `/api/courses` | Insert a new course into SQLite |
| `POST` | `/api/courses/generate` | Heuristically generate a course roadmap and register linked careers |
| `GET` | `/api/careers` | Fetch all records from `careers_meta` |
| `GET` | `/api/companies` | Paginated company listings filtered by `name`, `skill`, `sector`, `edu` |
| `POST` | `/api/guidance` | Rank matching careers using the tri-factor placement formula |
| `POST` | `/api/apply` | Persist a job application to SQLite |
| `GET` | `/api/applications` | Retrieve submitted job applications |
