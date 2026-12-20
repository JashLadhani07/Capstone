# MOSAIC - Multi-Agent Clinical Trial Integrity Auditing

MOSAIC is an AI-assisted clinical-trial integrity auditing system. It combines data from **ClinicalTrials.gov** and **PubMed** to surface potential reporting and integrity concerns, including missing results, outcome switching, safety-reporting discrepancies, unexplained timeline delays, cross-study patterns and sponsor-level signals.

The system uses specialist agents orchestrated with LangGraph, evidence-oriented tool access, persistent memory and a human review workflow. It is intended to support research-integrity analysts; its outputs are signals for investigation, not definitive findings of misconduct or regulatory/legal conclusions.

## What it does

- **Six specialist agents** investigate different dimensions of clinical-trial integrity:
  - **Missing Results** - identifies completed trials that may have overdue or missing results.
  - **Broken Promises** - examines registered outcomes and protocol history for possible outcome changes.
  - **Track Record** - maintains sponsor-level history and portfolio signals.
  - **Pattern Finder** - looks for patterns across studies.
  - **Side Effect Checker** - compares registry safety information with relevant biomedical literature.
  - **Timeline Analyst** - identifies potential delays and timeline discrepancies.
- **Clinical data integration** through the ClinicalTrials.gov API v2 and PubMed E-utilities.
- **Retrieval and memory** using local embeddings from Ollama (`nomic-embed-text`) and ChromaDB.
- **Human-in-the-loop review** that routes lower-confidence signals for review and can store rejection reasons as agent-specific procedural rules.
- **Three memory types:** episodic memory for prior analysis sessions, procedural memory for agent rules and feedback, and semantic sponsor profiles.
- **FastAPI service and browser interface** for analysis, signal review, memory inspection, sponsor insights and trial exploration.

## Architecture overview

```text
ClinicalTrials.gov API ─┐
                        ├─> Ingestion and parsing ─> Local data store
PubMed E-utilities ─────┘                                  │
                                                           v
                                                Chunking and embeddings
                                                           │
                                                           v
                                                    ChromaDB
                                                           │
                                                           v
User task ─> FastAPI ─> LangGraph workflow ─> Specialist agents and tools
                                      │                    │
                                      │                    v
                                      │             Evidence-backed signals
                                      │                    │
                                      v                    v
                              Final intelligence brief  Confidence/HITL review
                                                           │
                                                           v
                                             Persistent procedural feedback
```

The current repository's graph wiring should be treated as the source of truth for execution order. Although the architecture is organised around specialist agents, the checked-in `graph/graph_builder.py` connects the agent nodes sequentially; do not interpret the current implementation as executing all six agents concurrently.

## Technology

| Area | Technology |
|---|---|
| Language | Python |
| Agent orchestration | LangGraph |
| LLM integration | Groq via `langchain-groq` |
| API | FastAPI, Uvicorn, Pydantic |
| Embeddings | Ollama `nomic-embed-text` |
| Vector store | ChromaDB |
| Signal and review storage | SQLite |
| Data sources | ClinicalTrials.gov API v2, PubMed E-utilities |
| Frontend | FastAPI templates (Jinja2), static assets |

The repository configuration currently defaults to a Groq chat model configured through `GROQ_CHAT_MODEL` and uses Ollama locally for embeddings. The README intentionally does not claim the PostgreSQL/pgvector or GCP deployment described in an earlier project description: those are not the active storage and embedding configuration in this codebase.

## Repository layout

```text
.
├── agents/          # Six specialist agents and supervisor logic
├── api/             # FastAPI application, schemas and route handlers
├── config/          # Environment settings and logging
├── data/            # Local application data and ChromaDB persistence
├── graph/           # LangGraph state, graph construction and HITL gate
├── ingestion/       # ClinicalTrials.gov/PubMed clients and parsing
├── memory/          # Episodic, procedural and semantic memory stores
├── processing/      # Chunking, embedding and vector-store operations
├── templates/       # Jinja2 HTML templates
├── tools/           # ClinicalTrials.gov, PubMed and search tools
└── requirements.txt
```

## Prerequisites

