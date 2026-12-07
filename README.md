# BridgeUp — Campus Knowledge-Sharing & Career Roadmap Platform

**BridgeUp** is a full-stack campus knowledge-sharing platform where graduating seniors and alumni preserve their academic, internship, research, and placement journeys in structured **Experience Capsules**, and juniors receive **matched capsules** and **personalised step-by-step career roadmaps** tailored to their department, academic year, and career goal.

---

## Architecture & Tech Stack

- **Frontend:** React 18 + Vite + Tailwind CSS + Lucide Icons (`frontend/`)
- **Backend:** Python FastAPI + Pydantic v2 (`backend/`)
- **Database:** SQLite (`backend/bridgeup.db`, auto-initialized and seeded on startup)
- **AI / Roadmap Engine:** Modular `AIProvider` interface in `backend/app/services/ai_service.py`:
  - Works out-of-the-box using the **Capsule-Grounded Local Engine** (synthesizes year-aware roadmaps directly from matching SQLite senior capsules).
  - **LLM-Ready:** Set `BRIDGEUP_LLM_API_KEY` (and optional `BRIDGEUP_LLM_BASE_URL` / `BRIDGEUP_LLM_MODEL`) to switch seamlessly to an OpenAI-compatible or Gemini LLM endpoint with RAG context from SQLite capsules.

---

## Project Structure

```text
bridge up/
├── README.md
├── backend/
│   ├── requirements.txt
│   ├── .env.example
│   ├── app/
│   │   ├── main.py              # FastAPI entrypoint, CORS, startup DB init & seeding
│   │   ├── config.py            # Environment & AI configuration
│   │   ├── database.py          # SQLite schema & connection management
│   │   ├── models.py            # Pydantic request/response schemas
│   │   ├── seed.py              # Realistic ECE senior profiles, capsules, and demo students
│   │   ├── routers/
│   │   │   ├── students.py      # Demo student registration, profile switch & bookmarks
│   │   │   ├── capsules.py      # Browse, search, match, submit & upvote capsules
│   │   │   ├── roadmaps.py      # Generate & track personalised career roadmaps
│   │   │   └── seniors.py       # Senior directory & mentorship connection requests
│   │   └── services/
│   │       ├── ai_service.py    # Pluggable LLMProvider + LocalStructuredEngine
│   │       ├── matching.py      # Multi-factor capsule matching & scoring engine
│   │       └── roadmap.py       # Roadmap generation & SQLite persistence
│   └── tests/
│       └── test_api.py          # Automated FastAPI endpoint tests
└── frontend/
    ├── package.json
    ├── index.html
    ├── vite.config.js           # Proxies /api requests to FastAPI on port 8000
    ├── tailwind.config.js
    └── src/
        ├── App.jsx
        ├── api/client.js
        └── components/
            ├── Layout.jsx
            ├── Dashboard.jsx
            ├── ProfileSetup.jsx
            ├── CapsuleBrowser.jsx
            ├── CapsuleDetailModal.jsx
            ├── CapsuleForm.jsx
            ├── RoadmapView.jsx
            └── SeniorDirectory.jsx
```

---

## Local Setup & Running Instructions

### Prerequisites
- **Python 3.10+** (`python --version`)
- **Node.js 18+** and **npm** (`node --version`, `npm --version`)

### 1. Start the Backend (FastAPI + SQLite)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

- The SQLite database (`backend/bridgeup.db`) is automatically created and seeded with realistic **ECE senior experience capsules**, **senior directory mentors**, and **demo junior profiles** on first startup.
- Interactive API docs (Swagger UI): `http://127.0.0.1:8000/docs`

### 2. Start the Frontend (React + Vite + Tailwind CSS)

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

- Open the application in your browser at: `http://localhost:5173`
- Vite automatically proxies `/api/*` requests to `http://127.0.0.1:8000`.

### 3. Optional: Enable External LLM Integration

Copy `backend/.env.example` to `backend/.env` and set your API key:

```env
BRIDGEUP_LLM_API_KEY=your_api_key_here
BRIDGEUP_LLM_BASE_URL=https://api.openai.com/v1
BRIDGEUP_LLM_MODEL=gpt-4o-mini
```

If `BRIDGEUP_LLM_API_KEY` is not set, BridgeUp automatically runs the **Capsule-Grounded Local Engine** with zero external dependencies.

---

## Key API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Health check & AI engine status |
| `GET` | `/api/students` | List demo student profiles |
| `POST` | `/api/students` | Register a new student profile |
| `PUT` | `/api/students/{id}` | Update department, academic year, career goal |
| `POST` | `/api/students/{id}/bookmarks/{capsule_id}` | Toggle bookmark on a capsule |
| `GET` | `/api/capsules` | Browse, search, and filter capsules |
| `POST` | `/api/capsules` | Submit a new senior experience capsule |
| `GET` | `/api/capsules/match?student_id=...` | Match & score capsules to a junior's profile |
| `POST` | `/api/capsules/{id}/helpful` | Mark a capsule as helpful |
| `POST` | `/api/roadmaps/generate` | Generate & save a personalised roadmap |
| `GET` | `/api/roadmaps/student/{student_id}` | Fetch saved roadmap and progress |
| `PATCH` | `/api/roadmaps/steps/{step_id}` | Toggle milestone completion or add notes |
| `GET` | `/api/seniors` | List senior mentors with contact & capsule counts |
| `POST` | `/api/seniors/{id}/connect` | Send a mentorship / coffee-chat request |
