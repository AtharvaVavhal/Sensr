# Sensr 🎓

> **Senior knowledge. Captured. Searchable. Actionable.**

Sensr is a crowdsourced placement intelligence platform for Indian college students. Seniors anonymously submit their placement experiences — company, role, CTC, rounds, skills tested — and juniors get AI-powered prep roadmaps based on real data.

---

## The Problem

Every May, the batch that just got placed walks out of campus with the freshest placement intelligence in India. Within 3 months, it's gone. Students rely on WhatsApp forwards and outdated PDFs. Sensr captures this knowledge before it expires.

---

## Features

- **Anonymous submissions** — seniors share experiences with zero personal data
- **Aggregated insights** — salary trends, skill demand, round counts by company
- **AI mentor chat** — answers prep questions using real senior submissions as context
- **Personalised roadmap** — week-by-week prep plan based on your profile vs. target role
- **Skill gap analysis** — see exactly what you're missing for your target company

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React + Tailwind CSS |
| Backend | FastAPI + SQLite |
| AI | Claude API (Anthropic) |
| Deployment | Vercel (frontend) + Railway (backend) |

---

## Project Structure

```
sensr/
├── frontend/          # React app
│   ├── src/
│   │   ├── App.jsx
│   │   ├── pages/
│   │   │   ├── Submit.jsx
│   │   │   ├── Insights.jsx
│   │   │   └── Roadmap.jsx
│   │   └── components/
│   └── package.json
├── backend/           # FastAPI server
│   ├── main.py
│   ├── models.py
│   ├── database.py
│   └── requirements.txt
└── docs/
    └── sensr_pitch.pdf
```

---

## Quick Start

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
# API runs at http://localhost:8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
# App runs at http://localhost:5173
```

### Environment variables
Create `backend/.env`:
```
ANTHROPIC_API_KEY=your_key_here
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/submit` | Submit a placement experience |
| GET | `/submissions` | Get all submissions |
| GET | `/insights` | Get aggregated stats |
| POST | `/roadmap` | Generate AI prep roadmap |
| GET | `/search?company=X` | Search by company |

---

## Built at Hackathon 2025

Team Sensr · [sensr.app](https://sensr.app) · hello@sensr.app