# Agentic Interview Scheduler

Production-style, multi-tenant recruitment automation platform built with FastAPI, PostgreSQL, Redis, Celery, LangGraph, OpenAI, Twilio, and Google Calendar integrations.

## What It Includes

- Multi-tenant SaaS-style backend with JWT auth and RBAC
- Resume parsing, ATS scoring, and semantic matching with pgvector
- Human-in-the-loop approval flow
- Email generation and delivery scaffolding
- Twilio-based outbound voice scheduling flow
- Google Calendar conflict detection and interviewer allocation
- LangGraph workflow with persistent workflow state
- Minimal dashboard UI with Jinja2, Fetch API, and status badges
- Structured logging, request tracing, rate limiting, and Celery retries

## Architecture Highlights

- `FastAPI` provides the async API and server-rendered UI.
- `PostgreSQL + pgvector` keeps transactional and semantic data together for tenant isolation and easier production operations.
- `Redis + Celery` handles background jobs, retries, and delayed scheduling.
- `LangGraph` orchestrates the recruitment workflow while state snapshots are persisted into `workflow_states`.
- `Twilio` is chosen over a browser-dependent realtime voice channel because PSTN calling, webhook-based control, call retries, and delivery reliability map better to real recruitment ops.

## Quick Start

1. Copy `.env.example` to `.env`
2. Start the stack:

```bash
docker compose up --build
```

3. Open [http://localhost:8000](http://localhost:8000)

## Local Setup

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Demo Seed

Create a company, admin user, and sample job:

```bash
python scripts/seed_demo.py
```

Default demo credentials after seeding:

- Email: `admin@acme.example`
- Password: `Password123!`

## Core Workflow

1. Upload a resume against a job.
2. Parse PDF and persist structured candidate data.
3. Score candidate with the resume analysis agent.
4. Generate embeddings and compute semantic fit.
5. Present ranked candidate in the HR decision panel.
6. Send personalized outreach email.
7. Trigger Twilio call workflow for interview scheduling.
8. Resolve conflicts and book the interview in Google Calendar.
9. Capture interview feedback and decide whether to advance.
10. Loop additional rounds until completion.

## Sample API Requests

### Login

```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@acme.example","password":"Password123!"}'
```

### Dashboard Summary

```bash
curl http://localhost:8000/api/dashboard/summary \
  -H "Authorization: Bearer <JWT>"
```

### Upload Resume

```bash
curl -X POST http://localhost:8000/api/candidates/upload \
  -H "Authorization: Bearer <JWT>" \
  -F "job_id=1" \
  -F "full_name=Jane Doe" \
  -F "email=jane@example.com" \
  -F "phone=+15555555555" \
  -F "resume=@./sample_resume.pdf"
```

## UI Walkthrough

1. Log in from `/login`
2. Use `Resume Upload` to submit a candidate
3. Open the candidate detail page to inspect AI scores and extracted skills
4. Approve or reject from the HR decision panel
5. Track outreach and interview progression from the status page
6. Review funnel metrics on the analytics page

## Testing

```bash
pytest
```

