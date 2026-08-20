# Human Interrogation Plan

To finalize the CareerOps ground truth, Hermes will need to conduct a structured interview with Hardik Sankhla. This plan outlines the necessary questions, their purpose, and where the answers will ultimately reside in the system.

## 1. Gyannetra Pvt Ltd: Real-World Architecture
**QUESTION:** Can you describe the specific internal architectures, APIs, and data pipelines you constructed during your paid internship at Gyannetra Pvt Ltd? What was the most complex technical feature you developed, and what was the business outcome?
**WHY IT MATTERS:** Validates the depth of professional experience vs. academic projects. Distinguishes between building PoCs and maintaining production systems.
**EVIDENCE ALREADY AVAILABLE:** Offer letters and local files confirm the timeline and general stack (FastAPI, Redis, PostgreSQL, LLMs).
**WHAT IS UNKNOWN:** The exact technical implementation details, scale, and day-to-day engineering responsibilities.
**EXPECTED ANSWER TYPE:** Detailed technical STAR story.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `cv.md` (Experience section), `interview-prep/story-bank.md`.

## 2. Production Debugging & Incident Response
**QUESTION:** Have you handled live production outages, database deadlock resolution, memory leaks in async Python, or LLM token budget exhaustion? If so, walk me through one incident from alert to resolution.
**WHY IT MATTERS:** "Applied AI Systems Engineer" roles expect candidates to keep systems running, not just build them.
**EVIDENCE ALREADY AVAILABLE:** Repositories show good setup (Prolog logging, LGTM stack, docker-compose).
**WHAT IS UNKNOWN:** If these setups have survived contact with real production traffic and failures.
**EXPECTED ANSWER TYPE:** Debugging narrative focusing on metrics, logs, and root cause analysis.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `interview-prep/story-bank.md`, `article-digest.md`.

## 3. Kubernetes and Distributed Queues Reality Check
**QUESTION:** Your CV lists Kubernetes and RabbitMQ, but there are no K8s manifests (YAML) or RabbitMQ consumer/producer scripts in your GitHub repositories. Did you deploy these systems at Gyannetra, or are they aspirational skills? What is your actual comfort level with writing a Helm chart or debugging a stuck Celery worker?
**WHY IT MATTERS:** CV factuality enforcement. We must not claim skills that will fail a technical screen.
**EVIDENCE ALREADY AVAILABLE:** `CAREER_EVIDENCE_PROJECT_AUDIT.md` flags these as "Unsupported / Unverified Claims".
**WHAT IS UNKNOWN:** The true extent of hands-on experience vs. tutorial exposure.
**EXPECTED ANSWER TYPE:** Honest self-assessment.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `cv.md` (Skills section adjustments), `config/cv-facts.json`.

## 4. Algorithmic Tradeoffs in `emlpy`
**QUESTION:** In your `emlpy` symbolic regression engine, why did you choose the specific EML operator over traditional GP tree grammar? How did you handle optimizing continuous constants within the discrete tree structure using SciPy?
**WHY IT MATTERS:** Proves deep architectural understanding and mathematics fluency, validating the flagship project.
**EVIDENCE ALREADY AVAILABLE:** Source code in `Hardik-Sankhla/emlpy` confirms the implementation exists and is sophisticated.
**WHAT IS UNKNOWN:** The candidate's ability to verbally articulate the design constraints and tradeoffs.
**EXPECTED ANSWER TYPE:** Highly technical architectural defense.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `interview-prep/story-bank.md`, `modes/_profile.md` (Narrative).

## 5. Agentic AI vs. Manual Engineering
**QUESTION:** For complex architectures like `OpportunityOS` and `AiOS`, what percentage of the system design and code was synthesized by AI coding assistants (like Claude, Cursor, Antigravity) versus manually designed and debugged by you? Which parts did the AI struggle with that you had to fix?
**WHY IT MATTERS:** "Vibe-coding" is acceptable, but the candidate must own the architecture and be able to debug it.
**EVIDENCE ALREADY AVAILABLE:** Header docstrings in repos show AI generator signatures ("Authorized by: MVP_SPEC.md...").
**WHAT IS UNKNOWN:** The candidate's autonomous debugging capability and architectural ownership.
**EXPECTED ANSWER TYPE:** Nuanced discussion of AI pair-programming workflows and limitations.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `interview-prep/story-bank.md`, `cv.md` (Project bullets).

## 6. Career Strategy and Deal-Breakers
**QUESTION:** What are your primary targets for your next role (e.g., Applied AI Engineer, Backend Engineer)? What is your salary expectation, preferred location, and are there any hard deal-breakers (e.g., no legacy tech, remote only)?
**WHY IT MATTERS:** Required to configure the automated scanning and evaluation parameters of CareerOps.
**EVIDENCE ALREADY AVAILABLE:** None in system configuration.
**WHAT IS UNKNOWN:** The candidate's actual job search parameters.
**EXPECTED ANSWER TYPE:** Strategic preferences and constraints.
**WHICH CAREEROPS FILE WILL EVENTUALLY USE THE ANSWER:** `config/profile.yml`, `modes/_profile.md`, `portals.yml`.
