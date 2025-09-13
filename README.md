# P-Course 
An AI-powered course scheduling assistant.  
Students can ask for a course plan based on credits, major requirements, and professor ratings.

---

## Project Structure
P-Course/
│
├── frontend/ # React (Vite) app for chat UI
├── backend/ # FastAPI backend (Python)
├── agent/ # AI scheduling logic + tools
├── data/ # Course catalog (JSON/DB seeds)
├── docs/ # API contract, schema, notes

yaml
Copy code

---

## 🛠️ Setup Instructions

### 1. Clone the repo
```bash
git clone <your-repo-url>
cd P-Course
2. Frontend (React + Vite)
bash
Copy code
cd frontend
npm install
npm run dev
Runs at http://localhost:5173.

3. Backend (FastAPI)
bash
Copy code
cd backend
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
Runs at http://127.0.0.1:8000.
Docs at http://127.0.0.1:8000/docs.

✅ Current Endpoints
GET /health → { "ok": true }

POST /schedule → (todo) returns mock schedule.

👥 Contributing
Use feature branches (feature/<name>-<desc>).

Submit PRs into main.

Keep commits descriptive.

yaml
Copy code
