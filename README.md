# Opportunity Intelligence Platform

## Product Description

Opportunity Intelligence Platform is an AI-powered intelligence system designed for IT services, consulting, and digital transformation teams. Instead of asking users to manually sift through job boards, engineering blogs, and public company signals, the platform collects that information automatically and turns it into actionable commercial opportunity intelligence.

In simple terms, it helps a business answer a much more important question:

> Which companies are showing real signs that they may need our help right now?

The system looks for public evidence such as hiring patterns, engineering blog activity, technical pain signals, and organizational signals, then converts them into ranked opportunities with context and recommended outreach angles.

---

## What the System Really Does

This is not just a search or scraping tool. It is a decision-support platform for go-to-market and business development teams.

It does three core things:

1. Discovers public signals from company sources such as career pages and engineering blogs.
2. Normalizes those signals into a structured format so they can be compared and ranked.
3. Uses AI to explain the likely business pain and suggest the most relevant opportunity angle.

That makes it different from a generic web scraper because the output is not raw data alone. It is curated intelligence that helps teams identify where demand is emerging and why it matters.

---

## Why It Is Different

Most tools in this space either:

- collect a lot of content but leave the user to interpret it, or
- provide generic market monitoring without business relevance.

This platform is different because it is built around commercial usefulness.

### Key differentiators

- Focused on actionable business opportunities, not just content aggregation
- Combines public technical signals with AI-driven reasoning
- Produces ranked, explainable insights rather than noise
- Designed for teams that need to prioritize outreach and identify emerging demand
- Connects technical signals to likely business pain such as modernization, scaling, reliability, or AI adoption

---

## How It Works

The platform follows a simple pipeline:

1. A company name is submitted through the web app.
2. The backend runs multiple discovery pipelines in parallel.
3. Career page and blog signals are collected, normalized, and filtered.
4. The system ranks the most relevant signals.
5. An AI model synthesizes the results into a concise opportunity summary.
6. The output is stored and shown in the dashboard.

### High-level flow

```text
Company input
  ↓
Career + blog discovery
  ↓
Signal extraction and normalization
  ↓
Ranking and prioritization
  ↓
AI-generated opportunity summary
  ↓
Stored results + UI dashboard
```

---

## Technology Stack

### Frontend

- React with TypeScript
- Vite for fast development
- Tailwind CSS for styling
- React Router for navigation

### Backend

- FastAPI for the API layer
- Python for orchestration and processing
- SQLAlchemy for data models
- Alembic for database migrations
- Pydantic for request and response validation

### Intelligence and Data Sources

- Tavily and Serper for discovery and search
- Firecrawl for content extraction
- OpenRouter-based LLM inference for summarization and reasoning
- PostgreSQL/Neon-compatible storage for structured results

### Deployment and Dev Workflow

- Docker Compose for container-based setup
- UV for Python dependency management
- Node.js and npm for the frontend

---

## Setup

### Prerequisites

- Python 3.11
- Node.js 18+
- UV installed
- Docker (optional, but recommended for local runs)
- API keys for Tavily, Serper, Firecrawl, and OpenRouter

### 1. Backend setup

```bash
cd backend
uv sync
cp .env.example .env
uv run alembic upgrade head
uv run uvicorn app.main:app --reload --port 8000
```

The backend will be available at:

- http://localhost:8000
- API docs: http://localhost:8000/docs

### 2. Frontend setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at:

- http://localhost:5173

### 3. Docker setup

```bash
docker compose up --build
```

This runs both the backend and frontend through the container stack defined in the repository.

### Environment variables

Create a backend environment file and add the required values for:

- DATABASE_URL
- TAVILY_API_KEY
- SERPER_API_KEY
- FIRECRAWL_API_KEY
- OPENROUTER_API_KEY
- LLM_MODEL (optional)
- CORS_ORIGINS (optional)

---

## Project Structure

```text
.
├── backend/                 # FastAPI backend, models, services, and migrations
│   ├── app/
│   │   ├── api/              # API routes and versioned endpoints
│   │   ├── core/             # Config and shared settings
│   │   ├── db/               # Database session and base models
│   │   ├── models/           # SQLAlchemy models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── services/         # Career, blog, AI, and company services
│   │   └── main.py           # FastAPI entry point
│   ├── alembic/              # Database migrations
│   ├── pyproject.toml        # Python dependencies and project config
│   └── .env.example          # Sample backend environment file
├── frontend/                # React + TypeScript dashboard app
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Main views
│   │   ├── hooks/            # Custom hooks
│   │   └── api/              # API client logic
│   └── package.json          # Frontend dependencies and scripts
├── outreach/                 # Additional enrichment or outreach utilities
├── docker-compose.yml        # Full-stack local container setup
└── details.md                # Deeper architectural notes
```

---

## API Overview

The main API entry points include:

- POST /api/v1/analyze — run a full company analysis
- GET /api/v1/companies — list tracked companies
- GET /api/v1/companies/{name}/signals — fetch signals for a company
- GET /health — health check endpoint

Example:

```bash
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{"company_name": "Vercel"}'
```

---

## Development Notes

If you change the database models, create a migration with Alembic:

```bash
cd backend
uv run alembic revision --autogenerate -m "describe your change"
uv run alembic upgrade head
```

---

## Summary

Opportunity Intelligence Platform is best understood as an AI-native market sensing engine for identifying where companies are likely to need new technology services. It turns scattered public signals into a structured, ranked, and explainable opportunity view so teams can focus on the right accounts at the right time.

