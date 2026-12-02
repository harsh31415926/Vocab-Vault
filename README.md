# VocabVault — Personal Vocabulary Vault
 
A premium, minimalistic, and secure personal vocabulary notebook web application designed for builders, readers, and language enthusiasts to master English vocabulary over many years. Built with **React (Vite)** on the frontend and **Express** on the backend. Local development uses **SQLite**; production is deployed on **Vercel (frontend)**, **Render (backend)** and **Supabase (database)**.
 
Inspired by the design aesthetics of **Notion, Obsidian, and Apple Notes**, VocabVault utilizes a focused, professional dark-theme layout with a single Slate Blue accent, maximizing whitespace and typography hierarchy.
 
**Live deployment**
 
| Layer | Platform | URL |
|---|---|---|
| Frontend | Vercel | https://vocab-vault-frontend.vercel.app/ |
| Backend API | Render (service: `Vocab-Vault-1`) | https://vocab-vault-1.onrender.com |
| Database | Supabase (PostgreSQL) | Private; accessed only by the backend |
 
---
 
## Table of Contents
 
- [Key Features](#key-features)
- [Deployment Architecture](#deployment-architecture)
- [Folder Structure](#folder-structure)
- [System Requirements](#system-requirements)
- [Quick Start Installation](#quick-start-installation)
- [Environment Variables](#environment-variables)
- [Production Deployment Guide](#production-deployment-guide)
- [Database Design](#database-design)
- [Architecture Readiness for Future Features](#architecture-readiness-for-future-features)
- [Items Requiring Manual Verification](#items-requiring-manual-verification)
 
---
 
## Key Features
 
1. **Private User Accounts**: Full Sign Up, Sign In, and Logout flows. Every user's database entries are isolated so that no user can access another's lexicon.
2. **Effortless Word Recording**: Click the central "+" button to instantly add a blank card directly into the dashboard grid and type the details. No distracting popups.
3. **Multi-dimensional Attributes**: For each word, record its spelling, clear meaning, notes preview, synonyms list, custom tags, and custom example sentences.
4. **Detail Edit Modal**: Click a card to slide open a focused workspace to add synonyms, tags, write recall notes, and edit sentences.
5. **Masonry Layout**: Cards arrange themselves responsively across screen widths (3-5 columns on desktop, 2 on tablet, 1 on mobile).
6. **Instant Multi-field Search**: Instantly query your vault by word spelling, meanings, synonyms, tags, or personal study notes.
7. **Favorites List**: Curate cards into a dedicated star section.
8. **Anki-style Revision Mode**: Test your vocabulary memory by shuffling your cards, hiding definitions, and displaying them card-by-card in active recall mode.
9. **Working CSV Exporter**: Download your entire collection as a standard spreadsheet at any time for study, backups, or migration.
 
---
 
## Deployment Architecture
 
VocabVault is deployed as three independent services.
 
| Component | Platform | Role |
|---|---|---|
| Frontend | **Vercel** | Serves the compiled React (Vite) static application |
| Backend | **Render** (Node.js web service `Vocab-Vault-1`) | Express REST API under `/api`; handles authentication (JWT + bcrypt) and all data access |
| Database | **Supabase** (PostgreSQL) | Persistent storage for users and vocabulary entries |
 
```mermaid
flowchart LR
    U[User Browser] -->|HTTPS| FE[Vercel<br/>React + Vite frontend]
    FE -->|HTTPS REST /api<br/>Authorization: Bearer JWT<br/>base URL: VITE_API_BASE_URL| BE[Render<br/>Express API<br/>Vocab-Vault-1]
    BE -->|PostgreSQL connection<br/>DATABASE_URL| DB[(Supabase<br/>PostgreSQL)]
    BE -. validates JWT and<br/>hashes passwords with bcrypt .- BE
```
 
### How the pieces connect
 
- **Frontend to backend:** the browser calls the Render API directly. The base URL comes from `VITE_API_BASE_URL` (the Render URL including `/api`).
- **CORS:** the backend only accepts browser origins listed in `CORS_ORIGIN`, which must include the Vercel production URL.
- **Authentication:** handled by the backend itself (`backend/auth.js`) using JWT and bcrypt. Supabase is used as the database only; no Supabase Auth integration is described in this project documentation (see [verification list](#items-requiring-manual-verification)).
- **Backend to database:** the backend connects to Supabase PostgreSQL through the `DATABASE_URL` connection string. The browser never talks to Supabase.
- **Local vs production:** locally the backend uses a SQLite file (`backend/vocab.db`); in production `DATABASE_URL` is required and points to Supabase.
 
### Render free-instance cold starts
 
Render Free web services can sleep after inactivity and take 50 seconds or more to start. VocabVault keeps normal API requests short, while sign-in uses a bounded, sequential wake-up retry window. This avoids parallel login requests but cannot remove platform cold starts. Expect the first request after idle time to be slow; use an always-on Render instance or another always-on host when consistently fast first requests are required.
 
---
 
## Folder Structure
 
```
Vocab/
├── package.json               # Root monorepo configuration (concurrent scripts)
├── README.md                  # System setup & architecture overview
├── backend/                   # Node.js API Service (deployed to Render)
│   ├── .env                   # Server configuration variables (never commit)
│   ├── vocab.db               # SQLite database file for local development (created on boot)
│   ├── database.js            # Database schema & promise wrappers
│   ├── auth.js                # JWT creation, Bcrypt password hashing, & auth middleware
│   ├── server.js              # Express routing & controller routes
│   └── package.json           # Backend dependency configuration
└── frontend/                  # React Vite Client (deployed to Vercel)
    ├── index.html             # Main index shell (custom description & fonts)
    ├── vite.config.js         # Port configuration & reverse-proxy mapping (local dev)
    ├── package.json           # Frontend dependency configuration
    └── src/
        ├── main.jsx           # React app mount
        ├── App.jsx            # Core application state & CRUD event routing
        ├── index.css          # Design system stylesheet (Obsidian color palette)
        ├── services/
        │   └── api.js         # API integration client (fetch wrapper with headers)
        └── components/
            ├── AuthScreen.jsx # Centered login & sign up card
            ├── Sidebar.jsx    # Left navigation containing dynamic tag lists
            ├── Navbar.jsx     # Header banner, search bar, and floating "+"
            ├── VocabCard.jsx  # Card layout with draft and edit mode
            ├── VocabModal.jsx # Backdrop edit modal for detailed writing
            ├── RevisionMode.jsx # Flashcard learning view
            ├── SettingsView.jsx # Account info, CSV backup exporter, and stubs
            └── AboutView.jsx  # System details & app principles
```
 
---
 
## System Requirements
 
- **Node.js**: `v18.0.0` or higher (verified compatible with `v24.0.0`)
- **npm**: `v9.0.0` or higher
 
---
 
## Quick Start Installation
 
### 1. Clone the Project
```bash
git clone <your-repository-url>
cd Vocab
```
 
### 2. Install All Dependencies
Install the libraries for the monorepo root, frontend client, and backend server with a single script:
```bash
npm run install-all
```
This is equivalent to running `npm install` inside the root, `./backend`, and `./frontend` folders.
 
### 3. Run in Development Mode
Boot the API server (port 5001) and the Vite client (port 3000) concurrently:
```bash
npm run dev
```
 
Open [http://localhost:3000](http://localhost:3000) in your web browser.
 
---
 
## Environment Variables
 
Names and purposes only. Never commit real values.
 
| Variable | Purpose | Where it is set | Required |
|---|---|---|---|
| `PORT` | Port the backend binds to (e.g. `5001` locally) | Backend `.env` / Render | Optional (Render normally supplies it) |
| `JWT_SECRET` | Long random string used to sign user session tokens | Backend `.env` / Render | Yes |
| `DATABASE_URL` | PostgreSQL connection string for the Supabase database | Render only | Yes, in production |
| `CORS_ORIGIN` | Comma-separated browser origins allowed to call the API; must include the Vercel URL | Backend `.env` / Render | Yes, in production |
| `NODE_ENV` | Set to `production` on the server | Render | Yes, in production |
| `VITE_API_BASE_URL` | Public Render API URL including `/api` | Vercel (build-time) | Recommended |
 
**Security rules**
 
- `JWT_SECRET` and `DATABASE_URL` are server-side secrets. Set them only in the backend `.env` or Render. Never place them in frontend code or in any `VITE_` variable.
- Every `VITE_` variable is bundled into the public frontend and visible to anyone, so it must contain nothing secret.
- If Supabase service-role or similar keys are ever introduced, they must stay on the backend only.
 
---
 
## Production Deployment Guide
 
### Deployment order
 
1. **Supabase**: create the project and database, and copy the connection string.
2. **Render**: deploy the backend with `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV` and a temporary `CORS_ORIGIN`.
3. **Vercel**: deploy the frontend with `VITE_API_BASE_URL` set to the Render URL plus `/api`.
4. **Render again**: update `CORS_ORIGIN` to include the final Vercel URL, then redeploy.
 
### Supabase (database)
 
- Create a Supabase project and use its PostgreSQL connection string as `DATABASE_URL` on Render.
- Treat the connection string as a secret; it must never reach the frontend.
- Use Supabase's backup facilities and export the data regularly. The in-app CSV exporter is a per-user backup.
- Confirm the production tables exist (see [Database Design](#database-design)).
 
### Render (backend)
 
- Create a Node.js web service from the GitHub repository (service name `Vocab-Vault-1`).
- Set the root directory to `backend`. The build and start commands should match the scripts in `backend/package.json` (see [verification list](#items-requiring-manual-verification)).
- Add the environment variables from the table above.
- Push to the connected branch to redeploy, and inspect logs in the Render dashboard.
- On the Free plan the service spins down when idle, so the first request after idle time can be delayed (see [cold starts](#render-free-instance-cold-starts)).
 
### Vercel (frontend)
 
- Import the GitHub repository and set the root directory to `frontend`.
- Build command: `npm run build` (this is the Vite build and produces `frontend/dist/`).
- Add `VITE_API_BASE_URL` in Project Settings, Environment Variables, then redeploy. Changes to `VITE_` variables only take effect on a new build.
- Push to the connected branch to redeploy, and inspect build and runtime logs in the Vercel dashboard.
 
### Optional: single-host deployment
 
If you wish to host both services from a single port, configure your backend `server.js` to serve the static frontend folder:
```javascript
const path = require('path');
app.use(express.static(path.join(__dirname, '../frontend/dist')));
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, '../frontend/dist/index.html'));
});
```
This is not the current deployment, which uses separate Vercel and Render services.
 
### Local production-style start
```bash
npm run build --prefix frontend
npm run start
```
 
---
 
## Troubleshooting
 
| Symptom | Likely cause | What to check |
|---|---|---|
| First login or page load takes 50 seconds or more | Render Free instance was asleep | Wait for the retry window; check Render logs for startup; consider an always-on instance |
| Browser console shows a CORS error | Vercel URL missing from `CORS_ORIGIN` | Update `CORS_ORIGIN` on Render and redeploy |
| Frontend calls the wrong server or fails | `VITE_API_BASE_URL` missing or wrong | Verify it in Vercel and redeploy the frontend |
| Backend cannot start or connect to the database | `DATABASE_URL` missing or incorrect | Check Render environment variables and logs; confirm the Supabase project is active |
| Users are logged out or tokens rejected | `JWT_SECRET` changed between deployments | Keep the secret stable; users must sign in again after a change |
 
---
 
## Database Design
 
> **Note:** the schema below is the SQLite schema used for local development. Production uses PostgreSQL on Supabase, whose exact column types may differ. Confirm against the live Supabase tables.
 
### `users` Table
```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
 
### `vocabularies` Table
```sql
CREATE TABLE vocabularies (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  word TEXT NOT NULL,
  meaning TEXT NOT NULL,
  synonyms TEXT, -- Stored as a serialized JSON string array, e.g. '["insight", "wisdom"]'
  examples TEXT, -- Stored as a serialized JSON string array
  tags TEXT,     -- Stored as a serialized JSON string array
  notes TEXT,    -- User study text
  is_favorite INTEGER DEFAULT 0, -- 0 for false, 1 for true
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
);
```
 
```mermaid
erDiagram
    users ||--o{ vocabularies : owns
    users {
        int id PK
        text email UK
        text password_hash
        datetime created_at
    }
    vocabularies {
        int id PK
        int user_id FK
        text word
        text meaning
        text synonyms
        text examples
        text tags
        text notes
        int is_favorite
        datetime created_at
        datetime updated_at
    }
```
 
User isolation: every vocabulary row carries a `user_id`, and deleting a user cascades to their words.
 
---
 
## Architecture Readiness for Future Features
 
The codebase has been designed to make these future integrations highly modular:
- **Daily Word Reminder**: Add a column `last_reviewed_at` to the `vocabularies` schema. Create a Cron utility on the server matching user settings to trigger reminder notifications.
- **Spaced Repetition (Anki/SuperMemo)**: Store learning statistics (`difficulty`, `interval`, `repetition_count`, `easiness_factor`) on the `vocabularies` rows to calculate scheduling intervals.
- **AI Integration (Quiz/Examples)**: The system handles raw inputs without parsing third-party endpoints. To add AI generators, implement a proxy controller under `/api/ai` that queries the Gemini API using your keys and appends the result to the card.
 
---
 
## Items Requiring Manual Verification
 
This README was updated from the previous README text and your stated deployment setup, not from a fresh inspection of the source code. Please confirm:
 
1. The Render build and start commands against `backend/package.json`.
2. The Supabase production schema (column types, indexes, any RLS policies) against the SQLite schema above.
3. That Supabase is used only as a PostgreSQL database and not for Supabase Auth.
4. That the Render service is on the Free plan, as stated.
5. The exact `VITE_API_BASE_URL` value configured in Vercel.
6. That no API health-check endpoint is documented here; add one only if it exists in `server.js`.
 
