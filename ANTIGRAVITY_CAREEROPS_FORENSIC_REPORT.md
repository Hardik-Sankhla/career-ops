# Antigravity CareerOps Forensic Report

## 1. Executive Summary

This forensic investigation establishes the technical ground truth for Hardik Sankhla's CareerOps system. The objective is to ensure that all career evidence, CV claims, and targeting parameters are based on verifiable repository reality rather than aspirational assumptions. 

The investigation confirms that CareerOps is an advanced, local-first, agent-agnostic pipeline relying heavily on a strict separation of User and System files. While Hardik's technical foundation in Python, FastAPI, GenAI, and Systems Engineering is strong and well-evidenced by flagship projects like `emlpy` and `relay-connect`, critical configuration files within CareerOps remain uninitialized. Furthermore, certain CV claims (Kubernetes, RabbitMQ) lack source code evidence and require human validation.

## 2. CareerOps Architecture

CareerOps is built on a flat-root structure consisting of ~70 Node.js scripts (`*.mjs`) and Markdown prompt logic (`modes/*.md`). 
- **Discovery**: `scan.mjs` polls public ATS APIs (zero-token).
- **Evaluation**: `oferta.md` provides A-G evaluation blocks, scored via `_shared.md`.
- **Generation**: `generate-pdf.mjs` uses Playwright to render HTML templates into ATS-safe PDFs.
- **Tracking**: `data/applications.md` is the canonical tracker, updated atomically via `set-status.mjs`.

## 3. User/System Data Boundary

The repository enforces a rigid, uncompromising data contract:
- **System Layer (Auto-Updatable)**: Includes `modes/*.md` (except profiles), `*.mjs` scripts, `templates/`, and `batch/`.
- **User Layer (Never Auto-Updated)**: Includes `cv.md`, `config/profile.yml`, `modes/_profile.md`, `modes/_custom.md`, `portals.yml`, and all directories under `data/`, `reports/`, and `output/`.
The updater (`update-system.mjs`) strictly respects this boundary.

## 4. Agent Integration Architecture

CareerOps is entirely agent-agnostic. It does not hardcode API keys for a specific model; instead, it relies on the user's local AI coding CLI to execute the `.md` files as instructions. The LLM reads the modes, merges them with the user's CV and profile, and outputs the required artifacts.

## 5. Antigravity Integration

Antigravity integrates via the open agent skill standard. The skill definition is located at `.antigravitycli/skills/career-ops/SKILL.md`. This router maps user intents (e.g., "evaluate this JD", "scan for jobs", "track applications") to the corresponding execution modes in CareerOps, injecting the necessary context (`_shared.md`, `_profile.md`, etc.) before execution.

## 6. Hermes Integration Requirements

Hermes, acting as the overarching orchestrator, must interact with CareerOps by:
1. Orchestrating the execution of Antigravity CLI commands corresponding to CareerOps modes.
2. Reading state from `data/applications.md` and evaluation results from `reports/`.
3. Adhering to the data contract by NEVER directly modifying System Layer files.
4. Ensuring human-in-the-loop review before any external submissions.

## 7. Project Inventory

Hardik's GitHub profile contains 110 repositories (75 Original Public, 14 Original Private, 21 Forks). Functional breakdown:
- AI/LLM Pipelines & Micro-Apps: 28
- Systems, Tooling & Observability: 14
- Agentic Runtimes & Orchestration: 8
- Deep Learning & Classical ML: 22
- Web & Knowledge Platforms: 17
- Forks & Mirrors: 21

## 8. Flagship Project Evidence

The following represent the highest signal-to-noise ratio in terms of architectural complexity:
1. **`emlpy`**: Algorithmic / Symbolic AI (Python, SciPy). Direct implementation of evolutionary tree search.
2. **`relay-connect`**: Systems / Remote Tunneling (Python, Cryptography). Zero open-port remote access agent.
3. **`OpportunityOS`**: Data Pipeline / Orchestration (Python, Postgres). Zero-ORM database client design.
4. **`Prolog`**: Core Tooling / Observability (Python, Logging). Structured logging with `contextvars`.
5. **`Invoice-Extraction-Chatbot`**: Document AI (FastAPI, Gemini, Groq). Multimodal JSON extraction.

## 9. Technical Skill Evidence Matrix

