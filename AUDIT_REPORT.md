# CareerOps v1.26.0 Repository Audit

## 1. Executive Summary
Career-ops is an AI-powered job search pipeline built on three core principles:
1. **Local-first**: Everything runs on the user's machine against local files (no cloud accounts required).
2. **AI-agnostic**: Logic resides in Markdown prompts (`modes/`) executed by various AI CLIs (Claude, Antigravity, OpenCode, Codex, etc.).
3. **Human-in-the-loop**: The system prepares materials (CVs, cover letters, evaluations) but relies on humans for the final application submission.

It enforces a strict separation between **system files** (auto-updatable logic/scripts) and **user files** (personal data/configurations).

## 2. Repository Inventory
**A. Core Source (System Layer - Immutable by user)**
- `*.mjs`: Node.js utility scripts (e.g., `scan.mjs`, `generate-pdf.mjs`, `doctor.mjs`).
- `package.json`: Defines CLI entry points and dependencies.

**B. User Configuration (User Layer - Requires modification)**
- `config/profile.yml` (from `profile.example.yml`): Identity, targeting, and compensation preferences.
- `portals.yml` (from `templates/portals.example.yml`): Target companies.
- `cv.md`: Master CV in markdown.

**C. User Data (User Layer)**
- `data/`: Append-only TSV files and markdown trackers (`pipeline.md`, `applications.md`).

**D. Skills/Workflows/Modes (System Layer)**
- `modes/*.md`: Prompt logic for operations (`scan.md`, `apply.md`, `oferta.md`), EXCEPT `_custom.md` and `_profile.md` which belong to the user.

**E. Templates/Examples (System Layer)**
- `templates/`: Base templates like `cv-template.html`, `resume-template.html`.

**F. Runtime/Generated Data (User Layer)**
- `reports/`: AI evaluation reports (`NNN-company-date.md`).
- `output/`: Generated PDFs.

**H. Integrations/Plugins (System Layer)**
- `providers/`: Job board integration scripts for `scan.mjs`.
- `plugins/`: Opt-in external integrations (Apify, Gmail, Notion).

## 3. Architecture
```text
User 
 ↓
AI Coding CLI (Antigravity / Claude / OpenCode / etc.)
 ↓
Modes / Prompts (modes/*.md) ──────► (Uses _shared.md for scoring/rules)
 ↓
Core Services (*.mjs scripts)
 │──► scan.mjs + providers/ (Discovery)
 │──► modes/oferta.md (Evaluation)
 │──► generate-pdf.mjs (PDF Generation via Playwright)
 │──► tracker.mjs (Tracking)
 ↓
Data / Reports / Output (data/, reports/, output/)
```

- **Entry Points**: CLI-specific markdown wrappers (`AGENTS.md`, `CLAUDE.md`, `.antigravitycli/skills/*`).
- **CLI Architecture**: Agent-agnostic; it expects the LLM to read the markdown modes.
- **Data Storage**: Canonical files are Markdown/TSV. SQLite (`applications.db`) is merely a derived index.
- **Browser/MCP Architecture**: Playwright is used for HTML->PDF generation (`generate-pdf.mjs`) and web extraction (`browser-extract.mjs`). MCP configures browser control for agents.

## 4. Directory/File Responsibility Map
- **`config/`**: User configuration. Contains `profile.yml` (targets, preferences) and `plugins.yml`.
- **`data/`**: Canonical storage for trackers, logs, pipeline, and state.
- **`modes/`**: AI prompt logic. The "brain" of the tool.
- **`providers/`**: Scrapers for public ATS boards (Greenhouse, Ashby, etc.).
- **`templates/`**: HTML/TeX templates for output generation.
- **`reports/`**: Stored outputs from job evaluations.
- **`update-system.mjs`**: Safe updater that replaces system files without touching user data.

## 5. Configuration System
- **`cv.md`** (Required): Master resume content. Read by evaluation and CV generation modes.
- **`config/profile.yml`** (Required, from `profile.example.yml`): Operational config, personal identity, compensation range. Read by scanning and generation tools. 
- **`modes/_profile.md`** (Required, from `_profile.template.md`): Archetypes, career narrative, and strategic targets. 
- **`portals.yml`** (Required, from `templates/portals.example.yml`): List of target companies for scanning.
- **`config/cv-facts.json`**: Controls hallucination constraints for CV tailoring.

