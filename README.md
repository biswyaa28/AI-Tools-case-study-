# TalentTrail Case Study #81

Submission-ready implementation and evidence bundle for the Mumbai resume-screening case study.

## What is included

- 45 synthetic resumes across three IT job families
- Four-stage prompt workflow: JD, extraction, scoring, recruiter summary
- 15 name/gender counterfactual pairs
- 30-case validation audit
- 10-run reliability check
- Prompt version experiment and hallucination log
- CSV evidence, Markdown report, and a 2–3 page PDF report
- `deliverables/` with prompt library, workflow map, tool comparison, responsible-AI review, evidence index, and submission checklist
- `evidence/chatgpt/` and `evidence/gemini/` containing the manual comparison screenshots

## Run

Python 3.11+ is recommended. The pipeline uses the standard library only.

```bash
cp .env.example .env
# Add a local free-tier GEMINI_API_KEY to .env if the cache is cold
python run_pipeline.py --no-llm
```

`--no-llm` uses the checked-out cache only and is the safest presentation/demo mode. A normal run uses the cache and calls the configured API only when a response is missing. Do not use real candidate data.

PDF regeneration requires LibreOffice (`soffice`) on the PATH.

## Outputs

All evidence is written to `output/`: screening, bias, audit, reliability, prompt-version, and hallucination CSVs plus the Markdown and PDF reports.

## Manual tool comparison

The manual ChatGPT/Gemini comparison has been completed for the captured examples. See `deliverables/tool_comparison.md` for the bounded comparison and `deliverables/evidence_index.md` for the screenshot-by-screenshot mapping. The screenshots support observations about example scores, JSON structure, name-only swaps, perceived speed, and visible privacy notices; they do not establish general context-window, cost, accuracy, or fairness superiority.

## Safe submission

Use `deliverables/submission_checklist.md` before submitting. Do not submit `.env`, `.cache`, `.venv`, `__pycache__`, or `.DS_Store`. All resumes in this project are synthetic.