| Technology | Forensic Status | Proof Level |
|:---|:---|:---|
| **Python, FastAPI, Streamlit** | DIRECTLY VERIFIED (A) | Strong, idiomatic implementations across 50+ repos. |
| **GenAI (Gemini, Groq, Ollama)** | DIRECTLY VERIFIED (A) | Functional API integrations and prompt engineering. |
| **PostgreSQL, SQLite** | DIRECTLY VERIFIED (A) | Raw SQL schemas and connection pooling (`OpportunityOS`). |
| **Docker & Docker Compose** | DIRECTLY VERIFIED (A) | Multi-container setups for backend services. |
| **OpenTelemetry, Grafana, Loki** | LIKELY IMPLEMENTED (B) | Educational/demo environments and custom SDKs. |
| **Agentic Frameworks** | LIKELY IMPLEMENTED (B) | `AiOS` and `OpportunityOS`. Shows modern agentic architecture, likely with AI scaffolding. |
| **Redis, Celery** | DEPENDENCY ONLY (D) | Present in configurations, sparse custom logic. |
| **Kubernetes, RabbitMQ** | CANNOT VERIFY (E/G) | Listed on CV, no source code evidence found. |

## 10. Professional Experience Evidence

- **Gyannetra Pvt Ltd** (AI Engineer / Intern): Verified via internship and offer letters. Tech stack (FastAPI, LLMs, Docker) aligns with GitHub portfolio, but proprietary implementations remain opaque.
- **School of AI** (Intern): Verified via the `SCHOOL-OF-AI` monorepo containing 5 distinct microservice projects (FastAPI, LangChain, Ollama).
- **LinuxWorld / SEED Infotech**: Verified as paid industrial training.

## 11. Education Evidence

- **Degree**: Bachelor of Technology, Computer Science & Engineering (Data Science).
- **Institution**: JIET Institute of Design and Technology / Bikaner Technical University.
- **Status**: Backlogs cleared, 4th-semester result pending. (CGPA and "degree awarded" must not be claimed until final transcripts are available).

## 12. Career Identity Candidates

Based purely on empirical repository evidence, the most defensible market positioning is:
- **Applied AI Engineer** [PROVISIONAL]
- **AI/LLM Systems Engineer** [PROVISIONAL]
- **Backend Engineer (Python)** [PROVISIONAL]

## 13. Unsupported / Weak Claims

- **Kubernetes (K8s) Production Experience**: No YAML manifests or helm charts exist.
- **RabbitMQ Message Brokering**: No custom AMQP implementation found.
- **Deep Distributed Task Queues (Celery)**: Sparse evidence of complex worker chaining or retry logic.
- **Standalone Enterprise RAG Platform**: Basic vector search exists, but a dedicated, advanced RAG system is not present as a standalone flagship repo.

## 14. Evidence Gaps

1. **AI Scaffolding vs. Manual Logic**: The exact ratio of AI-generated architecture vs. manual debugging in complex projects (`OpportunityOS`, `AiOS`).
2. **Production vs. Localhost**: Extent to which systems were deployed to live environments with real traffic.
3. **Proprietary Work**: The specific engineering challenges solved at Gyannetra Pvt Ltd.

## 15. Human Interrogation Requirements

A structured interview (see `HUMAN_INTERROGATION_PLAN.md`) is required to resolve evidence gaps. It focuses on algorithmic tradeoffs (`emlpy`), architecture decisions (`relay-connect`), production debugging, and validating the proprietary work at Gyannetra.

## 16. CareerOps Files Still Missing

The system is currently non-functional because the User Layer has not been initialized. The following files MUST be created:
1. `cv.md`
2. `config/profile.yml`
3. `modes/_profile.md`
4. `portals.yml`

## 17. Recommended Next Steps

1. **Conduct Human Interrogation**: Execute the `HUMAN_INTERROGATION_PLAN.md` to resolve gaps and finalize the CV narrative.
2. **Initialize User Layer**: Generate `cv.md`, `config/profile.yml`, `modes/_profile.md`, and `portals.yml` based on verified facts and the interrogation results.
3. **Prune CV Buzzwords**: Remove unsupported claims (e.g., Kubernetes, RabbitMQ) unless the candidate can rigorously defend them in the interrogation.

## 18. Files Modified

During this investigation, the following files were created:
- `CAREEROPS_USER_DATA_REQUIREMENTS.md`
- `HUMAN_INTERROGATION_PLAN.md`
- `AUDIT_VALIDATION.md`
- `ANTIGRAVITY_CAREEROPS_FORENSIC_REPORT.md` (this file)

No core system architecture files, package dependencies, or user configurations were modified.

## 19. Security Review

- No destructive operations were performed.
- No API keys or credentials were created or exposed.
- No integrations (Gmail, Calendar, plugins) were configured.
- No git commits or pushes were executed.

## 20. Git Status

The repository remains clean with respect to tracked files. The newly created audit reports appear as untracked files in the working directory. No changes have been staged or committed.
