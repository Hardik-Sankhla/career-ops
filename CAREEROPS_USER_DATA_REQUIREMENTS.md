# CareerOps User Data Requirements

Based on an inspection of the CareerOps architecture (`DATA_CONTRACT.md`, `AGENTS.md`) and the current state of `D:\Career\career-ops`, the following establishes the exact data requirements for initializing the system.

## 1. Required Information

To fully activate the CareerOps pipeline, the following 4 core files must be present in the User Layer:

- **`cv.md`**: Master resume content.
- **`config/profile.yml`**: Personal identity, location/timezone, compensation range, and spend tier.
- **`modes/_profile.md`**: Target archetypes, career narrative, and strategic targets.
- **`portals.yml`**: Target companies for automated scanning.

## 2. Already Verified Information

Based on `CAREER_EVIDENCE_PROJECT_AUDIT.md`, the following has been confirmed via forensic inspection and can be confidently used to populate the system:

- **Identity**: Hardik Sankhla
- **Degree**: Bachelor of Technology, Computer Science & Engineering (Data Science), Bikaner Technical University.
- **Technical Skills (Direct Implementation Verified)**:
  - Python, FastAPI, Streamlit
  - PostgreSQL, SQLite
  - Generative AI & Multimodal LLMs (Google Gemini Vision API, LLaMA 3, Ollama, Whisper, DeepSeek-Coder)
  - OpenCV, Tesseract OCR
  - Docker & Docker Compose
  - Systems Engineering (WebSockets, AsyncIO, Cryptography, contextvars)
- **Flagship Projects**:
  - `emlpy` (Algorithmic / Symbolic Regression Engine)
  - `relay-connect` (Zero open-port remote access agent)
  - `OpportunityOS` (Data Pipeline / PostgreSQL)
  - `Prolog` (Structured Logging Framework)
  - `Invoice-Extraction-Chatbot` (Multimodal Document Intelligence)

## 3. Partially Verified Information

- **Experience**: Gyannetra Pvt Ltd (AI Engineer / AI Engineer Intern) and School of AI. The general technology stacks (FastAPI, LLMs) are confirmed, but proprietary impact metrics and precise internal architectures require corroboration.
- **Agentic Systems**: AiOS and HermesStack show advanced multi-agent architectures, but the boundary between AI-generated scaffolding and manually engineered logic needs clarification.
- **Observability**: LGTM Stack implementation is verified as an educational/demo environment; production-scale debugging experience is partially verified.

## 4. Missing Information

Currently, ALL 4 required user files are completely missing from the filesystem:
- `cv.md` does not exist.
- `config/profile.yml` is missing (only `profile.example.yml` exists).
- `modes/_profile.md` is missing.
- `portals.yml` is missing.

## 5. Information Requiring Direct User Confirmation

Before we can generate the missing files, the user must confirm:

1. **Exact Responsibilities at Gyannetra Pvt Ltd**: What specific pipelines, APIs, or data models were built during the paid internship?
2. **Target Roles**: Which archetypes are we prioritizing? (e.g., Applied AI Engineer, AI/LLM Systems Engineer, Backend Engineer).
3. **Compensation & Location Parameters**: What is the target salary range, preferred location(s), timezone, and remote vs. on-site preference?
4. **Deal-breakers**: Are there any hard constraints (e.g., tech stacks to avoid, company sizes to avoid)?
5. **Resume Pruning**: Permission to remove unsupported claims (e.g., Kubernetes, RabbitMQ) and replace them with verified systems engineering skills.
