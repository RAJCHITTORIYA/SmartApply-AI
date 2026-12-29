# SmartApply AI

SmartApply AI is a review-first job application assistant with a React + Vite web dashboard, a FastAPI + MongoDB backend, and a Chrome Manifest V3 extension. SmartApply extracts structured candidate data from resumes, analyzes job descriptions against your profile, detects and semantically maps application form fields (including Google Forms, Shadow DOM, and dynamic portals), and fills only the values you review and approve—never submitting applications automatically.

## Architecture

- **Backend (`backend/`)**: FastAPI (`server.py`), Motor/MongoDB (`core/db.py`), Clerk web auth + hashed `sa_` extension bearer tokens (`clerk_auth.py`, `core/auth.py`), heuristic + optional LLM resume/job extraction (`services/profile_service.py`, `services/job_service.py`), hybrid semantic form field mapper (`services/form_mapper.py`), and grounded answer generation (`services/answer_service.py`, `services/llm.py`).
- **Frontend (`frontend/`)**: React 18 + Vite 7 SPA (`src/App.js`) with Clerk authentication, Overview, Profile editor (`src/pages/Profile.jsx`), Job Analysis, Application Assistant, Settings & Extension pairing, plus local test harnesses in `public/practice/` (`application.html`, `google_form.html`, `portal_dynamic.html`).
- **Chrome Extension (`extension/`)**: Manifest V3 extension with Google Forms, ARIA, Shadow DOM, contenteditable, and standard HTML form detection (`content.js`), reliable verified autofill (`content.js`, `tab.js`), null-safe DOM rendering (`ui.js`), and review-first Assistant UI (`views/assist.js`).

## Quick Start (Windows)

1. Ensure **MongoDB** service is running (`mongodb://127.0.0.1:27017`, database `smartapply`).
2. Configure `backend/.env` (from `backend/.env.example`) with MongoDB settings, Clerk keys (`CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`), and optionally an LLM API key (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, etc.). Deterministic resume parsing, job matching, and semantic form autofill work without an AI key.
3. Configure `frontend/.env` (`REACT_APP_BACKEND_URL=http://127.0.0.1:8000`).
4. Launch both servers from the repo root:
   ```powershell
   .\start.ps1
   ```
   Or start manually:
   - Backend: `cd backend; ..\.venv\Scripts\python.exe -m uvicorn server:app --host 127.0.0.1 --port 8000 --reload`
   - Frontend: `cd frontend; npm.cmd run dev`

## Chrome Extension Setup & Reloading

1. Open `chrome://extensions` in Chrome or Edge and enable **Developer mode**.
2. Click **Load unpacked** and select `d:\Emergent-Project\extension` (or click the **Reload** icon on the existing SmartApply AI card after code updates).
3. Open `http://127.0.0.1:5173/settings` (or click **Get token in web app** inside the extension Settings tab), sign in, generate an access token (`sa_...`), paste it into the extension Settings tab, and click **Save and test**.

## Testing

- **Backend unit & API tests** (`backend/`):
  ```powershell
  ..\.venv\Scripts\python.exe -m pytest -v
  ```
- **Extension JS syntax & unit checks**:
  ```powershell
  node extension\tests\test_extension_unit.mjs
  ```
- **Extension browser E2E autofill tests** (requires backend on `127.0.0.1:8000` and Vite on `127.0.0.1:5173`):
  ```powershell
  .\.venv\Scripts\python.exe -m pytest extension\tests -v
  ```
- **Frontend production build**:
  ```powershell
  cd frontend; npm.cmd run build
  ```

See [WORKFLOW.md](WORKFLOW.md) for full architecture details and [TEST_REPORT.md](TEST_REPORT.md) for verified test results.