## 6. Source-of-Truth Analysis
- **Identity/Contact**: `config/profile.yml`
- **Work/Education/Skills**: `cv.md`
- **Career Narrative/Archetypes**: `modes/_profile.md`
- **Application State**: `data/applications.md`
- **Fact Verification**: `config/cv-facts.json`

**Verdict on Source of Truth**: 
Career-ops **does NOT** have a single, monolithic source of truth. It splits truth by domain:
- Factual career history = `cv.md`
- Strategy/Narrative = `modes/_profile.md`
- State/Tracking = `data/applications.md` and TSVs.
SQLite is explicitly **derived** for quick querying, not primary.

## 7. Data Flow
1. **Discovery**: `scan.mjs` polls `portals.yml` via `providers/` → appends to `data/pipeline.md`.
2. **Evaluation**: Agent runs `oferta.md` against JD & `cv.md` → writes to `reports/NNN-*.md`.
3. **Tracking**: Outcome written to `data/applications.md` (indexed in `data/applications.db`).
4. **Tailoring**: Agent uses `modes/pdf.md` to map `cv.md` into `cv-template.html`.
5. **Generation**: `generate-pdf.mjs` uses Playwright to render the HTML into a PDF in `output/`.
6. **Application**: Human uses PDFs/cover letters to apply.

## 8. Modes and Workflows
- **`scan`**: Finds jobs from public ATS sources. Mutates `data/pipeline.md`.
- **`oferta`**: Evaluates a JD against the user's CV. Outputs a report in `reports/`.
- **`apply` / `pdf` / `cover`**: Generates application artifacts. Mutates `output/`.
- **`tracker`**: CLI/agent instructions for updating `data/applications.md`.
- **`interview-prep`**: Generates prep reports for specific companies. 
- **`update`**: Updates system files from upstream git without touching user data. 

*Most modes are "safe" (read-only or local-write-only).*

## 9. CV System
- **Master Data**: `cv.md`.
- **Template**: `templates/cv-template.html` or `.tex`.
- **Logic**: Agent reads `modes/pdf.md`, selects/trims bullets based on the JD, and maps them to the template.
- **Factuality**: `verify-cv-facts.mjs` uses `config/cv-facts.json` to prevent hallucinations.
- **Generation**: `generate-pdf.mjs` spins up headless Chromium to produce the ATS-friendly PDF.

## 10. Job Discovery and Evaluation
- **Discovery**: Zero-token. `scan.mjs` hits public APIs (Workday, Greenhouse, etc.) based on `providers/*.mjs`.
- **Evaluation**: Performed by LLM using `modes/oferta.md` and `modes/_shared.md`.
- **Scoring**: `_shared.md` defines a 1-5 scoring system based on match, seniority, and archetype alignment.

## 11. Application Workflow
- **AUTOMATIC**: JD extraction, CV tailoring, Cover letter drafting, Email drafting.
- **HUMAN APPROVAL**: Actual sending of emails, form submission, LinkedIn outreach.
- **NOT SUPPORTED**: Auto-filling complex web forms without human intervention.

## 12. Browser / Playwright / MCP
- Playwright is used for `generate-pdf.mjs` and `browser-extract.mjs`.
- The MCP warning exists because `doctor.mjs` looks for `.mcp.json`, `.claude/settings.json`, or `opencode.json` configured with `@playwright/mcp`. It expects the agent to have browser control capabilities for certain workflows.
- It is a warning, not a blocker, and does not need to be fixed immediately.

## 13. Antigravity Integration
- Exists in `.antigravitycli/skills/`.
- Makes career-ops usable as a native skill inside the Antigravity CLI.
- Antigravity acts as the host executing the `.md` modes as instructions.

## 14. Agent Host Integrations
Career-ops is completely agent-agnostic. It supports Claude, Codex, OpenCode, Antigravity, Grok, Qwen, Kimi, Copilot via thin CLI wrapper prompts (e.g., `CLAUDE.md`, `OPENCODE.md`, `GEMINI.md`) that point to `AGENTS.md`.

## 15. Plugins
- Live in `plugins/` (`apify/`, `gmail/`, `notion/`).
- Configured via `config/plugins.yml`.
- Completely opt-in and not necessary for initial setup.