- Python 3.10 or newer (use the Python version supported by the installed dependencies).
- [Ollama](https://ollama.com/) running locally.
- The `nomic-embed-text` embedding model available in Ollama.
- A Groq API key for LLM-powered agent reasoning.
- Internet access for ClinicalTrials.gov and PubMed API requests.

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/JashLadhani07/Capstone.git
cd Capstone
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Ollama embeddings

Install and start Ollama, then pull the configured embedding model:

```bash
ollama pull nomic-embed-text
```

The current embedder calls Ollama at `http://localhost:11434/api/embed`.

### 5. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_CHAT_MODEL=openai/gpt-oss-20b

# Optional LangSmith tracing
LANGSMITH_API_KEY=
LANGSMITH_PROJECT=clinical_trial_intelligence
LANGSMITH_TRACING_V2=false

# API configuration
API_HOST=0.0.0.0
API_PORT=8000
API_ENV=development
```

The settings module also contains optional ClinicalTrials.gov, PubMed and GCP configuration fields. Do not add credentials unless the relevant integration is being used. Never commit `.env` or API keys to source control.

### 6. Ingest trial and literature data

```bash
python -m ingestion.run_ingestion
```

The current ingestion script searches a small configured set of conditions (`diabetes`, `cancer` and `cardiovascular disease`), saves trial and paper records locally, and registers sponsor profiles. Its limits are configured in `ingestion/run_ingestion.py`.

### 7. Run document processing and indexing

```bash
python -m processing.run_processing
```

This processes the ingested records, creates chunks, generates embeddings through Ollama and stores vectors in ChromaDB.

### 8. Start the API and web application

```bash
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

Open:

- Web interface: `http://localhost:8000/`
- Interactive API documentation: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
- Health endpoint: `http://localhost:8000/api/v1/health`

## API overview

The API is versioned under `/api/v1`. The main route groups include:

| Capability | Route examples |
|---|---|
| Run an analysis | `POST /api/v1/analyze` |
| Browse signals | `GET /api/v1/signals`, `GET /api/v1/signals/{signal_id}` |
| Human review | `GET /api/v1/review/queue`, `PATCH /api/v1/review/{review_id}` |
| Episodic memory | `GET /api/v1/memory/episodes` |
| Procedural rules | `GET /api/v1/memory/procedures/{agent_name}` |
| Sponsor profiles | `GET /api/v1/sponsors`, `GET /api/v1/sponsors/{sponsor_name}` |
| Health | `GET /api/v1/health` |

Refer to `/docs` for the exact request and response schemas exposed by the running version.

Example analysis request:

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -H "Content-Type: application/json" \
  -d '{"task":"Find completed clinical trials that may have missing results","max_studies":5}'
```

## Human review and procedural memory

Signals are assigned confidence scores and processed by the human-in-the-loop gate. Depending on the configured threshold, a signal can be stored as approved or placed in the review queue. A reviewer can approve, edit or reject a review item. When a rejection includes a reason, the procedural memory store can persist that reason as an agent-specific rule for subsequent analyses.

This is procedural adaptation through stored instructions; it is **not model fine-tuning or reinforcement learning**. The model parameters are not updated by reviewer feedback.

## Important evaluation and scope notes

MOSAIC is a research prototype and decision-support system. A flagged signal is not proof of research misconduct, sponsor non-compliance or a legal violation. Analysts should verify findings against the underlying registry records, protocol history, publications and applicable requirements.

The accompanying research paper reports controlled system-level tests for persistence, confidence routing, orchestration and fault isolation. Those experiments used scripted LLM stubs and deterministic embedding vectors because live model inference was unavailable in the evaluation environment. They therefore do not establish clinical-integrity detection accuracy, calibrated confidence, or end-to-end live inference performance.

The current source repository also differs from the paper's described experimental/deployment configuration in several implementation choices. In particular, this code uses SQLite and ChromaDB locally, and its checked-in LangGraph graph wiring is sequential. Claims about production deployment, parallel execution, PostgreSQL/pgvector or measured live-model performance should not be made unless separately implemented and verified.

## Configuration and data

Local persistence is stored under `data/`, including the ChromaDB directory and application database. Treat this directory as application state rather than source code. Back it up before deleting or rebuilding indexes. Do not commit sensitive or licensed data without confirming that redistribution is permitted.

## Troubleshooting

- **Groq authentication or model errors:** check `GROQ_API_KEY` and `GROQ_CHAT_MODEL` in `.env` and confirm the selected model is available to your account.
- **Embedding connection errors:** make sure Ollama is running and `nomic-embed-text` has been pulled.
- **Empty retrieval results:** run ingestion and processing before starting an analysis; check that the local data and ChromaDB paths are writable.
- **External API errors:** check network access and retry later if ClinicalTrials.gov or PubMed is rate-limiting requests.
- **Import errors:** activate the project virtual environment and install `requirements.txt` from the repository root.

## Responsible use

MOSAIC is intended to help researchers and analysts prioritise records for further examination. It is not a substitute for expert review, institutional investigation, legal advice or regulatory assessment. Treat all model-generated signals as leads requiring independent verification.

## Acknowledgements

Built as a multi-agent clinical-trial research-integrity auditing project. See the accompanying research paper for the problem formulation, related work, system design and controlled evaluation details.
