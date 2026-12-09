# TalentTrail Case Study Submission Readiness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the existing TalentTrail case-study pipeline minimally reproducible, rubric-complete, viva-friendly, and honest about its measured limitations.

**Architecture:** Preserve the single-file Python pipeline and generated CSV/report workflow. Add lightweight project metadata and validation rather than introducing a web app, database, or new framework. Keep live ChatGPT/Gemini comparison as a manual section with a clear recording template.

**Tech Stack:** Python 3.11+, standard library, existing cached LLM responses, LibreOffice for PDF rendering.

---

### Task 1: Submission setup hygiene

**Files:**
- Create: `AI Case Study/README.md`
- Create: `AI Case Study/VIVA_NOTES.md`
- Create: `AI Case Study/.env.example`
- Create: `AI Case Study/.gitignore`
- Create: `AI Case Study/requirements.txt`

- [ ] Document setup, cached/offline run, generated outputs, and manual comparison steps.
- [ ] Document the viva story in plain language.
- [ ] Exclude secrets, caches, virtual environments, generated temporary files, and macOS metadata.
- [ ] List the actual standard-library-only Python dependency and LibreOffice as an external prerequisite.

### Task 2: Correct pipeline claims and add hard validation

**Files:**
- Modify: `AI Case Study/run_pipeline.py`

- [ ] Correct stale model documentation and make the provider description consistent.
- [ ] Add output validation for 45 screening rows, 15 bias rows, 30 audit rows, 10 reliability rows, non-empty hallucination log, and required files.
- [ ] Make CSV/report generation fail clearly when a required evidence count is missing.
- [ ] Correct report language around synthetic audit accuracy, extrapolated productivity, and counterfactual extraction drift.
- [ ] Keep the manual ChatGPT/Gemini table available without inventing results.

### Task 3: Make the PDF meet the assignment limit

**Files:**
- Modify: `AI Case Study/run_pipeline.py`

- [ ] Reduce PDF typography and content density so the generated PDF is 2–3 pages.
- [ ] Preserve the business question, workflow, evidence summary, bias result, responsible-AI decision, and manual-tool-comparison note.

### Task 4: Run focused validation

**Files:**
- Validate: `AI Case Study/output/*`

- [ ] Run Python compilation.
- [ ] Run the pipeline in cache-only mode.
- [ ] Verify output row counts, required files, and PDF page count.
- [ ] Report any remaining manual work without claiming it is complete.
