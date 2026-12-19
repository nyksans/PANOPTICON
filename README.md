# PANOPTICON

**AI-Powered Forensic Investigation Platform for Law Enforcement**

![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![License](https://img.shields.io/badge/License-Proprietary-red)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Node](https://img.shields.io/badge/Node.js-18%2B-green)

---

## Overview

PANOPTICON is a full-stack forensic investigation platform combining computer-vision AI with modern cloud infrastructure to assist law enforcement agencies in real-time surveillance analysis, suspect tracking, and case management.

| Capability | Technology |
|---|---|
| Object detection | YOLOv8x (76.3% mAP on COCO) |
| Multi-object tracking | ByteTrack (77.45% MOTA on MOT17) |
| Cross-camera Re-ID | FastReID (92.45% Rank-1 on Market-1501) |
| Instance segmentation | SAM2 |
| AI investigation copilot | Groq LLMs (llama-3.3-70b-versatile) |
| Authentication | Clerk |
| Database / storage | Supabase (PostgreSQL + object storage) |
| Report generation | Automated, evidence-backed PDF |

---

## Quick Start

### Prerequisites
- Python 3.9+
- Node.js 18+
- Supabase project ([create one free](https://supabase.com))
- Groq API key ([console.groq.com](https://console.groq.com))
- Clerk account ([clerk.com](https://clerk.com))

### 1. Clone

```bash
git clone https://github.com/Sreejith-nair511/PANOPTICON-GMAX-.git
cd PANOPTICON-GMAX-
```

### 2. Configure environment

```bash
# Backend
cp backend/.env.example backend/.env
# Edit backend/.env — add SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SECRET_KEY, GROQ_API_KEY

# Frontend
cp frontend/.env.example frontend/.env.local
# Edit frontend/.env.local — add NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY,
#   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY
```

See [ENVIRONMENT_CONFIGURATION.md](FULL_DOCUMENTATION/ENVIRONMENT_CONFIGURATION.md) for the full variable reference.

### 3. Run locally

```bash
# Terminal 1 — Backend (FastAPI)
cd backend
python -m venv venv && venv\Scripts\activate   # Windows
pip install -r requirements.txt
python -m uvicorn app.main:app --reload

# Terminal 2 — Frontend (Next.js)
cd frontend
npm install
npm run dev
```

App available at **http://localhost:3000** · API docs at **http://localhost:8000/api/docs**

---

## Architecture

```
┌─────────────────────────────┐  ┌──────────────────────────────┐
│  Frontend  (Next.js 14)     │  │  Backend  (FastAPI + Celery) │
│  Clerk Auth                 │  │  REST API  /api/v1/*         │
│  Supabase client            │◄─►  Groq AI copilot             │
│  3D scene viewer (Three.js) │  │  Supabase service            │
│  7-theme design system      │  │  Celery task queue (Redis)   │
└─────────────────────────────┘  └──────────┬───────────────────┘
                                            │
                              ┌─────────────▼──────────────────┐
                              │  AI / ML Pipeline              │
                              │  YOLOv8  →  ByteTrack          │
                              │  SAM2  →  FastReID             │
                              │  Groq LLM copilot              │
                              └────────────────────────────────┘
                                            │
                              ┌─────────────▼──────────────────┐
                              │  Cloud Infrastructure          │
                              │  Supabase PostgreSQL (8 tables)│
                              │  Supabase object storage       │
                              └────────────────────────────────┘
```

---

## Database Schema

Eight tables in `database/supabase_schema.sql`:

| Table | Purpose |
|---|---|
| `users` | Investigators and analysts |
| `cases` | Investigation cases |
| `evidence` | Uploaded video/image files and AI results |
| `suspects` | Tracked persons of interest |
| `timeline_events` | Chronological events per case |
| `processing_jobs` | AI processing queue |
| `reports` | Generated investigation reports |
| `audit_log` | Full audit trail |

---

## AI Model Performance

| Model | Benchmark | Metric | Score |
|---|---|---|---|
| YOLOv8x | COCO val2017 | mAP@0.5:0.95 | 53.9% |
| YOLOv8x | COCO val2017 | mAP@0.5 | 76.3% |
| ByteTrack | MOT17 test | MOTA | 77.45% |
| FastReID | Market-1501 | Rank-1 | 92.45% |
| FastReID | Market-1501 | mAP | 89.67% |

> Runtime benchmark data (FPS, VRAM, API p95 latency) will be published after the hardware validation run. See `ai/services/benchmark_evaluator.py` for the evaluation harness.

---

## API Endpoints

| Group | Prefix | Description |
|---|---|---|
| Auth | `/api/v1/auth` | Login, signup, Clerk sync |
| Cases | `/api/v1/cases` | CRUD investigation cases |
| Evidence | `/api/v1/evidence` | Upload and AI processing |
| AI Copilot | `/api/v1/ai` | Groq-powered investigation assistance |
| Dashboard | `/api/v1/dashboard` | Metrics and analytics |
| Prebuilt Cases | `/api/v1/prebuilt-cases` | 20 sample Indian investigation cases |
| Datasets | `/datasets` | Benchmark dataset management |

Interactive docs: **http://localhost:8000/api/docs**

---

## Project Structure

```
PANOPTICON-GMAX/
├── frontend/               Next.js 14 app
│   ├── src/app/            Pages and routes
│   ├── src/components/     React components (3D, dashboard, cases…)
│   ├── src/lib/            Supabase client, utilities
│   └── .env.example        Environment variable template
│
├── backend/                FastAPI application
│   ├── app/api/routes/     REST endpoints
│   ├── app/services/       Supabase, Groq, auth services
│   ├── app/models/         SQLAlchemy ORM models
│   └── .env.example        Environment variable template
│
├── ai/                     AI/ML pipeline
│   ├── models/             YOLOv8, ByteTrack, FastReID, SAM2
│   ├── services/           Inference pipeline, Groq AI, benchmark evaluator
│   └── datasets/           COCO, MOT17, Market-1501, ScanNet managers
│
├── database/
│   └── supabase_schema.sql PostgreSQL schema (8 tables)
│
├── docker/                 Docker Compose stack
│
└── FULL_DOCUMENTATION/     All 41 markdown guides and references
```

---

## Environment Variables

> **Never commit `.env` or `.env.local` files.** Both are listed in `.gitignore`.

### Backend `backend/.env`

```bash
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SECRET_KEY=your-service-role-key
GROQ_API_KEY=gsk_your-api-key
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/panopticon
SECRET_KEY=generate-a-random-secret-min-32-chars
ENVIRONMENT=development
```

### Frontend `frontend/.env.local`

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your-key
CLERK_SECRET_KEY=sk_test_your-key
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

## Security

- All secrets managed via environment variables — no hardcoded credentials in source code
- `.env` and `.env.local` excluded from version control via `.gitignore`
- Supabase Row-Level Security (RLS) policies on all tables
- Clerk JWT authentication with role-based access control
- Audit logging on every write operation
- HTTPS enforced in production

---

## Deployment

Supported platforms: **Vercel** (frontend) · **Render / Railway** (backend) · **Docker** (self-hosted)

```bash
# Docker Compose (all services)
cd docker
cp .env.example .env   # fill in production values
docker compose up -d
```

See [DEPLOYMENT_CHECKLIST.md](FULL_DOCUMENTATION/DEPLOYMENT_CHECKLIST.md) for a step-by-step production checklist.

---

## Documentation Index

| Document | Purpose |
|---|---|
| [QUICK_START_GUIDE.md](FULL_DOCUMENTATION/QUICK_START_GUIDE.md) | 5-minute local setup |
| [ENVIRONMENT_CONFIGURATION.md](FULL_DOCUMENTATION/ENVIRONMENT_CONFIGURATION.md) | All env vars explained |
| [DEPLOYMENT_CHECKLIST.md](FULL_DOCUMENTATION/DEPLOYMENT_CHECKLIST.md) | Production deploy guide |
| [GROQ_AI_INTEGRATION_GUIDE.md](FULL_DOCUMENTATION/GROQ_AI_INTEGRATION_GUIDE.md) | Groq LLM integration |
| [CLERK_SETUP_GUIDE.md](FULL_DOCUMENTATION/CLERK_SETUP_GUIDE.md) | Clerk auth setup |
| [SUPABASE_SETUP_GUIDE.md](FULL_DOCUMENTATION/SUPABASE_SETUP_GUIDE.md) | Supabase/DB setup |
| [AI_INFERENCE_GUIDE.md](FULL_DOCUMENTATION/AI_INFERENCE_GUIDE.md) | Model pipeline details |
| [AI_MODELS_DETAILED.md](FULL_DOCUMENTATION/AI_MODELS_DETAILED.md) | Model architectures |
| [DOCKER_SETUP.md](FULL_DOCUMENTATION/DOCKER_SETUP.md) | Container setup |

---

## Troubleshooting

**Groq API key not found**
- Confirm `GROQ_API_KEY` starts with `gsk_` in `backend/.env`
- Restart the backend service

**Clerk authentication fails**
- Check `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` in `frontend/.env.local`
- Verify redirect URLs in Clerk Dashboard match `http://localhost:3000`

**Supabase connection error**
- Confirm the URL begins with `https://` and the anon key is correct
- Run the schema SQL in the Supabase SQL Editor if tables are missing

---

## Contributing

```bash
git checkout -b feature/your-feature
# make changes, test locally
git commit -m "feat: describe the change"
git push origin feature/your-feature
# open a Pull Request
```

**Rule:** Never commit secrets. Use `.env` files (gitignored).

---

## Acknowledgements

[Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) ·
[ByteTrack](https://github.com/ifzhang/ByteTrack) ·
[FastReID](https://github.com/JDAI-CV/fast-reid) ·
[SAM2](https://github.com/facebookresearch/segment-anything-2) ·
[Groq](https://groq.com) ·
[Supabase](https://supabase.com) ·
[Clerk](https://clerk.com) ·
[Next.js](https://nextjs.org) ·
[FastAPI](https://fastapi.tiangolo.com)

---

## Project Status

**Version:** 1.0.0 · **Last Updated:** December 2026 · **Maintainer:** Sreejith Nair

**Repository:** https://github.com/Sreejith-nair511/PANOPTICON-GMAX-

**License:** Proprietary — All rights reserved