## 16. Persistence and Data Storage
- Durable data lives in Markdown (`applications.md`, `pipeline.md`) and TSV (`scan-history.tsv`).
- SQLite (`applications.db`) is derived and re-creatable by `node tracker.mjs sync`.
- Outputs and reports live in `output/` and `reports/`.

## 17. Security and Privacy
- `.gitignore` specifically excludes `data/offers/*`, `data/outcomes/*`, `interview-prep/sessions/*`, `.env`, and `config/profile.yml` to prevent accidental commits of PII.
- `doctor.mjs` checks API keys in the environment to warn about unexpected billing.

## 18. Git / Version Control
- The repository relies on `update-system.mjs` to fetch upstream changes. 
- User files are explicitly separated in `DATA_CONTRACT.md` and gitignored. 
- The user's repo acts as their private career database.

## 19. Current Doctor Warnings
1. **Playwright MCP tools not detected**: Agent lacks MCP browser integration. (Severity: Low/Warning).
2. **cv.md missing**: Required master resume. (Severity: High/Blocker).
3. **config/profile.yml missing**: Required user config. (Severity: High/Blocker).
4. **modes/_profile.md missing**: Required user strategy. (Severity: High/Blocker).
5. **portals.yml missing**: Required for `scan.mjs`. (Severity: High/Blocker).

## 20. What Must Be Configured
To run the system, we must configure:
1. `cv.md`
2. `config/profile.yml`
3. `modes/_profile.md`
4. `portals.yml`

## 21. What Should NOT Be Configured Yet
- Plugins, MCP integrations, `.env` (unless paying via API), SQLite DB (auto-generated). Do NOT modify `*.mjs` or `templates/`.

## 22. Recommended Hermes + Antigravity Architecture
- **CareerOps**: Owns CV parsing, generation, tracking logic, and JD evaluation.
- **Hermes**: Acts as the overarching interface deciding *when* to trigger CareerOps tasks based on higher-level goals.
- **Antigravity**: Executes the specific `.md` modes and handles local filesystem operations. 
- **Integration Boundary**: Hermes uses Antigravity to run CareerOps CLI commands (e.g., `npm run or:eval`) and reads output from `data/` and `reports/`. No additional database is required (CareerOps `data/` is sufficient and canonical).

## 23. Risks / Unknowns / Questions
- Can Hermes orchestrate multiple parallel evaluations safely without hitting SQLite/file lock issues in `tracker.mjs`?
- How to manage ATS API rate limits on `scan.mjs` when automated frequently?

## 24. Recommended Next Steps
1. Create `cv.md` based on candidate data.
2. Initialize `config/profile.yml` and `modes/_profile.md`.
3. Set up a basic `portals.yml` with a few test companies.
4. Run `npm run doctor` to confirm green status.

## 25. Appendix: Important Files
- `DATA_CONTRACT.md` (Defines System vs User boundary)
- `doctor.mjs` (Health checks and state)
- `modes/_shared.md` (Scoring core and rules)
- `generate-pdf.mjs` (Playwright PDF engine)

## AUDIT VERDICT
1. **What exactly is career-ops?** An AI-agnostic, local-first job search automation pipeline operating on Markdown and TSV files.
2. **What is its true source of truth?** Separated across `cv.md` (factual history), `config/profile.yml` (preferences), and `data/applications.md` (state).
3. **What do we need to configure first?** The 4 core user files: `cv.md`, `config/profile.yml`, `modes/_profile.md`, `portals.yml`.
4. **What should remain untouched?** All `*.mjs` scripts, `templates/`, and system files in `modes/` (excluding `_profile.md` and `_custom.md`).
5. **How should Hermes connect to it?** By interacting with its `data/` directory and invoking its NPM scripts.
6. **How should Antigravity connect to it?** Via the `.antigravitycli/skills/` integration or acting as the CLI host executing the prompt files.
7. **What should we NOT install?** Plugins (Apify, etc.) or database servers (uses flat files/SQLite).
8. **What are the biggest risks?** ATS API changes breaking `providers/`, and hallucinated CV bullets bypassing `cv-facts.json`.
9. **What should our next implementation step be?** Generate the 4 core configuration files from candidate data.
