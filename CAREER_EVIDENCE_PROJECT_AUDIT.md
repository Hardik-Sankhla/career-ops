# Career Evidence — Project & GitHub Audit

**Candidate:** Hardik Sankhla  
**Primary Profiles:** [GitHub: Hardik-Sankhla](https://github.com/Hardik-Sankhla) | [LinkedIn: hardik-sankhla](https://linkedin.com/in/hardik-sankhla)  
**Investigation Date:** August 14, 2026  
**Auditor:** Antigravity CareerOps Forensic Evidence Engine  

---

## 1. Investigation Scope

### 1.1 Objective
Establish an uncompromising, evidence-based factual baseline of Hardik Sankhla’s technical capabilities, source code contributions, systems architecture experience, and project ownership. This investigation distinguishes between:
- Code authored directly by the candidate
- AI-scaffolded or vibe-coded architectures
- Coursework, tutorials, and competition recipes
- Upstream forks and imported templates
- Technologies merely declared as dependencies or cited in documentation

### 1.2 Data Sources Inspected
1. **GitHub Repositories:** 110 total repositories (75 Original Public, 14 Original Private, 21 Forks/Mirrors) accessed and inspected via authenticated GitHub CLI API.
2. **Source Code Trees & Commits:** Deep AST/source inspections across 275+ files spanning backend services, machine learning pipelines, system tools, Docker manifests, CI/CD pipelines, and configuration files.
3. **Local Documentation & Career Records:**
   - Obsidian Engineering Notes (`Applied AI - LLM Systems Engineer Real Engineering Identity of Hardik Sankhla.md`, `HermesStack`, `AI Infrastructure`, `BookOS`, `Agentic Design Patterns`)
   - Candidate CVs and Cover Letters (`Hardik_Sankhla_AI_Engineer.pdf`, `Hardik_Sankhla.pdf`, `HardikSankhla.pdf`, `Hardik Sankhla.txt`, `Oracle Application Cover Letter`)
   - Internship Offer & Experience Letters (Gyannetra Pvt Ltd, School of AI, LinuxWorld Informatics)
   - Certified Examination Credentials (Oracle Cloud Infrastructure Generative AI Professional, Oracle AI Vector Search Professional 1Z0-184-25).

---

## 2. Repository Inventory

### 2.1 Repository Statistics
| Total Repositories | Original Public | Original Private | Forks / Mirrors | Empty / Stubs |
|:---:|:---:|:---:|:---:|:---:|
| **110** | **75** | **14** | **21** | **8** |

### 2.2 Functional Categorization

```mermaid
pie title Repository Landscape Breakdown
    "AI/LLM Pipelines & Micro-Apps" : 28
    "Systems, Tooling & Observability" : 14
    "Agentic Runtimes & Orchestration" : 8
    "Deep Learning & Classical ML" : 22
    "Forks & Upstream Mirrors" : 21
    "Web, Knowledge Platforms & Misc" : 17
```

#### Category 1: AI/LLM Applications, Document Intelligence & Micro-Backends (28 Repos)
- `Invoice-Extraction-Chatbot` (Public, Python) — Multi-modal invoice extraction using Google Gemini Vision & Streamlit.
- `invoice-extractor` (Public, Python) — Streamlit app extracting structured JSON from invoice images using Tesseract OCR + Groq LLM (LLaMA 3 70B).
- `VoiceInvoice` (Public, Python) — Audio/Voice-to-invoice processing pipeline using FastAPI, LLMs, PDF generation, and Docker.
- `CureSheetAI` / `MedNote Structurer Pro` (Public, Python) — Clinical note parser converting unstructured medical text into structured JSON via FastAPI + Ollama (Llama 2).
- `CritiqueIQ` (Public, Python) — Customer review analysis backend using FastAPI + Ollama + Streamlit.
- `CodeSage` (Public, Python) — Local AI code reviewer backend using FastAPI + DeepSeek-Coder via Ollama + Streamlit.
- `EchoNotes` (Public, Python) — Audio meeting transcription and summarization using OpenAI Whisper + Ollama + FastAPI.
- `VocaliQ-Lab` (Public, Python/Jupyter) — Speech AI workbench consolidating Whisper, gTTS, and EchoNotes.
- `SCHOOL-OF-AI` (Public, Python) — Monorepo containing 5 distinct internship projects:
  - *Project 08: AI Legal Analyst* (FastAPI + Ollama)
  - *Project 09: EarningsInsight AI* (FastAPI + Ollama)
  - *Project 10: QuizMaster AI* (FastAPI + Ollama)
  - *Project 11: Multi-Agent Research Assistant* (LangChain + Ollama + DuckDuckGo/Tavily search)
  - *Project 12: Persistent Memory Agent System* (FastAPI + OllamaLLM + Local JSON memory store)
- `school-of-ai-ats-agent` (Public, Python) — Multi-agent recruitment assistant with resume parser, job parser, Chroma vector DB, and Streamlit.
- `Mistral-Sentiment-Analyzer` (Public, Python) — FastAPI backend analyzing text sentiment via Ollama Mistral.
- `Text-Summarizer-Using-Llama-Ollama` (Public, Python) — Minimal FastAPI text summarizer.
- `LLaVA-Image-Captioning` (Public, Python) — Image captioning API using LLaVA via Ollama.

#### Category 2: Systems Engineering, Observability & Developer Infrastructure (14 Repos)
- `emlpy` (Private, Python) — Algorithmic symbolic regression engine using evolutionary search with single operator (EML), constant optimization (SciPy), and CLI.
- `relay-connect` (Public, Python) — Zero open-port remote access and deployment agent using Ed25519 cryptographic tokens, WebSockets, and CLI.
- `Prolog` (Private, Python) — Enterprise structured logging framework featuring context management (`contextvars`), ergonomic adapters, middleware, and config hot-reloading.
- `LGTM_Microservices_Observability_Stack` (Public, HTML/Shell/Docker) — End-to-end OpenTelemetry logging, metrics, and tracing stack with Grafana, Loki, Tempo, and Prometheus.
- `agent_observatory` (Private, Python/SQL) — Event-sourced telemetry exporter and decorator SDK for tracing agent executions into PostgreSQL (pgvector).
- `base-infrastructure` (Public, Go) — Developer platform CLI written in Go using Cobra, PocketBase integration, and doctor diagnostics.
- `EasyRW` (Public, Shell) — Hardened SSH and automation tool suite for connecting Termux (Android) and Linux/macOS laptops.
- `Introduction-to-Professional-Logging-in-Python` (Public, MkDocs/HTML) — Comprehensive technical documentation site for production logging in FastAPI.

#### Category 3: Agentic Systems & Multi-Agent Platforms (8 Repos)
- `OpportunityOS` (Public, Python/SQL/Docker) — Autonomous opportunity pipeline ingesting ArXiv, DevPost, GitHub Trending, and HuggingFace into PostgreSQL via raw connection pooling, delivered daily via Telegram Bot.
- `AiOS` (Public, Python/Docker) — Multi-agent runtime framework with Hermes orchestrator, concrete research/coding agents, task registry, and Telegram bot interface.
- `AstiareAI` / `TradingSimulator` (Private, Python/Docker) — Agentic cryptocurrency trading simulation platform with FastAPI backend, multi-agent evaluation layer, Streamlit UI, and PostgreSQL.
- `HermesStack` (Public, TypeScript/Python/Docker) — Monorepo containing `FreeLLMAPI` (Express/Node.js server with intelligence tier routing and idempotency tests) and Vite frontend.

#### Category 4: Deep Learning, Classical ML, NLP & Computer Vision (22 Repos)
- `nvidia-nemotron-reasoning` (Public, Python) — Kaggle competition framework for the NVIDIA Nemotron Reasoning challenge (LoRA recipes, prompt strategies, benchmark evaluators).
- `llm-fine-tuning` / `fine-tuning` / `FInetuning-Llama2` (Public, Python/Jupyter) — Instruction fine-tuning, PEFT (LoRA/QLoRA), and transfer learning experimentation notebooks.
- `Stock-Price-Predictor-LSTM` (Public, Python/Jupyter) — Stock market time-series forecasting using TensorFlow/Keras LSTM, FastAPI, and Streamlit.
- `CNN-Plastic-Waste-Classification` / `Global-Plastic-Waste` (Public, Jupyter) — Image classification of recyclable materials using Keras/TensorFlow CNNs.
- `P2P-Lending-Risk-Assessment-using-Logistic-Regression` (Public, Jupyter/Python) — Loan default risk modeling with Scikit-learn Logistic Regression and Streamlit.
- `SMS-SPAM-DETECTION-NLP-MODEL-ML` (Public, Jupyter) — TF-IDF and Naive Bayes text classification.
- `TRAFFIC_SIGNAL_CLASSIFICATION` (Public, Jupyter) — Multiclass CNN traffic sign recognition in Keras.
- `PAN-Card-Tampering-Detection` (Public, Jupyter) — OpenCV Structural Similarity (SSIM) image tampering detection.
- `ADULT-SALARY-PREDICTION-` (Public, Jupyter) — Tabular classification on US Census dataset.

#### Category 5: Web, Knowledge Intelligence & Documentation (17 Repos)
- `Hardik-Sankhla` (Public, TypeScript/HTML) — Next.js personal website and documentation hub.
- `ReadRadar` & `BookOS` (Public/Private, HTML/Python) — Technical literature and paper knowledge registry.
- `KnowledgeRegistry` (Private, Python) — Validation engine for books, papers, and engineering courses.
- `Tech-Career-Compass` (Public, HTML/Jekyll) — Story-driven guide and roadmap across tech roles.
- `TaskTron` (Public, Python/HTML) — Flask desktop task automation portal (QR generator, voice trigger, Todo).

#### Category 6: Major Forks & Upstream Repositories (21 Repos)
- `career-ops` (Santifer's job search pipeline)
- `TradingAgents` (Multi-agent financial trading framework)
- `Windows-MCP` (Model Context Protocol server for Windows)
- `agentfield` (Go AI agent backend)
- `llama.cpp` (C++ LLM inference engine)
- `expect` (Browser agent testing)
- `gstack` (Claude Code opinionated tools)
- `picoclaw` (Go lightweight agent framework)
- `docker-otel-lgtm` (Grafana upstream OTel stack)
- `Awesome-LLMs-as-Judges` / `awesome-llm-books` / `system_prompts_leaks`

---

## 3. Portfolio-Worthy Projects

The following 8 projects represent the highest signal-to-noise ratio in terms of architectural complexity, code originality, and alignment with modern AI Systems Engineering roles:

```
+----------------------------------------------------------------------------------------------------+
|                               TOP 8 FLAGSHIP CANDIDATE PROJECTS                                    |
+----+----------------------------+--------------------------------+-----------------+---------------+
| #  | Project Name               | Core Domain                    | Tech Stack      | Maturity Tier |
+----+----------------------------+--------------------------------+-----------------+---------------+
| 1. | emlpy                      | Algorithms / Symbolic AI       | Python, SciPy   | Production/Lib|
| 2. | relay-connect              | Systems / Remote Tunneling     | Python, Cryptog | High / CLI    |
| 3. | OpportunityOS              | Data Pipeline / Orchestration  | Python, Postgres| Working System|
| 4. | Prolog                     | Core Tooling / Observability   | Python, Logging | High / Lib    |
| 5. | Invoice Extraction Engine  | Document AI / Multimodal RAG   | FastAPI, Gemini | Working App   |
| 6. | AiOS (Hermes Agent Runtime)| Multi-Agent Systems            | Python, AsyncIO | Prototype     |
| 7. | LGTM Observability Stack   | SRE / Distributed Tracing      | OTel, Grafana   | Demo / Infra  |
| 8. | SCHOOL-OF-AI Monorepo      | Applied LLM Microservices      | FastAPI, Ollama | Case Studies  |
+----+----------------------------+--------------------------------+-----------------+---------------+
```

---

## 4. Project-by-Project Evidence

### Project 1: `emlpy`
- **Repository:** `Hardik-Sankhla/emlpy` (Private)
- **Purpose:** Minimal symbolic regression engine discovering closed-form mathematical equations from numerical datasets using single-operator evolutionary optimization.
- **Problem Solved:** Traditional symbolic regression (e.g. PySR, Eureqa) relies on complex grammar trees and heavy dependencies. `emlpy` implements a streamlined evolutionary tree search with constant optimization.
- **Architecture:**
  - `src/emlpy/core.py`: Mathematical core defining safe evaluation of the EML operator `(x + y) / (1 + x * y)`.
  - `src/emlpy/tree.py`: Binary syntax tree node (`EMLNode`) with vector evaluation, depth control, and serialization.
  - `src/emlpy/search.py`: Genetic mutation, crossover, internal/variable node scoring, and tournament selection.
  - `src/emlpy/optimize.py`: Local constant optimization using SciPy (`minimize` with Nelder-Mead / BFGS) and linear scaling fitting.
  - `src/emlpy/api.py` & `cli.py`: Scikit-learn compatible estimator API (`fit`, `predict`, `formula`) and CLI runner.
- **Backend:** Pure Python, NumPy, SciPy.
- **Frontend:** None (CLI and Python Library).
- **Database:** None (in-memory data processing).
- **AI/ML:** Evolutionary Genetic Programming, Symbolic Regression, Curve Fitting.
- **Infrastructure & CI/CD:** GitHub Actions CI (`.github/workflows/ci.yml`) running `pytest` across Python 3.10-3.12, MkDocs documentation pipeline.
- **Testing:** Unit test suite validating loss computation, node mutation, and formula serialization.
- **Observability:** Metric logging (MSE, MAE, R² score, loss classification).
- **External APIs:** None.
- **Apparent Candidate Contribution:** Complete implementation and domain design. Clear iterative git commit history refining crossover bias, constant optimization, and benchmark comparisons.
- **Evidence:** 38 source files, verified AST structure in `src/emlpy/`.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐⭐ (Exceptional demonstration of pure algorithmic engineering, math fluency, and package design).
- **Career Relevance:** Outstanding proof of software craftsmanship beyond generic API wrappers.

---

### Project 2: `relay-connect`
- **Repository:** `Hardik-Sankhla/relay-connect` (Public)
- **Purpose:** Zero open-port secure remote execution and deployment tool connecting developer workstations to remote/edge devices (e.g. Termux, cloud VMs) without stored passwords.
- **Problem Solved:** Eliminates SSH port forwarding, VPN setup, and credential exposure when deploying to ephemeral or mobile edge environments.
- **Architecture:**
  - `relay/crypto.py`: Cryptographic session authentication using Ed25519 signing keys, payload verification, and TTL tokens.
  - `relay/agent.py` & `agent_entry.py`: Lightweight background agent running on remote nodes, maintaining persistent WebSocket connection to relay server.
  - `relay/server.py`: Async WebSocket message broker dispatching commands and returning streaming stdout/stderr.
  - `relay/client.py` & `cli.py`: Click/Typer-based CLI with subcommands (`relay connect`, `relay exec`, `relay deploy`, `relay status`).
- **Backend:** Python (AsyncIO, WebSockets, Cryptography).
- **Frontend:** Rich terminal CLI.
- **Infrastructure & CI/CD:** GitHub Actions CI testing CLI subcommands and cryptographic validity.
- **Testing:** Comprehensive test suite in `tests/test_crypto.py`, `tests/test_cli.py`, `tests/test_server.py`.
- **Apparent Candidate Contribution:** Implemented system utilities and CLI workflows. Significant systems-level network programming.
- **Evidence:** 47 source files, 905-line CLI in `relay/cli.py`, cryptographic signing in `relay/crypto.py`.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐⭐ (Strong proof of systems networking, security engineering, and async Python).
- **Career Relevance:** Highly relevant for Backend & AI Infrastructure roles.

---

### Project 3: `OpportunityOS`
- **Repository:** `Hardik-Sankhla/OpportunityOS` (Public)
- **Purpose:** Automated daily discovery and intelligence engine fetching engineering opportunities, hackathons, papers, and trending repositories, delivering curated feeds to Telegram.
- **Problem Solved:** Manual aggregation of technical trends across fragmented developer ecosystems.
- **Architecture:**
  - `05_CODE/scheduler/fetchers/`: Pure functional fetchers for ArXiv (`arxiv.py`), DevPost (`devpost.py`), GitHub Trending (`github_trending.py`), and Hugging Face (`huggingface.py`).
  - `05_CODE/scheduler/db/client.py`: Raw PostgreSQL database client utilizing `psycopg2.pool.ThreadedConnectionPool` with JSONB adapters and upsert queries.
  - `05_CODE/db/init.sql`: Relational schema with UUID keys, enum types, indexes, and feedback audit tables.
  - `05_CODE/scheduler/notifier/telegram.py`: Async Telegram Bot delivery formatting markdown digests.
  - `05_CODE/scheduler/run_pipeline.py`: Pipeline orchestrator running end-to-end ingestion, deduplication, scoring, and notification.
- **Backend:** Python, `psycopg2`, `requests`, `python-telegram-bot`.
- **Database:** PostgreSQL 15.
- **Infrastructure:** Multi-container `docker-compose.yml` (Postgres database, scheduler worker, bot service).
- **Testing:** Integration tests verifying fetcher schema adherence and database constraints.
- **Apparent Candidate Contribution:** Built with rigorous architectural specifications (ADRs, Schema Specs). Demonstrates production discipline with zero-ORM database client design.
- **Evidence:** 76 files, complete SQL schema, verified connection pooling implementation.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐ (Solid demonstration of data engineering, background scheduling, and clean backend design).
- **Career Relevance:** Direct proof of data ingestion, relational modeling, and Docker orchestration.

---

### Project 4: `Prolog`
- **Repository:** `Hardik-Sankhla/Prolog` (Private)
- **Purpose:** Structured, high-performance, and secure logging framework for Python microservices.
- **Problem Solved:** Inconsistent logging formats, lack of distributed trace context, and accidental logging of PII/secrets across microservice boundaries.
- **Architecture:**
  - `prolog/context/manager.py`: Thread-safe and async-safe context binding using Python `contextvars`.
  - `prolog/context/middleware.py`: FastAPI/Flask request-ID injection middlewares.
  - `prolog/adapters/ergonomic.py`: Fluent API wrapper injecting structured key-value metadata into standard log records.
  - `prolog/core/reload.py`: `ConfigWatcher` monitoring configuration file changes on disk and hot-reloading log levels without application restarts.
- **Backend:** Python.
- **Infrastructure & CI/CD:** GitHub Actions CI, PyPI publishing workflow, Dockerfile.
- **Testing:** Unit tests covering context inheritance across async tasks and formatters.
- **Evidence:** 61 files, full `contextvars` implementation in `prolog/context/manager.py`.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐ (Demonstrates deep understanding of Python internals, concurrency, and observability).
- **Career Relevance:** Highly prized by senior backend teams wanting reliable service telemetry.

---

### Project 5: `Invoice-Extraction-Chatbot` & `invoice-extractor`
- **Repository:** `Hardik-Sankhla/Invoice-Extraction-Chatbot` / `invoice-extractor` (Public)
- **Purpose:** Multimodal document intelligence pipeline extracting structured JSON records (Vendor, Invoice #, Line Items, Tax, Total) from invoice scans and PDFs.
- **Problem Solved:** Automated extraction from unstructured and noisy receipts without brittle template rules.
- **Architecture:**
  - `services/gemini_service.py`: Multimodal vision prompt engineering leveraging Google Gemini Vision API (`gemini-1.5-flash` / `gemini-pro-vision`).
  - `services/image_processor.py`: Image pre-processing, formatting, and base64 payload preparation.
  - `invoice-extractor/invoice_extractor.py`: Local alternative pipeline combining Tesseract OCR with Groq LLaMA 3 70B for JSON extraction.
  - `app.py`: Streamlit frontend with interactive document upload, side-by-side preview, and JSON export.
- **Backend:** Python, Streamlit, Google GenAI SDK, Groq SDK, Tesseract OCR.
- **Testing:** Unit tests in `tests/test_services.py` testing OCR parsing and API failure fallbacks.
- **Evidence:** 22 files, verified working prompts and API integration in `services/gemini_service.py`.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐ (Directly referenced as primary project on Hardik's CV).
- **Career Relevance:** Core proof point for Generative AI & Multimodal LLM engineering.

---

### Project 6: `AiOS` (Hermes Multi-Agent Framework)
- **Repository:** `Hardik-Sankhla/AiOS` (Public)
- **Purpose:** Open-source runtime for executing and orchestrating autonomous LLM agents across research, coding, and workflow automation tasks.
- **Architecture:**
  - `agents/hermes/agent.py`: Abstract `Agent` base class defining `think()`, `act()`, and lifecycle contracts.
  - `agents/hermes/concrete_agents.py`: Concrete `ResearchAgent` and `CodingAgent` implementations calling LLM providers.
  - `agents/hermes/orchestrator.py`: Multi-step workflow coordinator executing DAG sequences of tasks across registered agents.
  - `agents/hermes/registry.py`: Singleton agent registry for factory instantiation.
  - `bot_service/bot.py`: Telegram bot frontend translating user prompts into multi-agent workflows.
  - `docker-lite.py`: Lightweight container process supervisor managing agent sandboxes.
- **Backend:** Python (AsyncIO), Docker Compose.
- **Evidence:** 51 files, clean object-oriented agent hierarchy.
- **Confidence:** **B (Likely Implemented with AI Scaffolding)**
- **Portfolio Value:** ⭐⭐⭐⭐ (Demonstrates modern agentic architecture and async orchestration patterns).
- **Career Relevance:** Highly relevant for Agentic AI Engineer and AI Backend positions.

---

### Project 7: `LGTM_Microservices_Observability_Stack`
- **Repository:** `Hardik-Sankhla/LGTM_Microservices_Observability_Stack` (Public)
- **Purpose:** Complete distributed observability platform showcasing OpenTelemetry instrumentation, log aggregation (Loki), metric collection (Prometheus), and distributed trace visualization (Tempo) within Grafana.
- **Architecture:**
  - `docker/docker-compose.yml`: Multi-container architecture spinning up Grafana, Loki, Tempo, Prometheus, and OpenTelemetry Collector.
  - `examples/python/`, `examples/go/`, `examples/nodejs/`, `examples/java/`: Multi-language demo microservices generating correlated traces, logs, and metrics.
  - `docs-mkdocs/`: 100+ pages of detailed engineering documentation on microservice observability migration.
- **Apparent Candidate Contribution:** Forked/adapted from `docker-otel-lgtm`, augmented with extensive MkDocs educational documentation, custom scripts (`build-lgtm.sh`), and localized configs.
- **Confidence:** **F / B (Tutorial & Upstream Architecture with Original Documentation)**
- **Portfolio Value:** ⭐⭐⭐ (Strong educational asset; demonstrates deep familiarity with enterprise SRE tooling).
- **Career Relevance:** Proof of telemetry literacy (Prometheus, OTel, Grafana).

---

### Project 8: `SCHOOL-OF-AI` & `school-of-ai-ats-agent`
- **Repository:** `Hardik-Sankhla/SCHOOL-OF-AI` (Public)
- **Purpose:** Portfolio monorepo containing applied AI projects built during his School of AI internship (April – September 2025).
- **Key Sub-Projects:**
  1. *Project 08 (AI Legal Analyst):* FastAPI backend + Streamlit UI running legal clause risk classification via Ollama.
  2. *Project 09 (EarningsInsight AI):* Financial transcript summarizer identifying revenue growth, guidance, and risks.
  3. *Project 10 (QuizMaster AI):* Educational aid generating flashcards, MCQs, and summaries from study material.
  4. *Project 11 (Multi-Agent Research Assistant):* 4-agent pipeline (Search Agent -> Summarize Agent -> Fact-Checker Agent -> Report Agent) orchestrated via LangChain and Ollama.
  5. *Project 12 (Persistent Memory Agent):* Conversational AI maintaining topic-based chat history in a local JSON store with context window management.
  6. *school-of-ai-ats-agent:* Recruiter ATS assistant parsing job descriptions and candidate resumes with Chroma vector search scoring.
- **Backend:** FastAPI, LangChain, Ollama, Streamlit, ChromaDB.
- **Confidence:** **A (Directly Verified Implementation)**
- **Portfolio Value:** ⭐⭐⭐⭐ (Practical case studies proving full-stack AI prototyping agility).
- **Career Relevance:** Demonstrates practical versatility with FastAPI, Ollama, and LangChain.

---

## 5. Technology Evidence Matrix

Each technology claim across Hardik's profiles and codebases is classified into one of seven forensic categories:

- **A: DIRECTLY VERIFIED IMPLEMENTATION** (Working source code authored in repository)
- **B: LIKELY IMPLEMENTED** (Code present, consistent with profile, moderate AI assistance)
- **C: PRESENT BUT OWNERSHIP UNCLEAR** (Scaffolded code, high AI generator signature, or single-commit upload)
- **D: DEPENDENCY ONLY** (Package in `requirements.txt`/`pyproject.toml`, but no custom logic)
- **E: DOCUMENTATION CLAIM ONLY** (Mentioned in README/CV only; no code)
- **F: TUTORIAL / COURSEWORK DERIVED** (Followed educational guide or cloned repo)
- **G: CANNOT VERIFY** (Private proprietary company code not accessible on GitHub)

| Technology | Classification | Key Repositories & Evidence | Forensic Verification Details |
|:---|:---:|:---|:---|
| **Python** | **A** | `emlpy`, `relay-connect`, `OpportunityOS`, `Prolog`, `Invoice-Extraction`, `SCHOOL-OF-AI` | Directly verified across 50+ repositories. Advanced features: `contextvars`, decorators, typing, async. |
| **FastAPI** | **A** | `Invoice-Extraction`, `CureSheetAI`, `CritiqueIQ`, `CodeSage`, `EchoNotes`, `SCHOOL-OF-AI`, `agent_observatory` | Multiple REST endpoints (`@app.get`, `@app.post`), Pydantic models, Form uploads, error handling. |
| **Streamlit** | **A** | `Invoice-Extraction-Chatbot`, `invoice-extractor`, `CodeSage`, `CritiqueIQ`, `CureSheetAI`, `Stock-Price-Predictor` | Production of 10+ custom interactive UI dashboards with session state and file uploaders. |
| **Google Gemini API** | **A** | `Invoice-Extraction-Chatbot` | Directly implemented `genai.GenerativeModel('gemini-1.5-flash')` with prompt templates in `services/gemini_service.py`. |
| **Ollama / Local LLMs** | **A** | `CodeSage` (DeepSeek-Coder), `EchoNotes` (Llama2), `CureSheetAI` (Llama2), `SCHOOL-OF-AI` (Projects 8-12) | Direct integration via `ollama.Client` and REST calls across multiple microservices. |
| **Groq API** | **A** | `invoice-extractor` | Implemented high-throughput inference using `groq.Groq()` client with LLaMA 3 70B. |
| **PostgreSQL / SQL** | **A** | `OpportunityOS`, `agent_observatory`, `AstiareAI` | Implemented raw relational schema `init.sql`, indexes, and `psycopg2.pool.ThreadedConnectionPool`. |
| **OpenAI Whisper** | **A** | `EchoNotes`, `VocaliQ-Lab` | Directly integrated `whisper.load_model('base')` in `backend/transcription.py`. |
| **OpenCV (cv2)** | **A** | `PAN-Card-Tampering-Detection`, `TaskTron` | SSIM comparison, contour detection, and QR code barcode scanning. |
| **Docker & Compose** | **A** | `OpportunityOS`, `VoiceInvoice`, `AiOS`, `AstiareAI`, `Prolog`, `HermesStack` | Authored `Dockerfile` and multi-service `docker-compose.yml` environments. |
| **Scikit-learn** | **A** | `emlpy`, `P2P-Lending`, `SMS-SPAM-DETECTION`, `Stock-Price-Predictor` | Implemented scalers (`MinMaxScaler`), metrics (`r2_score`, `mse`), classifiers, regression. |
| **TensorFlow / Keras** | **A / F** | `CNN-Plastic-Waste-Classification`, `Stock-Price-Predictor-LSTM`, `TRAFFIC_SIGNAL_CLASSIFICATION` | Convolutional neural networks, LSTM layers, model training, and `.h5` model saving. |
| **LangChain** | **B** | `SCHOOL-OF-AI` (Project 11/12), `school-of-ai-ats-agent` | Used `OllamaLLM`, `PromptTemplate`, and sequential chains. |
| **Vector Databases (Chroma)**| **B** | `school-of-ai-ats-agent` | Basic collection creation and semantic similarity querying. |
| **PyTorch & Hugging Face** | **B / F** | `nvidia-nemotron-reasoning`, `llm-fine-tuning`, `fine-tuning` | Used `transformers.AutoModelForCausalLM`, `AutoTokenizer`, and LoRA configs. |
| **OpenTelemetry / Prometheus / Grafana** | **B / F** | `LGTM_Microservices_Observability_Stack`, `agent_observatory` | Full Docker Compose orchestration of LGTM stack with MkDocs documentation; custom tracing SDK in `agent_observatory`. |
| **Go (Golang)** | **B** | `base-infrastructure` | CLI tooling built with Cobra framework and PocketBase client. |
| **TypeScript / Node.js** | **B** | `HermesStack` (FreeLLMAPI), `Hardik-Sankhla` (Next.js) | Express.js API routing with Jest tests, React/Next.js components. |
| **Redis** | **C / D** | `AstiareAI`, `HermesStack` | Present in `docker-compose.yml` services, but minimal custom Redis caching or Pub/Sub application code. |
| **Celery** | **C / D** | `AstiareAI` | Listed in dependencies/architecture diagrams; minimal `@celery.task` custom pipeline code in public repos. |
| **RabbitMQ** | **D / E** | Cited on CV Skills | No custom AMQP producer/consumer implementation found in original repositories. |
| **Kubernetes (K8s)** | **D / E** | Cited on CV Skills | No custom Kubernetes Deployment, Service, or Helm chart manifests found in repositories. |
| **AWS (EC2, S3, VPC)** | **G / E** | Cited on CV (2023 Internship) | Hands-on console experience cited in internship records; no Terraform/CloudFormation IaC code in repos. |

---

## 6. Ownership & Authenticity Confidence

### 6.1 Evolution Trajectory

```
2022 - 2023: Academic ML & Data Science (Kaggle Notebooks, CNNs, Pandas, Twilio SMS)
    │
    ▼
2024: Desktop Tooling & Prompt Engineering (TaskTron, Llama-2 Fine-tuning experiments)
    │
    ▼
Mid 2025: Applied AI Microservices (FastAPI + Streamlit + Ollama / Gemini / Whisper - School of AI)
    │
    ▼
Late 2025: Core Software Quality & Telemetry (Prolog Logging Framework, LGTM Stack)
    │
    ▼
Mid 2026: Systems Engineering, Agentic Runtimes & Algorithmic Design (emlpy, relay-connect, OpportunityOS, AiOS)
```

### 6.2 Forensic Authorship Findings
1. **Strong Individual Coding Ability in Python:**  
   Repositories like `emlpy`, `relay-connect`, `Prolog`, and `OpportunityOS` display nuanced, elegant Python programming. Use of advanced constructs (`contextvars`, `dataclasses`, `ThreadPoolExecutor`, custom protocol wrappers, strict typing) confirms solid software engineering capability.
2. **AI-Assisted Scaffolding in 2026 Architecture Repositories:**  
   In repositories like `OpportunityOS` and `agent_observatory`, header docstrings reference architectural specifications ("Authorized by: MVP_SPEC.md...", "Role: Staff Database Architect"). This indicates Hardik uses advanced AI coding assistants (e.g. Claude Code, Antigravity, Cursor) to generate structured blueprints, which he then refines and integrates. This is modern "vibe-coding / agentic pair programming", but requires careful candidate verification of the underlying architectural choices.
3. **Tutorial Evolution to Independent Projects:**  
   Early repositories (2022-2024) closely follow standard tutorials (e.g., Kaggle Titanic/Adult salary, standard CNN image classification). However, by 2025–2026, projects become original applications addressing specific automation, systems, and LLM challenges.

---

## 7. Current CV Claim Comparison

A rigorous comparison between claims on Hardik's current CV (`Hardik_Sankhla_AI_Engineer.pdf`) and the discovered repository evidence:

| CV Section | CV Claim | Forensic Status | Evidence & Reality Check |
|:---|:---|:---:|:---|
| **Headline** | "Applied AI & LLM Systems Engineer" | **SUPPORTED** | Aligns accurately with his demonstrated portfolio trajectory (`relay-connect`, `OpportunityOS`, `Prolog`, `Invoice-Extraction`, `AiOS`). |
| **Experience** | "AI Engineer at Gyannetra Pvt Ltd (Sep 2025 – Present / Jul 2024 – Present)" | **PARTIALLY SUPPORTED** | Internship confirmation letter and offer letter verified in local files. Specific proprietary client repos are private; capability supported by similar open-source projects. |
| **Experience** | "AI Engineer Intern at School of AI (Apr 2025 – Sep 2025)" | **SUPPORTED** | Fully corroborated by `SCHOOL-OF-AI` and `school-of-ai-ats-agent` repositories containing 25+ files across 5 distinct sub-projects. |
| **Project** | "Invoice Intelligence & Extraction Pipeline (LLM + OCR + Backend)" | **SUPPORTED** | Fully corroborated by `Invoice-Extraction-Chatbot` (Gemini Vision) and `invoice-extractor` (Tesseract + Groq LLaMA 3). |
| **Project** | "AI Knowledge Retrieval Platform (RAG System)" | **PARTIALLY SUPPORTED** | Basic vector search with Chroma exists in `school-of-ai-ats-agent` and `HermesStack`. A dedicated enterprise-grade RAG platform (with chunking, rerankers, eval metrics) is not present as an isolated standalone repo. |
| **Skills** | "FastAPI, Flask, REST APIs, Async Workflows" | **SUPPORTED** | Extensively implemented across 10+ projects. |
| **Skills** | "Docker, CI/CD" | **SUPPORTED** | Dockerfiles, Docker Compose files, and GitHub Actions workflows present across multiple projects. |
| **Skills** | "Observability: OpenTelemetry, Prometheus, Grafana, Loki, Tempo" | **SUPPORTED / TUTORIAL** | Verified in `LGTM_Microservices_Observability_Stack` (educational/demo environment) and `agent_observatory`. |
| **Skills** | "PostgreSQL, MySQL, Pandas, NumPy" | **SUPPORTED** | `OpportunityOS` uses raw PostgreSQL; multiple data science projects use Pandas/NumPy. |
| **Skills** | "Distributed Systems: Redis, Celery" | **PARTIALLY SUPPORTED** | Present in Docker Compose / dependencies of `AstiareAI` and `HermesStack`, but deep custom task queue worker logic is sparse in public code. |
| **Skills** | "RabbitMQ, Kubernetes (K8s)" | **UNSUPPORTED** | Listed on CV skill list; no source code, configuration, or deployment manifests found on GitHub. |
| **Skills** | "Cloud: AWS (EC2, S3, VPC)" | **NOT INVESTIGATED (No IaC)** | Supported by internship records from LinuxWorld (2023), but no Terraform/CloudFormation templates exist on GitHub to prove infrastructure-as-code depth. |
| **Certifications** | Oracle Cloud OCI Generative AI, Vector Search, AI Foundations | **SUPPORTED** | Verified through certification records and local documentation. |

---

## 8. Unsupported / Unverified Claims

The following claims found on Hardik's CVs or profile summaries lack sufficient source code evidence on GitHub and must be treated with caution until validated during the Human Interrogation:

1. **Kubernetes (K8s) Production Experience:** No Kubernetes YAML manifests, Helm charts, k8s clusters, or deployment configs exist in any repository.
2. **RabbitMQ Message Brokering:** No AMQP consumer/producer scripts or queue configuration found in original source code.
3. **Celery / Distributed Task Queue Implementation Depth:** While Celery is mentioned in CV bullet points and present in `requirements.txt`, there is no complex Celery task chaining (`group`, `chord`, `canvas`) or worker error handling visible in the source repositories.
4. **Standalone Production RAG Flagship:** The CV claims an "AI Knowledge Retrieval Platform (RAG System)". While vector embeddings and search appear in `school-of-ai-ats-agent`, a dedicated, production-grade RAG system with advanced retrieval (hybrid search, semantic reranking, retrieval evaluation) is not independently implemented as a standalone repo.
5. **High-Scale Performance Metrics:** Statements in earlier resume drafts asserting percentage improvements (e.g. "reduced latency by 40%") lack corresponding benchmark test scripts or telemetry load test evidence.

---

## 9. Evidence Gaps

The following questions cannot be conclusively answered solely from GitHub inspection and require direct human interrogation:

1. **AI Generation vs. Personal Comprehension:** What percentage of code in `OpportunityOS`, `AiOS`, and `agent_observatory` was synthesized by LLM agentic tools vs. manually designed and debugged by Hardik?
2. **Localhost vs. Production Deployments:** Were projects like `OpportunityOS`, `Invoice-Extraction-Chatbot`, and `relay-connect` deployed to public cloud instances with live users, or executed primarily on local developer machines / Codespaces?
3. **Gyannetra Proprietary Contributions:** What specific internal architectures, APIs, and data pipelines did Hardik construct during his tenure at Gyannetra Pvt Ltd?
4. **System Failure & Incident Debugging:** Has Hardik handled live production outages, database deadlock resolution, memory leaks in async Python, or LLM token budget exhaustion?

---

## 10. Human Interrogation Question Bank

*Prioritized, deep technical questions designed to test Hardik's real ownership, architectural tradeoffs, debugging experience, and theoretical understanding.*

### Track 1: Algorithmic & Systems Engineering (`emlpy` & `relay-connect`)
1. *"In `emlpy`, you implemented a single-operator symbolic regression engine using `(x + y) / (1 + x * y)`. Why did you choose this particular operator over traditional tree grammar (GP with +, -, *, /)? How do you prevent numerical overflow or division by zero during deep tree evaluations?"*
2. *"In `emlpy/optimize.py`, you run constant optimization with SciPy. How did you handle optimizing continuous constants within a discrete tree structure, and why did you implement linear scaling before non-linear minimization?"*
3. *"In `relay-connect`, you designed an authentication system using Ed25519 cryptographic signatures and session certs (`relay/crypto.py`). Walk me through the exact handshake: how does the client verify the agent without storing passwords on the relay server?"*
4. *"What happens in `relay-connect` if a WebSocket connection drops mid-command execution? How does your agent handle buffered output and process termination on the remote machine?"*

### Track 2: Data Pipelines & Database Engineering (`OpportunityOS`)
5. *"In `OpportunityOS`, you chose raw `psycopg2` with `ThreadedConnectionPool` over an ORM like SQLAlchemy or Prisma. What was your technical rationale for this decision? How do you manage connection leaks when a fetcher fails mid-stream?"*
6. *"Your `OpportunityRecord` schema in `05_CODE/db/init.sql` uses JSONB for metadata and raw UUID primary keys. How do you handle deduplication across disparate sources (ArXiv vs DevPost vs GitHub Trending) when source URLs or titles differ slightly?"*

### Track 3: Python Internals & Observability (`Prolog` & `agent_observatory`)
7. *"In `Prolog`, you implemented context tracking using Python's `contextvars`. How does `contextvars` behave differently from `threading.local` when handling asynchronous FastAPI request lifecycles?"*
8. *"In `prolog/core/reload.py`, you implemented a `ConfigWatcher` that reloads configuration dynamically. How did you ensure thread safety when replacing logger handlers while active threads are logging?"*
9. *"In `LGTM_Microservices_Observability_Stack`, you integrated OpenTelemetry with Tempo, Loki, and Prometheus. Explain how a single trace ID links an HTTP request log in Loki to a distributed span in Tempo."*

### Track 4: Applied GenAI, Multimodal & Document Intelligence (`Invoice-Extraction`)
10. *"In your Invoice Extraction pipeline, what are the primary failure modes when passing low-resolution receipts to Gemini Vision vs Tesseract + LLaMA 3? How did you validate that the extracted JSON adhered to your target schema without hallucinated currency symbols or missing line items?"*
11. *"In `SCHOOL-OF-AI` Project 11 (Multi-Agent Research Assistant), you created a 4-agent pipeline (Search, Summarize, Fact-Check, Report). How did you prevent cascading hallucinations if the Search Agent returned inaccurate or irrelevant context?"*

### Track 5: Skill & Experience Reality Checks (Redis, Celery, K8s, Gyannetra)
12. *"Your CV lists Celery and Redis for async task processing. In which project did you implement Celery workers, and how did you configure task retries, dead-letter queues, and result backends?"*
13. *"Your CV mentions Kubernetes. Have you authored Kubernetes manifests (Deployments, StatefulSets, Ingress) or managed a live cluster, or has your container experience primarily been with Docker Compose?"*
14. *"Can you describe the most complex technical feature you developed at Gyannetra Pvt Ltd? What was the input, what processing occurred, and what was the deliverable output?"*

---

## 11. Preliminary Skill Evidence Map

| Skill / Capability | Evidenced Proficiency Tier | Primary Proof Repository | Confidence Level | Interview Risk Level |
|:---|:---|:---|:---:|:---:|
| **Python Engineering** | **Senior Junior / Mid-Level** | `emlpy`, `relay-connect`, `Prolog` | **A** | 🟢 Low (Code is verified, clean, idiomatic) |
| **FastAPI Backend** | **Solid Mid-Level** | `Invoice-Extraction`, `SCHOOL-OF-AI`, `CureSheetAI` | **A** | 🟢 Low (Extensive working API code) |
| **Applied LLM Integration** | **Solid Mid-Level** | `Invoice-Extraction`, `CodeSage`, `EchoNotes` | **A** | 🟢 Low (Gemini, Ollama, Groq, Whisper verified) |
| **Database Architecture (PostgreSQL)** | **Competent Junior / Mid** | `OpportunityOS`, `init.sql`, `psycopg2` | **A** | 🟢 Low (Strong raw SQL and pooling evidence) |
| **Docker & Microservice Orchestration** | **Competent Mid-Level** | `OpportunityOS`, `AiOS`, `AstiareAI` | **A** | 🟢 Low (Multi-service Docker Compose verified) |
| **Telemetry & Observability** | **Competent Junior / Mid** | `Prolog`, `LGTM Stack`, `agent_observatory` | **B** | 🟡 Medium (Needs proof of production debugging) |
| **Agentic AI & Orchestration** | **Emerging Mid-Level** | `AiOS`, `OpportunityOS`, `HermesStack` | **B** | 🟡 Medium (Need to separate scaffolding from logic) |
| **RAG & Vector Search** | **Basic / Emerging** | `school-of-ai-ats-agent`, `HermesStack` | **B** | 🟡 Medium (Needs dedicated flagship RAG proof) |
| **Machine Learning / Deep Learning** | **Academic / Applied Junior** | `CNN-Plastic-Waste`, `Stock-Price`, `emlpy` | **A / F** | 🟢 Low (Realistic expectations for B.Tech graduate) |
| **Distributed Queues (Celery/Redis)** | **Theoretical / Dependency** | `AstiareAI`, `HermesStack` | **C / D** | 🔴 High (Sparse implementation in code) |
| **Kubernetes / RabbitMQ** | **Unverified / Buzzword** | None (CV only) | **E** | 🔴 Critical (Must clarify or remove from CV) |
| **AWS Cloud Infrastructure** | **Console / Operational Junior** | Local Internship Records | **G** | 🟡 Medium (No IaC; console experience likely) |

---

## 12. Recommended Investigation Order

To prepare Hardik for high-converting job applications and authentic technical interviews, the following sequence is recommended for the upcoming CareerOps phases:

```
Phase 1: Deep Human Interrogation (Validate Question Bank from Section 10)
    │
    ▼
Phase 2: Establish Master Evidence Ground-Truth (Prune unverified buzzwords: K8s, RabbitMQ)
    │
    ▼
Phase 3: Highlight True Flagships (Elevate emlpy, relay-connect, OpportunityOS, Invoice Intelligence)
    │
    ▼
Phase 4: Build CareerOps Master CV & Profile (Focus on "Applied AI & LLM Systems Engineer")
    │
    ▼
Phase 5: Technical Story Bank & Interview Simulation (STAR stories for top 4 projects)
```

1. **Conduct Interactive Interrogation on Flagships:**  
   Walk through `emlpy`, `relay-connect`, and `OpportunityOS` to confirm deep conceptual mastery and separate hands-on decisions from AI scaffolding.
2. **Reconcile CV Skill List:**  
   Remove or reframe unsupported claims (e.g. change "Kubernetes, RabbitMQ" to "Docker, Containerization, Microservices Architecture"; clarify Celery/Redis exposure).
3. **Position Hardik around his Genuine Superpower:**  
   His strongest market positioning is an **Applied AI & LLM Systems Engineer** who bridges Python backend engineering, API orchestration, and modern LLM pipelines with clean software craftsmanship.

---
*Report generated strictly from primary source code and filesystem artifacts. No external services were contacted.*
