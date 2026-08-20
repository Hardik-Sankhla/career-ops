# CareerOps Audit Validation

## Phase 2: Verify the Existing Audits

Treating the `AUDIT_REPORT.md` as a hypothesis, I have verified its claims against the actual implementation in the repository:

1. **User/system data separation**
   - **Status:** CONFIRMED
   - **Evidence:** `DATA_CONTRACT.md` explicitly demarcates User Layer (never auto-updated) vs System Layer (safe to auto-update). `ARCHITECTURE.md` confirms `updater-migration-tests.mjs` enforces this boundary.

2. **Markdown source of truth**
   - **Status:** CONFIRMED
   - **Evidence:** `cv.md` is the canonical CV. `data/applications.md` is the canonical tracker table.

3. **SQLite derived-data architecture**
   - **Status:** CONFIRMED
   - **Evidence:** `ARCHITECTURE.md` states "SQLite exists only as a derived index... and will never become a primary store."

4. **CV factuality enforcement**
   - **Status:** CONFIRMED
   - **Evidence:** `DATA_CONTRACT.md` lists `config/cv-facts.json` as the CV fact-check allowlist. The "Source-of-Truth Boundary" in `AGENTS.md` explicitly forbids authorship claims not backed by in-scope files.

5. **Agent-agnostic architecture**
   - **Status:** CONFIRMED
   - **Evidence:** `AGENTS.md` mentions support for Claude Code, Cursor, Codex, OpenCode, Qwen, Copilot, Kimi, Antigravity CLI, and Grok Build CLI via `modes/*.md` and wrapper files (e.g. `CLAUDE.md`, `.antigravitycli/skills/career-ops/SKILL.md`).

6. **Human-in-the-loop application safety**
   - **Status:** CONFIRMED
   - **Evidence:** `AGENTS.md` under Ethical Use: "NEVER submit an application without the user reviewing it first. Fill forms... but always STOP before clicking Submit/Send/Apply."

7. **Playwright architecture**
   - **Status:** CONFIRMED
   - **Evidence:** `generate-pdf.mjs` uses Playwright to render HTML to PDF. `AGENTS.md` strictly mandates Playwright for Offer Verification (active URL checks).

8. **Plugin architecture**
   - **Status:** CONFIRMED
   - **Evidence:** `DATA_CONTRACT.md` lists `plugins/` (bundled plugins) and `plugins-registry/` (curated community plugins), managed by `plugins.mjs`.

9. **Update safety**
   - **Status:** CONFIRMED
   - **Evidence:** `update-system.mjs` is designed to pull upstream system files without touching the files declared in the User Layer.

10. **Append-only data structures**
    - **Status:** CONFIRMED
    - **Evidence:** Tracker additions are handled via TSV files in `batch/tracker-additions/` and merged by `merge-tracker.mjs`. `data/salary-observations.tsv` and `status-log.tsv` are append-only.

11. **URL liveness checks**
    - **Status:** CONFIRMED
    - **Evidence:** `check-liveness.mjs` and `liveness-core.mjs` verify posting liveness before evaluation.

12. **Job legitimacy/ghost-job heuristics**
    - **Status:** CONFIRMED
    - **Evidence:** `AGENTS.md` mentions Block G (Posting Legitimacy) in `reports/` headers, which evaluates the legitimacy tier of job postings.

13. **Research limits**
    - **Status:** CONFIRMED
    - **Evidence:** `AGENTS.md` explicitly restricts AI from using cross-session inferences not written into in-scope files, preventing hallucinated knowledge from other repositories.
