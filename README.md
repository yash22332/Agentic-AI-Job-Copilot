# 🤖 Agentic AI Job Copilot

An AI-powered job-search and resume-matching application that helps candidates discover relevant opportunities and understand how their experience aligns with a job description.

> **Project focus:** Python backend engineering, LLM integration, workflow orchestration, and Model Context Protocol (MCP).

## What it does

- Parses and analyzes an uploaded resume using an LLM-backed service.
- Searches live job listings through an MCP client connected to an Adzuna-backed MCP server.
- Presents job listings with their original application links.
- Compares a selected job description with the candidate's resume.
- Returns a match score, relevant skills, skill gaps, and improvement recommendations.
- Separates the Streamlit user interface from the FastAPI backend.
- Includes automated tests with pytest.

## Architecture

```mermaid
flowchart TD
    U[Candidate] --> UI[Streamlit UI]
    UI --> API[FastAPI Backend]
    API --> RA[Resume Analysis Service]
    API --> JS[Job Search Workflow]
    API --> JM[Job Match Workflow]
    RA --> LLM[LLM Client]
    JM --> LG[LangGraph Match Flow]
    LG --> LLM
    JS --> MC[MCP Client]
    MC --> MS[MCP Server]
    MS --> AD[Adzuna API]
    AD --> RESULTS[Normalized Job Listings]
    RESULTS --> UI
    LLM --> MATCH[Match Score, Skills & Gaps]
    MATCH --> UI
```

### Main technologies

| Area | Technologies |
|---|---|
| Language | Python |
| API | FastAPI, Uvicorn |
| UI | Streamlit |
| Orchestration | LangGraph |
| Tool integration | MCP |
| LLM | Google Gemini (configurable through the LLM client) |
| Validation | Pydantic |
| Job data | Adzuna API |
| Testing | pytest |

## Repository structure

```text
app/
  api/             # FastAPI routes
  mcp/             # MCP client and server
  models/          # Typed application models
  prompts/         # Prompt assets
  services/        # Resume and job-match services
  workflows/       # LangGraph workflows
  config.py
  llm.py
  llm_factory.py
  resume_parser.py
frontend/
  app.py            # Streamlit interface
tests/              # Automated tests
data/               # Sample/demo data
docs/               # Architecture notes
```

## Run locally

### 1. Clone and install

```bash
git clone https://github.com/yash22332/Agentic-AI-Job-Copilot.git
cd Agentic-AI-Job-Copilot
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Configure environment

Create a `.env` file in the project root. Use the variable names expected by `app/config.py`.

Example based on the current project configuration:

```env
LLM_PROVIDER=gemini
LLM_MODEL=your-supported-gemini-model
LLM_MODE=fake
GEMINI_API_KEY=

ADZUNA_APP_ID=
ADZUNA_APP_KEY=
```

- Keep `LLM_MODE=fake` for deterministic development/testing without live LLM calls.
- Set `LLM_MODE=real` and provide a valid Gemini API key to use live model responses.
- Configure Adzuna credentials to enable live job search.
- Never commit API keys, personal resumes, or local `.env` files.

### 3. Start the backend

```bash
python -m uvicorn app.api.app:app --reload
```

### 4. Start the frontend

In a second terminal:

```bash
streamlit run frontend/app.py
```

Open the local Streamlit URL printed in the terminal (typically `http://localhost:8501`).

### 5. Run tests

```bash
python -m pytest
```

## How the workflow works

1. Upload a resume and run resume analysis.
2. Enter a role and location to search for opportunities.
3. The job-search workflow calls the MCP client, which requests normalized listings from the MCP server.
4. The MCP server queries Adzuna and returns job details and source links.
5. Select a job and run the resume-to-job comparison workflow.
6. Review the match score, overlapping skills, missing skills, and suggested improvements.

## Engineering concepts demonstrated

- Service-oriented Python application structure
- REST API development with FastAPI
- LLM client abstraction and configurable development mode
- LangGraph stateful workflow and conditional routing
- MCP client/server separation for external tool access
- External API integration and normalized response handling
- Typed data models and automated tests

## Current scope and notes

- Live job search requires valid Adzuna credentials.
- Live LLM analysis requires the configured provider credentials and model access.
- The fake LLM mode is intended for development and test flows; it is not a substitute for evaluating real model output.
- This repository documents the current implementation; deployment, authentication, and production-scale observability should be treated as future work unless separately implemented.

## Author

**Yash Gupta**  
[GitHub](https://github.com/yash22332)

---
If you find this project useful, feel free to explore the code and share feedback.
